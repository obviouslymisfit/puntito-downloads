# Puntito downloads

Puntito by Sandia Creative lets signed-in editors change a WordPress site's content from the front end: they click a dot next to a title, text, image or section, edit it in place, in any language the site offers, and can review or restore every change in Puntito's change history.

This public repository contains only the release packages and these instructions. The source code remains private.

## Install

1. Open the [latest release](https://github.com/obviouslymisfit/puntito-downloads/releases/latest) and download `puntito-<version>.zip`.
2. In WordPress, go to Plugins > Add New > Upload Plugin, choose the zip and activate Puntito.
3. On the site, while signed in, choose **Puntito · Edit content** in the toolbar and click a dot to edit.

Requires WordPress 6.6+ and PHP 8.2+. ACF or ACF Pro is optional, for editing custom fields.

## Update

From version 0.13.0 on, Puntito shows new versions in the normal WordPress update screens (Dashboard > Updates and the Plugins list), with their release notes, and any administrator can install them there. No account, key or token is needed. Earlier versions are updated once by uploading the new zip the same way as above and confirming the replacement.

Updates keep Puntito's change history.

## Release files

Each release contains:

- `puntito-<version>.zip`: the plugin.
- `puntito-update.json`: version information that installed copies of Puntito read to find updates.

Only stable releases are offered as updates.

## License

GPLv2 or later.
