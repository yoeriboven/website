It's been raining security advisories in the PHP world lately. That's a good thing, it means maintainers are finding and patching issues in their packages.

It's also a bit annoying. When you're at your computer, a quick `composer update` is all it takes. But when you're not:

1. your app is vulnerable, and
2. (the real reason I built this) my security monitoring won't stop pinging me.

Wouldn't it be nice if a PR showed up on GitHub the moment a new advisory drops?

Let's build exactly that.

![A screenshot of the pull request on GitHub](/img/articles/security-patch-pr.png)

## Detecting the vulnerability
First we need to know when one of our installed packages has a vulnerability. For that I use [Laravel Health](https://spatie.be/docs/laravel-health/v1/introduction) and [Oh Dear](https://ohdear.app/).

Laravel Health is a package that checks the status of your app every minute and notifies you when something is off. It ships with checks for disk space, CPU usage, database connectivity, and many more. One of those checks looks for security advisories against the packages in your `composer.lock`.

Hooked up to Oh Dear, I get pinged whenever a check fails.

![A Telegram screenshot with notifications from Oh Dear](/img/articles/oh-dear-telegram.png)

That's the trigger we'll use to open the PR.

### Installing the check
The security advisories check lives in its own package, so pull it in first:

```bash
composer require spatie/security-advisories-health-check
```

Then register it in a service provider:

```php
use Spatie\Health\Facades\Health;
use Spatie\SecurityAdvisoriesHealthCheck\SecurityAdvisoriesCheck;

Health::checks([
    SecurityAdvisoriesCheck::new()
        ->additionalAdvisoryFieldInMeta('advisoryId'),
]);
```

To keep stored results small, the check only puts a handful of fields from each advisory in the result's meta, and `advisoryId` isn't one of them. We need it later to build the cache key, so we add it ourselves with `additionalAdvisoryFieldInMeta()`.

### Not using Laravel?
Take a look at the [security advisories health check](https://github.com/spatie/security-advisories-health-check/) and port the idea to plain PHP. There are a bunch of ways to fetch the data, so let your AI agent of choice help you out.

## Triggering the workflow
In a service provider we listen for the `CheckEndedEvent`. We first make sure we're dealing with a failed security advisories check, then build a cache key from the affected packages.

The cache key is there to avoid hitting the GitHub API every single minute. If we've already opened a PR for this exact set of packages, we bail out.

Otherwise we ask GitHub to trigger the workflow. If that request fails we don't want to break the health check, so we just silently report the exception.

```php
use Illuminate\Http\Client\Response;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Spatie\Health\Enums\Status;
use Spatie\Health\Events\CheckEndedEvent;
use Spatie\SecurityAdvisoriesHealthCheck\SecurityAdvisoriesCheck;

Event::listen(CheckEndedEvent::class, function (CheckEndedEvent $event) {
    if (! $event->check instanceof SecurityAdvisoriesCheck) {
        return;
    }

    if ($event->result->status === Status::ok()) {
        return;
    }

    $cacheKey = collect($event->result->meta)
        ->flatten(1)
        ->pluck('advisoryId')
        ->prepend('composer-security-advisories-failed:')
        ->join('&');

    if (Cache::has($cacheKey)) {
        return;
    }

    $affectedPackages = array_keys($event->result->meta);

    $response = Http::createPendingRequest()
        ->withToken(config('services.github.workflow_trigger_token'))
        ->post('https://api.github.com/repos/[repo_owner]/[repo_name]/dispatches', [
            'event_type' => 'composer-security-advisories-failed',
            'client_payload' => [
                'packages' => $affectedPackages,
            ],
        ]);

    if ($response->successful()) {
        Cache::put($cacheKey, true, now()->addWeek());
    } else {
        report($response->toException());
    }
});
```

Don't forget to swap `repo_owner` and `repo_name` for your own.

### The trigger token
[Head over to GitHub](https://github.com/settings/personal-access-tokens) to create a personal access token. Give it a reasonable lifetime. With the permissions scoped down, I think 180 days is fine. Limit it to this app's repository and give it `Contents: read and write`.

## Opening the pull request
Create a new `.yml` file under `.github/workflows/` and paste the following:

```yml
name: Composer Security Patch

on:
  workflow_dispatch:
  repository_dispatch:
    types: [composer-security-advisories-failed]

permissions:
  contents: write
  pull-requests: write

jobs:
  patch:
    runs-on: ubuntu-latest
    env:
      PACKAGES: ${{ join(github.event.client_payload.packages, ' ') }}
      PACKAGES_LIST: ${{ join(github.event.client_payload.packages, ', ') }}
      BRANCH: security/composer-patches-${{ github.run_id }}
    steps:
      - uses: actions/checkout@v6
        with:
          token: ${{ secrets.CREATE_PR_TOKEN }}

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: 8.5
          extensions: mbstring, zip
          coverage: none

      - name: Update packages
        run: |
          set -euo pipefail

          # Capture advisory details (CVE/link/severity) before the update patches them away.
          # `composer audit` exits non-zero when advisories exist, so guard with `|| true`.
          composer audit --locked --format=json --no-interaction > /tmp/audit.json || true

          # The payload only lists packages installed in production, so dev-only packages
          # are missing from it. The audit reads the whole lock file, so merge its packages in.
          PACKAGES=$({ tr ' ' '\n' <<< "$PACKAGES"; jq -r '.advisories | keys[]' /tmp/audit.json; } | sed '/^$/d' | sort -u | xargs)

          if [[ -z "$PACKAGES" ]]; then
            echo "No packages in payload or audit — nothing to patch."
            exit 0
          fi

          echo "PACKAGES=$PACKAGES" >> "$GITHUB_ENV"
          echo "PACKAGES_LIST=${PACKAGES// /, }" >> "$GITHUB_ENV"

          declare -A OLD_VERSIONS
          for pkg in $PACKAGES; do
            OLD_VERSIONS[$pkg]=$(jq -r --arg p "$pkg" '(.packages + .["packages-dev"])[] | select(.name == $p) | .version' composer.lock)
          done

          {
            echo "## Advisories"
            echo
            jq -r '
              .advisories | to_entries[]
              | .key as $pkg
              | .value[]
              | "### `\($pkg)`\n\n"
                + "- **\(.title)**\n"
                + "- Severity: `\(.severity)`\n"
                + "- Affected: `\(.affectedVersions)`\n"
                + (if .cve then "- CVE: [\(.cve)](https://www.cve.org/CVERecord?id=\(.cve))\n" else "" end)
                + "- Advisory: \(.link)\n"
            ' /tmp/audit.json
          } > /tmp/advisories.md

          # Capture which dependency pulls each vulnerable package in (tree, so transitive deps show up).
          {
            echo "## Pulled in by"
            echo
            for pkg in $PACKAGES; do
              echo "<details><summary><code>$pkg</code></summary>"
              echo
              echo '```'
              composer depends --locked --tree "$pkg" --no-interaction > /tmp/tree.txt 2>/dev/null || true
              head -n 40 /tmp/tree.txt
              lines=$(wc -l < /tmp/tree.txt)
              if (( lines > 40 )); then
                echo "… truncated, $(( lines - 40 )) more lines — see the workflow logs for the full tree."
              fi
              echo '```'
              echo
              echo "</details>"
              echo
            done
          } > /tmp/dep-tree.md

          composer update $PACKAGES --with-all-dependencies --no-interaction --prefer-dist --no-progress --no-scripts

          if ! composer audit --no-interaction; then
            echo "::error::Update ran but an advisory is still present — likely the fix is outside the declared version constraint. Needs a manual major bump."
            exit 1
          fi

          {
            echo "| Package | Old | New |"
            echo "| --- | --- | --- |"
            for pkg in $PACKAGES; do
              new=$(jq -r --arg p "$pkg" '(.packages + .["packages-dev"])[] | select(.name == $p) | .version' composer.lock)
              echo "| \`$pkg\` | \`${OLD_VERSIONS[$pkg]:-—}\` | \`${new:-—}\` |"
            done
          } > /tmp/version-table.md

      - name: Open pull request
        env:
          GH_TOKEN: ${{ secrets.CREATE_PR_TOKEN }}
        run: |
          set -euo pipefail

          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git checkout -b "$BRANCH"
          git add composer.json composer.lock
          git commit -m "chore(security): patch $PACKAGES_LIST"
          git push -u origin "$BRANCH"

          # Build the body in a file: a dependency tree easily exceeds the 128 KiB
          # single-argument limit of execve, which makes `--body` fail with E2BIG.
          {
            echo "This PR was opened automatically after a Composer security advisory was detected."
            echo
            echo "Laravel Health periodically runs a composer audit. When it surfaces a vulnerability, the app dispatches a \`repository_dispatch\` event to GitHub, and this workflow updates the affected packages and opens this PR for review."
            echo
            cat /tmp/version-table.md
            echo
            cat /tmp/advisories.md
            echo
            cat /tmp/dep-tree.md
          } > /tmp/pr-body.md

          # GitHub rejects pull request bodies longer than 65,536 characters.
          if (( $(wc -c < /tmp/pr-body.md) > 64000 )); then
            head -c 64000 /tmp/pr-body.md > /tmp/pr-body-truncated.md
            printf '\n```\n\n_Body truncated — see the workflow logs for the full output._\n' >> /tmp/pr-body-truncated.md
            mv /tmp/pr-body-truncated.md /tmp/pr-body.md
          fi

          gh pr create \
            --base main \
            --head "$BRANCH" \
            --title "Security: patch $PACKAGES_LIST" \
            --body-file /tmp/pr-body.md
```

The action only updates the packages flagged as vulnerable, and it skips composer scripts. That keeps the PR small and focused on the actual fix.

It runs `composer audit` first, so dev-only packages get patched too and you can also trigger the workflow by hand from the Actions tab. The PR lists the old and new versions, the advisories, and which dependency pulls each package in.

You can tack on `--assignee [username]` to the `gh pr create` call if you want the PR assigned to a specific person.

### The PR token
By default the action doesn't have permission to open pull requests, so you'll need [a second token](https://github.com/settings/personal-access-tokens). This one needs `Contents: read and write` and `Pull requests: read and write`.

In your repo, go to `Settings → Secrets and variables → Actions → Secrets → Repository secrets` and save it as `CREATE_PR_TOKEN`.

## Wrapping up
That's it. Drop the workflow trigger token into your production environment, and the next time a security advisory rolls in, all you have to do is open GitHub and merge the PR.

Any questions, or looking for a developer? [Let me know](https://www.yoeri.me/contact-me).
