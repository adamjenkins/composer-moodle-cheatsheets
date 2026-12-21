# Why plugins vanish

*Goes with video 1: [Moodle as a Composer project](https://www.youtube.com/watch?v=xVl7-xCIDjo).*

## What happens

Composer unpacks packages in parallel. Core (`moodle/moodle`) is by far the
biggest package, so it lands last. Plugins that are placed before core has
arrived can be:

- **wiped**, when core's unpacking replaces the folder they were put in, or
- **put in the old pre-`public/` paths**, for example `moodle/mod/aiescape`
  instead of `moodle/public/mod/aiescape`, because the installer couldn't yet
  see the 5.1+ `public/` layout.

Either way Moodle doesn't find them. It reports them "missing from disk" and
offers a database upgrade.

Andrew Nicols reported this in
[composer/composer#12725](https://github.com/composer/composer/issues/12725).
A workaround went into `moodle/composer-installer`, but it still happened on
a Moodle 5.3 site with installer version 1.2.2.

## Reproduce it

On a test site built from `moodle/seed` with a handful of plugins (use a
snapshot, not a live site):

```
rm -rf moodle
composer install --no-dev --classmap-authoritative
find moodle -path moodle/public -prune -o -name version.php -print
```

On that site this put every plugin in the old paths, every time (tested
twice): 17 plugins "vanished" from Moodle's point of view.

**Don't run the database upgrade Moodle offers at this point.** Prune and
install again first. The lock restores the same versions, so afterwards there
is nothing to upgrade.

## Fix it

Check the list from the `find` above, then delete those folders and any parent
folders left empty, and install again:

```
find moodle -path moodle/public -prune -o -name version.php -print | xargs -n1 dirname | while read d; do rm -rf "$d"; rmdir -p --ignore-fail-on-non-empty "$(dirname "$d")"; done
composer install --no-dev --classmap-authoritative
find moodle -path moodle/public -prune -o -name version.php -print   # prints nothing when clean
```

A second `composer install` on its own is not enough: it puts back missing
plugins but never removes strays.

## Avoid it

Update core on its own first, then install:

```
composer update moodle/moodle --no-dev --classmap-authoritative && composer install --no-dev --classmap-authoritative
```

The first run touches only core, so the plugins can't race it; at worst they
are wiped. The second run sees the missing plugin folders and puts them back
under `public/`, now that core is in place. Keep doing the stray check until
you trust the routine on your setup.

To refresh core without changing its version (for example after files were
tampered with): `composer reinstall moodle/moodle --classmap-authoritative && composer install --no-dev --classmap-authoritative`.
This only works while `moodle/` exists. *Not yet tested; try it on a snapshot
before relying on it.*

## Limits of the check

The stray check looks for a `version.php` outside `moodle/public/` (core's own
`moodle/version.php` excepted). If plugins ever move outside `public/` (the
front-controller direction), that check stops working; comparing against the
paths from `composer show -P` would still work.

No Moodle tracker issue was found yet for loading plugins from `vendor/`,
which would remove the problem entirely.
