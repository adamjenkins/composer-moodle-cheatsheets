# Migrating a hand-built site to Composer

*Goes with video 4: Migrating an existing site.*

Do it on a copy of the site first.

1. **List the contrib plugins** on the current site:

   ```
   sudo -u www-data php admin/cli/uninstall_plugins.php --show-contrib
   ```

2. **Find each plugin a Composer source**, in this order:
   - on Packagist, moodle.org or CAMP: note its package name;
   - in a git repo with its own `composer.json`: add a `vcs` repository;
   - in a git repo without one: fork it and add a `composer.json`, re-tagging
     releases if its tags aren't `1.2.3` / `v1.2.3`
     ([boost-union-example.md](boost-union-example.md));
   - only a zip: put it in its own folder in `local-plugins/` with a small
     `composer.json` (`name`, `type`, `version`; see the README).

3. **Build `composer.json`** in a new project folder, starting from
   `moodle/seed` (see [`templates/site-composer.json`](../templates/site-composer.json)):
   core on the same `~5.x.0` as the old site, the repositories from step 2, and
   one `require` per plugin. Run `composer validate`.

4. **Rebuild in a fresh directory**, never on top of the old code:

   ```
   composer install --no-dev --classmap-authoritative
   find moodle -path moodle/public -prune -o -name version.php -print
   ```

   If the check lists anything, delete those folders and run
   `composer install --no-dev --classmap-authoritative` again
   ([why-plugins-vanish.md](why-plugins-vanish.md)).

5. **Compare the plugin lists.** Run the `--show-contrib` command from step 1
   against the new tree (pointed at a copy of the database) and check that every
   plugin from the old site is there, at the same or a newer version.

6. **Swap it in**: point the web server at the new `moodle/public/`, carry
   `config.php` across, then run the Moodle upgrade.

7. **Commit** `composer.json`, `composer.lock` and `local-plugins/` to the
   site's own git repo.
