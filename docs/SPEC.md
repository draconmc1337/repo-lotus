# Lotus Linux PKGBUILD Specification

**Status: frozen for v1.0.** This is the only PKGBUILD format lpm
understands. There is no legacy syntax, no fallback parser, and no
migration path inside lpm itself — a PKGBUILD that doesn't follow this
spec fails to parse, full stop.

> **Enforcement note:** lpm's parser currently only checks that `pkgname`
> and `pkgver` are non-empty. The character/format rules in §2.1–§2.3
> (lowercase-only names, no `v` prefix on versions, etc.) are conventions
> this spec requires of every packager — they are not yet rejected at
> parse time. Treat them as hard rules for anything merged into the repo
> regardless; adding real parser-level validation for these is listed as
> a soft/future item in §6.

---

## 1. File-level rules

- A PKGBUILD is a bash script. lpm parses it with a fast native C parser
  first; bash is only actually *executed* for `build()`/`check()`/`package()`,
  and as a fallback parser if the fast parser can't make sense of the file.
- **Key = value spacing**: write `key = "value"` (space before and after
  `=`) as the canonical Lotus style. `key="value"` (no spaces, Arch style)
  is also accepted by the parser, but is not the documented/canonical form
  — don't rely on it in examples or generated templates.
- **Comments**: `#` to end of line, same as bash.
- **Variable expansion**: `${pkgver}` and `${pkgname}` may be used inside
  string values (scalars and array elements) and are expanded against the
  values already defined earlier in the same file. Forward references
  (using a variable before it's assigned) do not work.
- Field order in the file does not matter to the parser, except that a
  variable must be assigned before something else expands it with `${...}`.

---

## 2. Scalar fields

| Field | Required | Type | Rules |
|---|---|---|---|
| `pkgname` | **yes** | string | Package name. See §2.1 for exact character rules. Used to derive the PKGBUILD's own filename (`pkgbuild_<pkgname>`) and the built package filename. |
| `pkgver` | **yes** | string | Upstream version string. See §2.2 for exact format rules. |
| `pkgrel` | **yes** | string | Lotus package release number (packaging revision). See §2.3. Bump this, not `pkgver`, when you fix the PKGBUILD itself without an upstream version change. |
| `pkgdesc` | recommended | string | One-line, human-readable description. No trailing period by convention. |
| `license` | recommended | string | SPDX identifier or short name (`MIT`, `GPL-3.0-only`, `Apache-2.0`). Single value — if a package is multi-licensed, pick the primary/binding one and note the rest in `pkgdesc` or a comment. |
| `pkgtype` | no | string | `"source"` (default) or `"binary"`. Anything else is treated as `"source"`. Determines whether lpm expects to run `build()`/`package()` or fetch a prebuilt `.lpkg`. |

### 2.1 `pkgname` — exact character rules

**Important, and easy to miss: lpm's dependency resolver matches names with
a plain, case-sensitive `strcmp()` (`dep.c`) — there is no case-insensitive
fallback anywhere in the codebase.** `"Python3"` and `"python3"` are two
completely unrelated package names as far as lpm is concerned. Getting
casing wrong doesn't produce a warning; it produces a dependency that
silently never resolves. This is why lowercase-only isn't just a style
preference here — it's the only way to guarantee two packagers, or the
same packager six months apart, don't accidentally create a name collision
that *looks* like a duplicate but isn't one internally.

**Rules:**
- Lowercase ASCII letters (`a`–`z`), digits (`0`–`9`), hyphen (`-`), and
  underscore (`_`) only.
- Must start with a lowercase letter or digit — not `-` or `_`.
- No uppercase letters, no spaces, no Unicode, and none of:
  `$ % ^ & * ( ) + = { } [ ] | \ : ; " ' < > , . ? / ~ \` !`

| Wrong | Right | Why |
|---|---|---|
| `BusyBox` | `busybox` | Uppercase — would silently fail to match `depends = ("busybox")` written by anyone else. |
| `Python3` | `python3` | Same reason — digits are fine, uppercase letters aren't. |
| `my package` | `my-package` | No spaces; use `-` or `_` as a word separator. |
| `lib++` | `libxx` or `lib-plusplus` | No special characters. |
| `-foo` | `foo` | Can't start with a separator character. |

### 2.2 `pkgver` — exact format rules

`pkgver` is compared with lpm's own `version_compare()` (`util.c`), which
splits the string into alternating digit/alpha runs on `.` and `-`
boundaries and compares them chunk by chunk. A prefix character that isn't
part of that chunk structure — most commonly a `v`/`V` someone copies
straight from a GitHub tag — throws the comparison off from the very first
chunk, comparing an alpha run against what should have been a numeric one.
The safe rule is: **`pkgver` is exactly the upstream version number, and
nothing else.**

**Rules:**
- Digits, letters, `.`, and `-` only, in a pattern that reads as a version
  (e.g. `1.2.2`, `2024.06`, `1.2.2-beta`).
- **No `v`/`V` prefix.** If upstream tags releases as `v1.2.2`, `pkgver`
  is `1.2.2` — strip it yourself when writing the PKGBUILD.
- No leading or trailing whitespace.
- **Epoch is supported**, in the form `epoch:version` (e.g. `2:1.2.2`) —
  `version_compare()` explicitly parses everything before a `:` as a
  numeric epoch that's compared before the rest of the version. Use this
  only for the rare case where upstream's versioning scheme changed in a
  way that breaks normal ordering (e.g. switched from date-based to
  semver and the new scheme sorts lower) — not as a default.

| Wrong | Right | Why |
|---|---|---|
| `v1.2.2` | `1.2.2` | `v` breaks chunk-by-chunk comparison against any version without it. |
| `V1.2.2` | `1.2.2` | Same, capital or not. |
| `1.2.2 ` | `1.2.2` | Trailing whitespace becomes part of the last chunk. |
| `release-1.2.2` | `1.2.2` | Only the version itself — packaging metadata belongs in `pkgrel`, not `pkgver`. |

### 2.3 `pkgrel` — exact format rules

- A positive integer, written as a string: `"1"`, `"2"`, `"3"`, ...
- No decimals, no letters, no leading zeroes.
- Starts at `"1"` for a package's first packaging of a given `pkgver`.
  Bump it when you change the PKGBUILD itself (a patch, a build flag, a
  fixed checksum) without upstream releasing a new version; reset it to
  `"1"` when `pkgver` changes.

| Wrong | Right |
|---|---|
| `"1.1"` | `"1"`, then `"2"` for the next revision |
| `"r1"` | `"1"` |
| `"01"` | `"1"` |



---

## 3. Dependency & metadata arrays

All of these are bash arrays. **Omit any array you don't need** — an
absent array is exactly equivalent to an empty one; there's no need to
write `depends = ()` for a package with no dependencies.

| Field | Element format | Meaning |
|---|---|---|
| `depends` | `"name"` or `"name>=ver"` / `"name<=ver"` / `"name=ver"` | Runtime dependencies. Version operators are optional; a bare name means "any version, if installed." |
| `makedepends` | `"name"` | Build-time-only dependencies. Not required at runtime; not recorded against the installed package. |
| `recommends` | `"name"` | Soft dependencies — offered at install time, never force-installed, never block install if absent. |
| `conflicts` | `"name"` | Packages that cannot be installed at the same time as this one. |
| `replaces` | `"name"` | Old package name(s) this package supersedes (rename support) — installing this package considers the listed name(s) satisfied/superseded. |
| `groups` | `"name"` | Arbitrary group tags (e.g. `"xlib"`) used for bulk operations, not dependency resolution. |
| `backup` | `"relative/path"` | Config file paths, relative to the install root, that survive upgrades/reinstalls instead of being silently overwritten. |

Practical limits (parser-enforced, not usually worth hitting): up to 128
entries for `depends`/`makedepends`/`recommends`/`conflicts`/`replaces`/
`groups`, up to 64 for `backup`.

Version operator parsing (`dep_satisfied()`): `>=`, `<=`, and `=` are the
only supported operators. `>` and `<` (strict) are not currently
supported — use `>=`/`<=` even when you mean strict, or omit the operator
entirely if any installed version is acceptable.

---

## 4. `sources` / `checksums` — the core of this spec

This is the part that replaced the old Arch-style scalar fields, and it's
the part to get right.

```bash
sources = (
    "https://example.org/foo-${pkgver}.tar.xz"
    "patches/musl-fix.patch"
)

checksums = (
    "sha512:aabbcc...."
    "SKIP"
)
```

**Rules:**

- `sources` is a bash array. Each element is either a full URL (fetched
  over the network) or a path relative to the PKGBUILD's own directory
  (used as-is, typically a patch file you ship alongside the package).
  The parser never rewrites, reinterprets, or relocates these strings —
  whatever you write is exactly what the downloader receives.
- `checksums` is a **positionally paired** array: `checksums[i]` describes
  `sources[i]`, same index, no exceptions. If you add a source in the
  middle of the array, its checksum must be inserted at the same position
  — appending it at the end will silently pair it with the wrong source.
- Each `checksums` entry is one of:
  - `"sha512:<128 hex chars>"` — verified with SHA-512
  - `"sha256:<64 hex chars>"` — verified with SHA-256
  - `"md5:<32 hex chars>"` — verified with MD5 (legacy upstream sources
    only; prefer sha256/sha512 for anything you control)
  - `"SKIP"` — explicitly unverified. Appropriate for patch files you
    wrote yourself and can audit by reading; **not** appropriate for
    upstream tarballs.
- The algorithm is read **entirely from the prefix** — there is no
  separate field per algorithm, and no auto-detection by hash length.
  Get the prefix right or the entry won't verify as anything.
- A missing `checksums` entry (fewer checksums than sources) is treated
  as unverified for that source, with a warning — not a hard error. Don't
  rely on this; it exists to avoid breaking builds over an author's
  oversight, not as an intentional way to skip verification silently.
- **Whitespace alone separates array elements.** Multi-line (one per
  line, blank lines allowed) and single-line `sources = ("a" "b")` are
  both valid. A semicolon or comma between elements is tolerated but
  never required — don't write tooling or docs that assume either is
  needed.
- Up to 32 entries in each of `sources`/`checksums`.

**Explicitly removed, never coming back:** `source`, `source2`, `source3`,
`sha256sums`, `sha512sums`, `md5sums`. A PKGBUILD using any of these has
zero sources/checksums as far as lpm is concerned — it is not a warning,
it is a silent empty result, so don't leave old-format files half-migrated.

---

## 5. Build functions

| Function | Required | Runs as | Purpose |
|---|---|---|---|
| `build()` | no | unprivileged, in `$srcdir` | Compile. Omit for packages needing no build step (e.g. pure data/scripts). |
| `check()` | no | unprivileged | Test suite. Only run if `--strict`/config says test failures should be fatal, or explicitly requested; otherwise informational. |
| `package()` | **yes** | unprivileged, writes to `$pkgdir` | Stage the final install tree. This is the only function lpm actually requires — everything installed comes from what ends up under `$pkgdir` here. |

Available inside these functions: `$srcdir` (extracted sources),
`$pkgdir` (staging root — install here with `DESTDIR="$pkgdir"`-style
invocations), and `${pkgname}`/`${pkgver}`/`${pkgrel}`.

**`uninstall()` is not supported.** lpm detects whether the function
exists (for diagnostic/legacy-detection purposes) but **will never call
it**. All removal is handled by lpm itself via the recorded file list.
Do not write one expecting it to run — write hooks (a separate mechanism,
outside this spec) if you need removal-time behavior.

---

## 6. What's frozen vs. what may still evolve

**Frozen — will not change without a major spec version bump:**
- `sources`/`checksums` positional pairing and prefix-based algorithm selection
- One syntax only; no legacy field names ever recognized again
- `package()` as the only required function; `uninstall()` never executed
- Checksum prefixes: `sha512:` / `sha256:` / `md5:` / `SKIP`

**Soft — may change in a minor spec revision:**
- Exact set of recognized `pkgtype` values
- `groups` semantics beyond "tag for bulk operations"
- Hook mechanism for pre/post install/remove (not yet part of this document)
- Whether strict version operators (`>`, `<`) get added to dependency specs
- Parser-level enforcement of the §2.1–§2.3 naming/format rules (currently
  spec-only conventions, not rejected at parse time — see enforcement note
  at the top of this document)

If either list changes, this document's version marker (below) is bumped
and the change is called out in `CHANGELOG.md` the same way any other
breaking lpm change is.

---

**Spec version:** 1 (matches lpm 1.5.0's `sources=()`/`checksums=()` format)
