# Making your plugin Composer-friendly

*Goes with video 5: Making your plugin Composer-friendly.*

## The checklist

1. A `composer.json` in the repo root with `name`
   (`vendor/moodle-<type>_<plugin>`), `type` (`moodle-<type>`), `license`, and
   `require` on `moodle/composer-installer`. Optionally a `moodle/moodle`
   range, so Composer refuses incompatible cores (Scribbles uses
   `">=5.2 <5.4"`).
2. No `version` line; Composer reads versions from tags.
3. Tags Composer can read: `1.2.3` or `v1.2.3`. Not `v5.3-r6`.
4. Publish it: Packagist (submit the repo URL once), or CAMP, or let people
   add a `vcs` entry.
5. If you keep one branch per Moodle version, add the `composer.json` to every
   branch you tag from.

## The file

[`templates/plugin-author-composer.json`](../templates/plugin-author-composer.json):

```json
{
  "name": "yourname/moodle-local_example",
  "description": "One line saying what the plugin does.",
  "type": "moodle-local",
  "license": "GPL-3.0-or-later",
  "require": {
    "moodle/composer-installer": "*",
    "moodle/moodle": ">=5.2 <5.4"
  }
}
```

- The `type` is `moodle-` plus the plugin type, which is everything before the
  first underscore of the component: `mod_quiz` is `moodle-mod`,
  `assignsubmission_recording` is `moodle-assignsubmission`.
- If the name follows `vendor/moodle-<type>_<plugin>`, the installer works out
  the folder by itself. Otherwise add `"extra": { "installer-name": "<plugin>" }`.

## Why not version

A `version` in `composer.json` clashes with the tags. It belongs only in a
plugin with no git at all (a folder in a site's `local-plugins/`).

## Further reading

HQ's guidance is the Composer page on moodledev.io
([docs/5.3/guides/composer](https://moodledev.io/docs/5.3/guides/composer)).
It covers sites and the installer, but says little about tagging, Packagist or
CAMP.
