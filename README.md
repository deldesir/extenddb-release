# extenddb-release

Builds of [ExtendDB](https://github.com/ExtendDB/extenddb), a DynamoDB-compatible server, for its
PostgreSQL backend on Linux x86-64, published as releases of this repository.

The project publishes no binary for that backend. This repository carries no source and no change
of its own: one workflow clones upstream at the tag being released, builds it with the Rust
toolchain the tag asks for, and publishes the binary, its gzipped copy and a `SHA256SUMS` file as the
release's assets. A release here is named after the upstream tag it was built from.

Installers verify the binary against `SHA256SUMS` and refuse it otherwise.

ExtendDB is licensed under Apache-2.0. Each release carries upstream's `LICENSE`, `NOTICE` and
`SOFTWARE-LICENSE-NOTICES.html` from the same tag next to the binary. The files of this repository
are under the same license (`LICENSE`).
