# Coverage model

The coverage matrix catalogs Debian 7 and later, plus Ubuntu LTS releases from 12.04 onward. The catalog can include releases without a PHP build. A package claim must point to a real published package set.

Each target records distribution and codename, PHP version, architecture, package version, publication state and last verified date. It also records available SAPI, module source and version, package name, and the level of testing for each combination.

Use the following distinctions:

- **Catalog** means the operating system release is included in the catalog.
- **Planned** means it is a project target without an active build.
- **In progress** means source or packaging work is underway.
- **Built** means packages were produced but are not yet published.
- **Published** means the packages are in the project repository.
- **Verified** means the named package set passed the recorded checks.
- **Paused** means work is waiting on a named blocker.

SAPI and module checks are tracked separately. A module present in a package is not automatically considered tested in every SAPI. The matrix links to package indexes and verification evidence where available.
