# Why preserve legacy PHP

## Keep working systems recoverable

Old applications remain in restored backups, internal services, migration projects, commercial products, laboratories and industrial systems. Their owners may depend on a particular PHP ABI, SAPI, extension or operating system image. A move to a new platform takes investigation and engineering work. A patched, documented PHP build can make the original environment usable while that work proceeds.

## Leave a checkpoint people can rebuild

This project keeps source code, patch history, build recipes and evidence together. The checkpoint matters if an archive disappears, a build service closes or the people who remember a decision move on. It should let another engineer restore a known stack in a clean virtual machine and understand what is running.

## Carry lessons into new software

Old C code makes hidden assumptions visible. A bounds bug, lifetime error or extension interface mismatch can become a concrete regression case for newer code. The goal is to preserve that lesson with the fix, its explanation and a reproducible check.

## Scope and limits

Packages reduce known defects in the PHP layer and preserve compatibility for selected systems. They do not update the operating system as a whole. Each published combination names its distribution, PHP version, architecture, SAPI and tested modules so operators can choose a release based on evidence.

Where a system can be migrated safely, migration is the right long term direction. These backports help with systems that need recovery, comparison, or a staged transition.
