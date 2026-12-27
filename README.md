# PHP Legacy Backports

This project collects patched PHP builds, shared PECL source trees and the records needed to rebuild them.

Older applications often depend on a specific PHP version, extension ABI, SAPI or operating system release. This work helps recover those environments and gives migration teams a way to compare new behavior with the original system.

This is the information center for the PHP backports. Debian packages and their build recipes live in the matching PHP release projects. PECL modules are being developed in the PHP 5.4 project. Their source archives and finished patched trees will move to branches here after that work is complete.

Project site and coverage matrix: <https://php-legacy-backports.dont-stop-me-now.com/>

## Current coverage

| PHP | Distribution | Architecture | Status | Details |
| --- | --- | --- | --- | --- |
| 5.4.45 | Debian 7 Wheezy | amd64 | Published | CLI, CGI, FPM, Apache module and filter, embed, and packaged extensions. See the [PHP 5.4 project](https://php54-legacy-backports.dont-stop-me-now.com/). |
| 5.3 | Ubuntu 12.04 Precise | To be established | Planned | Initial target after the PHP 5.4 baseline. |
| 5.5 | Ubuntu LTS target | To be established | Planned | OPcache is developed from the PHP source tree for this generation. |
| 5.6 | Debian target | To be established | Planned | Includes review and backport of applicable fixes to bundled OPcache. |

Apache 2.2 backports are maintained in a [separate project](https://apache22-legacy-backports.dont-stop-me-now.com/).

The website catalogs Debian 7 and later, plus Ubuntu LTS releases from 12.04 onward. A catalog entry does not imply that packages are available. Published builds list their architectures, SAPI, modules and verification results separately.

## PECL source branches

PECL extensions are being developed and tested in the PHP 5.4 project. They stay there during active development. When a module is ready, its upstream archive, checksum, patch history and finished source tree will be imported into a branch named after the module. The branch will record the PHP versions checked with that revision.

PHP build projects pin a module branch to a commit or release tag. Each project keeps its own packaging, PHP core patches and branding. OPcache is PECL on earlier PHP releases and part of the PHP source tree in PHP 5.5 and 5.6, so fixes for those versions go into `ext/opcache`.

## Goals

- Preserve sources and build instructions so people can recover old PHP environments.
- Fix known security and stability problems while retaining compatibility required by existing applications.
- Keep each change traceable so its cause and result are available to future maintainers.
- Test whether a published stack can be restored from an offline archive.

## Reporting a problem

Use [GitHub Issues](https://github.com/amaxcz/php-legacy-backports/issues) for the matrix, website and shared extension sources after module branches are available. Report package and build problems in the PHP release project that produced them. Include PHP and module versions, distribution, architecture, SAPI, reproduction steps and test output.

## Repository layout

- `main` contains this README and public project documentation.
- `gh-pages` contains the static website source published by GitHub Pages.
- Future module branches contain archived upstream source and the shared patched source for one PECL module.
- The local workspace's `work/` directory contains the strategic plan and private working notes. It is not part of this public checkout.

## License

Project documentation and original metadata are MIT licensed. Imported extension source keeps its upstream license. Check the module branch before redistributing it.
