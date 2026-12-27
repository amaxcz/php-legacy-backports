# Shared PECL source branches

PECL extensions are currently being developed and tested inside `php54-legacy-backports`. This repository will receive an extension only after that work is ready to share.

For each ready extension, create a branch named for the module. Import its upstream source archive and checksum, then preserve the patch history and final patched tree from the PHP 5.4 project. Record the upstream version, license, source archive, patch provenance, and tested PHP versions in the branch.

The PHP 5.4 project remains the active development home until handoff. Its package build, PHP core patches and project branding remain in that project. Other PHP build projects consume a pinned commit or tagged snapshot from the shared branch and keep their own distro packaging and branding.

OPcache has two source paths. PHP 5.3 and 5.4 use the PECL branch. PHP 5.5 and 5.6 carry bundled OPcache under `ext/opcache`, so applicable fixes must be reviewed and adapted there.
