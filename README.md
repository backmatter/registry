# pqty registry

The published index of the [pqty](https://github.com/backmatter/pqty) package
registry: LaTeX packages that TeX Live does not have, such as conference and
thesis styles. It is served at <https://backmatter.github.io/registry>.

```sh
pqty search neurips
pqty add neurips@2025
```

**Do not edit this repository to add or fix a package.** The sources are in
[`registry/`](https://github.com/backmatter/pqty/tree/main/registry) of the pqty
repository; follow
[the guide](https://github.com/backmatter/pqty/blob/main/docs/adding-a-package.md)
there.

## How it works

The [workflow](.github/workflows/publish.yml) runs once a day. If the sources
changed, it builds a new snapshot and typesets every test paper with it. It
signs the index, commits the files to the
[`published`](https://github.com/backmatter/registry/tree/published) branch, and
deploys that branch. Without changes, it only renews the signature, once a week.

Published files are never changed or removed, except for `registry.json` and
the release histories in `packages/`, which grow. The
[format](https://github.com/backmatter/pqty/blob/main/docs/registry-format.md),
the reasons for
[this setup](https://github.com/backmatter/pqty/blob/main/docs/adr/0001-registry-hosting.md),
and [how to replace a signing key](https://github.com/backmatter/pqty/blob/main/docs/adr/0002-registry-trust.md)
are documented with pqty.

## Licenses

Each package has its own license, which `pqty info <name>` shows. Files below
`objects/` are unmodified copies whose license allows that. All other packages
are listed with a link to their author. If you hold rights to a package and
want it changed or removed, please
[open an issue](https://github.com/backmatter/pqty/issues).
