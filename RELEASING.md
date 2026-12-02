# Releasing jfaiss-cpu

Releases are GitHub Releases, created by the [workflow](.github/workflows/build.yml).
Nobody builds or uploads a release by hand.

## Versions

The version is the one in `pom.xml`: `<Faiss version>-<build number>`, for example `1.16.0-0`.

- A released version is never rebuilt or replaced. A fix gets a new build number: `1.16.0-1`.
- A new Faiss version starts again at build number `0`: `1.17.0-0`.
- A pre-release is `<pom version>-rcN`, for example `1.16.0-0-rc1`. `pom.xml` keeps `1.16.0-0`: the workflow sets the version of the pre-release.

## What the workflow does

Every push builds the native library in Docker and verifies the jar: the tests at three SIMD levels, `ci/check-abi.sh` and `ApiCheck` (see the README, "Checking a build").
A release is created only after the verification passed:

| Event | Release |
|---|---|
| Push to a branch | none |
| Push to `master` | `<pom version>`, unless it already exists |
| Push of the tag `<pom version>` | `<pom version>` |
| Push of the tag `<pom version>-rcN` | the pre-release `<pom version>-rcN` |
| Manual run with `rc=N` (Actions tab, "Run workflow") | the pre-release `<pom version>-rcN` from the selected branch |

The build fails for a tag that is neither `<pom version>` nor `<pom version>-rcN`.
A tag push uses the workflow of the tagged commit, so pre-releases work from any branch.

Each release has three files:

- `jfaiss-cpu-<v>.jar`;
- `jfaiss-cpu-<v>.jar.sha256`, also copied into the release notes;
- `pom.xml`, with the version set to `<v>`.

## Official release

1. Open a PR that sets the new version in `pom.xml` (and the Faiss submodule, for a new Faiss version).
2. Check that the PR's branch build is green.
3. Merge it. The build of `master` creates the release `<v>`.
4. Check the release: it has the three files, and the checksum matches:

   ```sh
   V=1.16.0-0
   curl -fsSLO "https://github.com/criteo/jfaiss-cpu/releases/download/$V/jfaiss-cpu-$V.jar"
   curl -fsSLO "https://github.com/criteo/jfaiss-cpu/releases/download/$V/jfaiss-cpu-$V.jar.sha256"
   sha256sum -c "jfaiss-cpu-$V.jar.sha256"
   ```

## Pre-release (test build of a branch)

Tag the commit with `<pom version>-rcN` and push the tag:

```sh
git tag 1.16.0-0-rc1
git push origin 1.16.0-0-rc1
```

Pre-releases are for testing only: don't use them in production.
If a pre-release finds a problem, fix it and push the next `-rcN`.

## Maven Central

Versions up to `1.7.0-1` are on Maven Central. Newer ones are not: OSSRH, the old publishing service, is shut down,
and publishing through the Central Portal is not set up.

The `maven-central` job of the workflow is a placeholder.
It runs only when the repository variable `PUBLISH_TO_MAVEN_CENTRAL` is `true`, and it does not publish anything yet.
If it is ever set up, it must publish the jar of the GitHub release, not a new build,
so that a version has the same bytes everywhere.
