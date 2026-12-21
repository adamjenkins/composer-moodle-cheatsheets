# Composer Moodle Cheat Sheets

Cheat sheets and reference notes for running Moodle 5.1+ as a Composer
project: a site built from `moodle/seed`, with core and every plugin installed
by Composer into `moodle/public/`. Keep this page open while you work. Every
command here was tested by hand on a Moodle 5.3 site.

The video series:

1. [Moodle as a Composer project](https://www.youtube.com/watch?v=xVl7-xCIDjo)
2. Installing plugins from Packagist, moodle.org and CAMP (link coming soon)
3. Plugins that aren't packaged: vcs, local-plugins, the Boost Union fork (link coming soon)
4. Migrating an existing site (link coming soon)
5. Making your plugin Composer-friendly (link coming soon)

Each section below says which video it goes with. The notes the videos are
built on are also here as a PDF: [Moodle Composer Guide](docs/Moodle-Composer-Guide.pdf).
Example files are in [`templates/`](templates/).

## Quick reference

*Videos 1 to 3.*

- **Add a plugin:** `composer require vendor/pkg --update-no-dev --classmap-authoritative`
- **Update everything:** `composer update --no-dev --classmap-authoritative`
- **Deploy or rebuild:** `composer install --no-dev --classmap-authoritative`
- **Remove a plugin:** uninstall it in Moodle first, then `composer remove vendor/pkg --update-no-dev --classmap-authoritative`
- **Core update (best practice):** `composer update moodle/moodle --no-dev --classmap-authoritative && composer install --no-dev --classmap-authoritative`, then the stray check and the Moodle upgrade ([After any core change](#after-any-core-change))
- **After any core change:** stray check, delete strays, install again, then the Moodle upgrade ([After any core change](#after-any-core-change))
- **Where did it go?** `composer show -P vendor/pkg`
- **Where did it come from?** look at the package's `dist` in `composer.lock`
- **Minimum plugin `composer.json`:** `name` and `type` always; `version` only when there is no git ([local-plugins](#4-no-repo-at-all-local-plugins))
- **Core and Boost Union:** same `~5.x.0` on both lines
- **Flags:** `--no-dev` on install and update, `--update-no-dev` on require and remove

## The layout

*[Video 1](https://www.youtube.com/watch?v=xVl7-xCIDjo).*

```
/srv/lms/
  composer.json      <- what you want (commit this)
  composer.lock      <- exactly what you got (commit this)
  local-plugins/     <- plugins with no repo (commit this, if used)
  moodle/            <- built by Composer, never edit by hand
  vendor/            <- built by Composer, never edit by hand
```

Core is just another dependency (`"moodle/moodle": "~5.3.0"`).
`moodle/composer-installer` puts each plugin into the right folder under
`moodle/public/` based on its `type` (`moodle-mod`, `moodle-local`,
`moodle-theme`, and so on). Keep `composer.json`, `composer.lock` and
`local-plugins/` in a small git repo: clone, `composer install`, restore the
database, and the site is back. Example: [`templates/site-composer.json`](templates/site-composer.json).

## Commands

*[Video 1](https://www.youtube.com/watch?v=xVl7-xCIDjo).*

| Command | What it does | When |
|---|---|---|
| `composer install` | Installs exactly what the lock file lists | Deploys and rebuilds |
| `composer update` | Finds the newest versions your constraints allow, installs them, rewrites the lock | On purpose, then test and commit the lock |
| `composer require vendor/pkg` | Adds one package to `composer.json` and installs it | Adding a plugin |
| `composer update --lock` | Refreshes the lock's hash without changing any versions | After hand-editing `composer.json` |
| `composer show -P vendor/pkg` | Shows where a package was installed | Checking |
| `composer validate` | Checks `composer.json` for mistakes | Before any update |
| `composer bump` | Raises each constraint's minimum to the installed version (never crosses to a new major, e.g. `~5.2.0` stays on 5.2) | Tidying after an update |
| `composer outdated` | Lists packages with newer versions available, changes nothing | Before deciding to update |
| `composer why vendor/pkg` | Shows what pulled a package in | Puzzling dependencies |
| `composer why-not vendor/pkg 2.0` | Shows what blocks a version | Stuck upgrades |
| `composer reinstall vendor/pkg` | Removes and reinstalls a package, same version | Forcing a fresh copy |
| `composer config ...` | Edits `composer.json` from the command line (`--global` for your own settings) | Adding repositories, the token |

`require` and `remove` edit `composer.json`, update just those packages in the
lock, then install. Add `--no-update` to only edit `composer.json`: line up
several changes, then run one `composer update` at the end, so Composer solves
them together and core is reinstalled only once.

## Version constraints

*Video 2.*

| Constraint | Means |
|---|---|
| `^1.2` | 1.2 up to, but not including, 2.0 |
| `^0.3.2` | 0.3.2 up to, but not including, 0.4 (leading zero: the second number acts as the major) |
| `~5.3.0` | 5.3.anything, never 5.4 or 6.0 |
| `>=1.1` | 1.1 or newer, no ceiling (`composer validate` warns it is "unbound") |
| `>1.1` | Newer than 1.1, excluding 1.1 itself |
| `*` | Any version |

Use `~` for core and for anything tied to a Moodle version, such as Boost
Union, and keep the two lines matched. `require` with no version picks the
latest stable and writes a caret constraint.

## The flag rules

*[Video 1](https://www.youtube.com/watch?v=xVl7-xCIDjo).*

- `--no-dev` on `install` and `update`; on `require` and `remove` it is `--update-no-dev`.
- `--classmap-authoritative` on all of them.
- To stop typing them, put the classmap setting in `composer.json`:

  ```json
  "config": {
    "classmap-authoritative": true
  }
  ```

  and set `COMPOSER_NO_DEV=1` in the deploying user's shell profile.

**GitHub token.** `vcs` repositories read every tag through the GitHub API,
which allows only 60 calls an hour without a token. Give Composer a
fine-grained token with no permissions (public repositories only), once per
server. Paste it when Composer asks, or set it without it landing in your
shell history:

```
read -rs GH_TOKEN
composer config --global github-oauth.github.com "$GH_TOKEN"
unset GH_TOKEN
```

## Four ways to get a plugin in

### 1. Packagist, moodle.org or CAMP

*Video 2.*

Packagist is always searched. moodle.org and CAMP are `composer` repositories
you add once, for example:

```json
{ "type": "composer", "url": "https://moodle.org" }
```

```
composer require adamjenkins/moodle-mod_rememberme --update-no-dev --classmap-authoritative
```

### 2. A git repo that has its own composer.json

*Video 3.*

```
composer config repositories.myplugin vcs https://github.com/someone/moodle-mod_example
composer require someone/moodle-mod_example --update-no-dev --classmap-authoritative
```

`repositories.myplugin` is just a label. The name you `require` is the `name`
in the plugin's own `composer.json`. Composer needs tags it can read as
versions (`1.2.3` or `v1.2.3`).

### 3. A git repo without a composer.json: fork it

*Video 3.*

Fork it, add a `composer.json`, push a readable tag, then use it as in 2. A
GitHub Action can re-tag every upstream release for you:
[`templates/mirror/`](templates/mirror/), worked through in
[docs/boost-union-example.md](docs/boost-union-example.md).

```
composer config repositories.boost_union vcs https://github.com/adamjenkins/moodle-theme_boost_union
composer require "adamjenkins/moodle-theme_boost_union:~5.3.0" --update-no-dev --classmap-authoritative
```

### 4. No repo at all: local-plugins

*Video 3.*

For a plugin that only comes as a zip. Unpack it into its own folder under
`local-plugins/` and give it a small `composer.json`
(`local-plugins/local_scribbles/composer.json`, see
[`templates/local-plugin-composer.json`](templates/local-plugin-composer.json)):

```json
{
  "name": "adamjenkins/moodle-local_scribbles",
  "type": "moodle-local",
  "version": "0.1.0"
}
```

Add the path repository once, then require it:

```
composer config repositories.local '{"type": "path", "url": "local-plugins/*", "options": {"symlink": false}}'
composer require "adamjenkins/moodle-local_scribbles:>=0.1.0" --update-no-dev --classmap-authoritative
```

- `name` and `type` are always needed. With a `vendor/moodle-<type>_<plugin>` name the installer works out the folder (`local/scribbles`) by itself.
- `version` is needed because a folder with no `.git` has no tag to read. Match the release in `version.php`. Leave it out in a plugin that lives in a git repo.
- If the plugin already has a `composer.json`, keep it and just add the `version` line.
- To update: drop in the new copy, bump `version`, then `composer update adamjenkins/moodle-local_scribbles`. A plain `install` won't notice.
- Check it came from the folder: in `composer.lock` its `dist` shows `"type": "path"`.
- `extra.installer-name` is only for packages whose name doesn't follow `vendor/moodle-<type>_<plugin>`.
- Several sites sharing one shelf of local plugins can use Satis to turn it into a private Composer repository.

## After any core change

*[Video 1](https://www.youtube.com/watch?v=xVl7-xCIDjo).*

**Best practice: update core on its own first, then install.**

```
composer update moodle/moodle --no-dev --classmap-authoritative && composer install --no-dev --classmap-authoritative
```

The first run touches only core, so the plugins can't race it; at worst they
are wiped. The second run puts them back under `public/`. Then run the stray
check and the Moodle upgrade.

For a move to a new Moodle version, change core and Boost Union together:

```
composer require "moodle/moodle:~5.3.0" "adamjenkins/moodle-theme_boost_union:~5.3.0" --with-all-dependencies --update-no-dev --classmap-authoritative && composer install --no-dev --classmap-authoritative
```

**The full routine** (a full update of everything, or `moodle/` deleted):

1. `composer update` (or `install`) as usual.
2. Check for strays: `find moodle -path moodle/public -prune -o -name version.php -print`
3. If it lists anything, check the list, then delete those folders and any parent folders left empty.
4. `composer install --no-dev --classmap-authoritative` again. It puts back anything missing.
5. `sudo -u www-data php moodle/admin/cli/upgrade.php`

A second install alone is not enough: it restores missing plugins but never
removes strays.

For step 3, this deletes each listed folder and any parent folders left empty:

```
find moodle -path moodle/public -prune -o -name version.php -print | xargs -n1 dirname | while read d; do rm -rf "$d"; rmdir -p --ignore-fail-on-non-empty "$(dirname "$d")"; done
```

**Full rebuild:** `rm -rf moodle` (optionally `vendor` too), then the routine
above from step 1 with `composer install`.

## Plugin author checklist

*Video 5.* More in [docs/plugin-authors.md](docs/plugin-authors.md).

1. A `composer.json` in the repo root with `name` (`vendor/moodle-<type>_<plugin>`), `type` (`moodle-<type>`), `license`, and `require` on `moodle/composer-installer`. Optionally a `moodle/moodle` range, so Composer refuses incompatible cores (Scribbles uses `">=5.2 <5.4"`). Template: [`templates/plugin-author-composer.json`](templates/plugin-author-composer.json).
2. No `version` line; Composer reads versions from tags.
3. Tags Composer can read: `1.2.3` or `v1.2.3`. Not `v5.3-r6`.
4. Publish it: Packagist (submit the repo URL once), or CAMP, or let people add a `vcs` entry.
5. If you keep one branch per Moodle version, add the `composer.json` to every branch you tag from.

## Known issue: plugins landing outside public/

*[Video 1](https://www.youtube.com/watch?v=xVl7-xCIDjo).*

Composer unpacks packages in parallel, and core is the biggest, so it lands
last. Plugins placed before core arrives can be wiped, or land in the old
pre-`public/` paths (for example `moodle/mod/aiescape` instead of
`moodle/public/mod/aiescape`). Reported by Andrew Nicols in
[composer/composer#12725](https://github.com/composer/composer/issues/12725);
a workaround went into `moodle/composer-installer`, but it still happened with
version 1.2.2. Moodle then reports those plugins "missing from disk" and
offers a database upgrade: don't run it; prune and install again first.

Reproduction steps and the details: [docs/why-plugins-vanish.md](docs/why-plugins-vanish.md).

## More

- [docs/Moodle-Composer-Guide.pdf](docs/Moodle-Composer-Guide.pdf): the full guide, to download or print
- [docs/boost-union-example.md](docs/boost-union-example.md): the Boost Union fork, start to finish (video 3)
- [docs/migrating-a-site.md](docs/migrating-a-site.md): moving a hand-built site to Composer (video 4)
- [docs/why-plugins-vanish.md](docs/why-plugins-vanish.md): the stray-plugin problem (video 1)
- [docs/plugin-authors.md](docs/plugin-authors.md): making a plugin Composer-friendly (video 5)
- HQ's guidance: the Composer guide on [moodledev.io](https://moodledev.io/docs/5.3/guides/composer)

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE).
