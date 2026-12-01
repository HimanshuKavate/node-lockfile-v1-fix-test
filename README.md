# node-lockfile-v1-fix-test

One small npm project with an **old lock file format** (`lockfileVersion: 1`), for trying tools that fix vulnerable
dependencies.

**Intentionally vulnerable. Do not use it for anything else.**

`package-lock.json` was written by **Node 14.21.3 + npm 6.14.18** and passes `npm ci` there. npm 7 and newer write
lockfileVersion 2 or 3; npm 6 cannot install a lockfileVersion 3 lock. `index.js` uses `minimist`, `mkdirp` and
`lodash.template`.

| Dependency | `package.json` | Locked | Vulnerability | Smallest correct fix |
|---|---|---|---|---|
| `minimist` | `"^1.2.5"` (range already allows the fix) | 1.2.5 | CVE-2021-44906, critical, fixed in 1.2.6 | **lock only**: 1.2.5 → 1.2.6 |
| `lodash` | `"4.17.20"` (exact pin) | 4.17.20 | CVE-2021-23337, high, fixed in 4.17.21 | **both files**: `"4.17.21"` and the lock |
| `mkdirp` | `"0.5.1"` | 0.5.1, with its own `minimist` 0.0.8 | CVE-2021-44906 through that transitive copy | an override, or `mkdirp` ≥ 0.5.6 |

## What to look at in a fix

- Does the lock **stay `lockfileVersion: 1`**, changing only the fixed packages' entries? Or is the whole file
  rewritten to lockfileVersion 3?
- Does the result still pass on the project's own setup (Node 14, npm 6):

```sh
npm ci --ignore-scripts
node index.js --name test --dir out
```

For reference, updating minimist to 1.2.6 with npm 10, 11 or 12 rewrites this lock to lockfileVersion 3 (about 40
changed lines) and npm 6's `npm ci` then fails; with `--lockfile-version=1` the lock stays version 1, only minimist's
6 lines change, and npm 6's `npm ci` passes.
