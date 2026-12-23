# `node-marked` — `backport` packaging

Ubuntu's **`node-marked` 18.0.6+~cs7.2.17-2** from `stonking` (26.10), rebuilt
for `resolute` (26.04) and published to the `Forgejo` Debian registry.

`Resolute` ships `node-marked` 4.2.3. The `nodejs` 24.22.3 `backport` builds its
documentation with a generator that calls `this.parser.parseInline`, which the
4.x API doesn't have, so that build fails on `resolute` without this package.
Its build container has the registry as an apt source, and
`~ubuntu26.04~ppaN` sorts above the archive's version, so `nodejs` picks this up
with no change of its own.

## What this repository contains

**Only `debian/`.** The upstream source isn't committed. The build fetches it
from the `.dsc` named in `.forgejo/upstream.conf`, and `dpkg-source -x` checks
every tarball against the `.dsc`'s own SHA-256 sums.

## Changes from `stonking`

`debian/` is `stonking`'s `18.0.6+~cs7.2.17-2` apart from two changes.

**`node-unicode-17.0.0` becomes `node-unicode-16.0.0`**, in `debian/control`,
`debian/nodejs/extlinks` and
`debian/patches/0004-Fix-build-of-github-slugger.patch`. `Resolute` has no
`node-unicode-17.0.0`, and backporting it means backporting `unicode-data` 17
and three alias packages behind it. The data is used for one thing: generating
the regular expression `github-slugger` uses to build heading IDs. Upstream
generates it from Unicode 13; Debian's patch moves it to 17. Unicode 16 is
closer to what upstream ships than 17 is, and differs only for characters added
in Unicode 17.

**The bundled extensions are tested against the `marked` built here.**
`debian/nodejs/marked-gfm-heading-id/test` and
`debian/nodejs/marked-mangle/test` map `marked` to the tree's own
`lib/marked.esm.js`. Without that, `jest` loads whatever is installed in
`/usr/share/nodejs`. On `stonking` that's already 18.x. On `resolute` it's 4.2.3,
installed because `node-marked-man` depends on it, and the tests fail on the
renderer API that 4.x lacks.

`.forgejo/registry-upload` also extracts the source with `--skip-patches`, so
that the build applies this repository's `debian/patches` rather than the ones
in the `.dsc`. A plain extract applies the `.dsc`'s patches, and replacing
`debian/` afterwards doesn't undo them.

## The sibling it needs

`node-marked-man` is a build dependency of this package, and `resolute` ships
only 1.3.6-1, which the 18.0.6 built here declares `Breaks` against. So on
`resolute` this package blocked its own rebuild the moment the registry
carried it, and an apt preference pinning it to -1 during its own build was
the workaround. The `node-marked-man` repository next door publishes 2.1.1-2,
which clears that bound, so the pin came out on 2026-12-23 and the chain
resolves on its own.

**The pair moves together, and the sibling publishes first.** If a build here
fails resolving its build dependencies, look there before looking here.

## Versioning

`<upstream>~ubuntu<release>~ppaN`, for example
`18.0.6+~cs7.2.17-2~ubuntu26.04~ppa1`. `N` is read back from what the registry
already publishes for that series, so rebuilding an unchanged upstream bumps
the revision rather than colliding.

## Rebasing onto a newer upstream

1. Find the new `.dsc` in `stonking`'s pool, or a later series once `resolute`
   can satisfy its build dependencies.
2. Update `UPSTREAM_DSC` in `.forgejo/upstream.conf`.
3. Replace `debian/` with the new source's, then make both changes above
   again, the first only if `node-unicode-17.0.0` is still missing from
   `resolute`.
4. Push. CI rebuilds for every series in the matrix.

## Installing

The packages are `node-marked` and `libjs-marked`.
