# Worked example: the Boost Union fork

*Goes with video 3: Plugins that aren't packaged.*

Boost Union (GPL v3) has no `composer.json`, and its tags look like `v5.3-r6`,
which Composer can't read. The fix is a fork that re-tags every release
automatically. The generalised files are in
[`templates/mirror/`](../templates/mirror/); this page uses the real names.

## 1. The fork

`github.com/adamjenkins/moodle-theme_boost_union`, forked with the main branch
only (so it starts with no upstream tags). Upstream's own CI and release
workflows are disabled in the fork.

## 2. composer-template.json

In the fork's root, deliberately not named `composer.json`, so main itself
isn't installable
([`templates/mirror/composer-template.json`](../templates/mirror/composer-template.json)):

```json
{
  "name": "adamjenkins/moodle-theme_boost_union",
  "description": "Boost Union theme for Moodle, packaged for Composer from upstream releases",
  "type": "moodle-theme",
  "license": "GPL-3.0-or-later",
  "require": { "moodle/composer-installer": "*" },
  "extra": { "installer-name": "boost_union" }
}
```

## 3. The token

GitHub won't let the Action's built-in token push commits that contain changed
workflow files, and every old upstream release has them (its workflows differ
from the fork's). So the Action uses a fine-grained personal token limited to
the fork, with Contents and Workflows set to read and write, stored as the
repository secret `BOOST_UNION_RAGTAG`:

```
gh secret set BOOST_UNION_RAGTAG --repo adamjenkins/moodle-theme_boost_union
```

In the generalised template the secret is called `MIRROR_TOKEN`.

## 4. The Action

`.github/workflows/mirror-composer-tags.yml` runs daily and on demand. For each
upstream tag it hasn't handled yet, it checks out that exact release, adds the
template as `composer.json`, and pushes a plain tag: `v5.3-r6` becomes
`5.3.6`. It only ever adds new tags.

The file as it runs on the fork:

```yaml
name: Mirror upstream releases as Composer tags

on:
  schedule:
    - cron: '17 3 * * *'
  workflow_dispatch:

permissions:
  contents: write

jobs:
  mirror:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0
          token: ${{ secrets.BOOST_UNION_RAGTAG }}

      - name: Mirror tags
        env:
          UPSTREAM: https://github.com/moodle-an-hochschulen/moodle-theme_boost_union.git
        run: |
          set -euo pipefail
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          cp composer-template.json /tmp/composer.json
          git fetch --no-tags "$UPSTREAM" '+refs/tags/*:refs/upstream/*'
          existing=$(git ls-remote --tags origin | awk '{print $2}' \
                     | sed 's#^refs/tags/##; s#\^{}$##' | sort -u)
          for ref in $(git for-each-ref --format='%(refname:strip=2)' refs/upstream); do
            if [[ "$ref" =~ ^v?([0-9]+)\.([0-9]+)-r([0-9]+)$ ]]; then
              new="${BASH_REMATCH[1]}.${BASH_REMATCH[2]}.${BASH_REMATCH[3]}"
            else
              continue
            fi
            if grep -qx "$new" <<<"$existing"; then
              continue
            fi
            git checkout -q --detach "refs/upstream/$ref"
            cp /tmp/composer.json composer.json
            git add composer.json
            git commit -q -m "Add composer.json for upstream $ref"
            git tag "$new"
            git push -q origin "refs/tags/$new"
            echo "Tagged $new from upstream $ref"
          done
```

The generalised version
([`templates/mirror/mirror-composer-tags.yml`](../templates/mirror/mirror-composer-tags.yml))
moves the upstream URL and tag patterns into `env` at the top, also copies
plain `1.2.3` / `v1.2.3` tags, and uses the secret `MIRROR_TOKEN`. To use it
for Boost Union, set:

```yaml
env:
  UPSTREAM: https://github.com/moodle-an-hochschulen/moodle-theme_boost_union.git
  TAG_PATTERNS: rtag
  TEMPLATE: composer-template.json
```

and replace `MIRROR_TOKEN` with `BOOST_UNION_RAGTAG` (or store the token under
the new name).

## 5. On a site

```
composer config repositories.boost_union vcs https://github.com/adamjenkins/moodle-theme_boost_union
composer require "adamjenkins/moodle-theme_boost_union:~5.3.0" --update-no-dev --classmap-authoritative
```

The fork's `composer.json` doesn't say which Moodle each release needs, so
Composer won't stop a mismatch: keep the Boost Union line on the same `~5.x.0`
as core, and change both together when moving to a new Moodle version:

```
composer require "moodle/moodle:~5.3.0" "adamjenkins/moodle-theme_boost_union:~5.3.0" --with-all-dependencies --update-no-dev --classmap-authoritative && composer install --no-dev --classmap-authoritative
```

## Is it trustworthy?

Other mirrors exist (for example `udir-moodle/theme_boost_union` on Packagist,
auto-updated from upstream). Before using anyone's mirror, read its Action and
diff one of its tags against the matching upstream release. Your own fork
means you control every line that reaches your sites.

## Upstream status

PR #1274 ("add composer.json", for issue #1271) is open on Boost Union. On its
own it won't make Composer work, because Composer can't read the `-r` in tags
like `v5.3-r6`; plain tags are needed too. The maintainer, Alexander Bias, has
been told about the mirror and plans to add his plugins to CAMP.

**To watch:** upstream's plain `6.0.0` tag is skipped by the `rtag` pattern.
If 6.0 releases use plain tags, add the `plain` pattern
(`TAG_PATTERNS: rtag plain`). If upstream ever adds a `composer.json`, retire
the fork and require that package directly.
