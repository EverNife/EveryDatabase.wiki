# Building from Source

**What this page covers:** how to compile and locally publish EveryDatabase — the single-JDK build
(JDK 25 launcher), the Jabel dual-target that turns Java 17 *source* into Java 8 *bytecode*, the
`gradlew` tasks you'll actually use, and `publishToMavenLocal`.

---

## The 60-second version

```bash
git clone https://github.com/EverNife/EveryDatabase.git
cd EveryDatabase

# One JDK for the whole build — JDK 25.
export JAVA_HOME=/path/to/jdk-25            # PowerShell: $env:JAVA_HOME = "C:\path\to\jdk-25"

./gradlew :core:build                       # compile + run every test in :core
```

That's it: a single JDK 25 builds, tests, and runs everything. The published jars still target
**Java 8** — the build arranges that for you (see [Jabel](#how-java-17-syntax-becomes-java-8-bytecode)
below). No second JDK to configure by hand.

> 📌 **Note** — the wrapper pins **Gradle 9.5.1**, which launches on a JDK 25 launcher directly.
> Always invoke through `./gradlew` (PowerShell: `.\gradlew`) so the wrapped version is used.

---

## Prerequisites

| Need | Why |
|---|---|
| **JDK 25** | The only JDK you set up by hand. It launches Gradle, compiles & runs all *test* code, and drives the toolchain. |
| **JDK 17** (auto-detected) | Compiles the *production* sources (Jabel rides javac internals frozen at 17). Gradle auto-detects an installed JDK 17 in the usual spots (e.g. `~/.jdks`) — no manual wiring, but it must already be installed (no toolchain auto-download is configured). |
| **Docker** (optional) | Only for the SQL/Mongo integration suites against real servers. Without it, build with `-PnoDocker`. See [[Running the Tests]]. |

> 💡 **Tip** — point `JAVA_HOME` at JDK 25 and you're done. If Gradle can't locate a JDK 17 for the
> production compile, install one (e.g. Temurin 17) so toolchain auto-detection can find it; you never
> reference it directly on the command line.

---

## How Java 17 syntax becomes Java 8 bytecode

EveryDatabase is **authored in modern Java but ships Java 8 bytecode**. The whole arrangement lives
centrally in the root `build.gradle` and applies to `:core`, `:libby`, and `:manager`:

- The project-wide **toolchain is Java 25** (`languageVersion = JavaLanguageVersion.of(25)`) — it
  compiles and runs every *test*, with the full modern API.
- For those three modules, **`compileJava` is overridden**: it runs on a **JDK 17 compiler** with
  `options.release = 8`, and the [Jabel](https://github.com/bsideup/jabel) annotation processor lifts
  javac's source-level check so Java 17 *syntax* (switch expressions, `var`, text blocks, `instanceof`
  patterns, records-as-syntax, …) emits **Java 8 bytecode**.

```groovy
// root build.gradle — the production-compile override (abridged)
configure([project(':core'), project(':libby'), project(':manager')]) {
    dependencies {
        annotationProcessor libs.jabel
        compileOnly         libs.jabel
    }
    compileJava {
        sourceCompatibility = 17        // Java 17 *syntax* (IDE hint; Jabel lifts the check)
        options.release = 8             // Java 8 *bytecode* and *API* floor
        javaCompiler = javaToolchains.compilerFor {
            languageVersion = JavaLanguageVersion.of(17)
        }
    }
}
```

Two consequences worth internalizing before you touch production code:

> ⚠️ **Gotcha** — production code may use Java 17 **syntax**, but must stay Java-8-runtime-safe: **no
> Java 9+ library APIs.** `options.release = 8` enforces this at compile time. (This is why, e.g.,
> `StorageExecutors` *reflects* `newVirtualThreadPerTaskExecutor` instead of calling it directly —
> the API doesn't exist on a Java 8 floor.) Test code is unrestricted up to Java 25.

> ⚠️ **Gotcha** — the production compiler is pinned to **JDK 17 specifically**, not the toolchain's 25.
> Jabel rides javac internals that changed after JDK 17, so production compilation can't follow the
> toolchain upward. Don't "simplify" the build by deleting the `compileJava` override — it would break
> the Java 8 target.

`:standalone` has **no sources** — it's a shadow/relocation packaging module over `:core`, so the
dual-target override doesn't apply to it. See [[Project Layout]] and [[Distribution Flavors]].

---

## The tasks you'll actually run

The Gradle module paths are `:core`, `:standalone`, `:libby`, `:manager`.

```bash
./gradlew :core:build                  # compile + run all :core tests
./gradlew :core:test                   # run all :core tests
./gradlew :core:test -PskipStress      # skip the @Tag("stress") 10k-record suites (much faster)
./gradlew :core:test -PnoDocker        # no Docker — SQL/Mongo suites self-skip
./gradlew :manager:test                # the refs/caching add-on (embedded backends; multi-backend self-skips w/o Docker)
./gradlew build                        # build every module
```

Run one class or one method:

```bash
./gradlew :core:test --tests "*MariaDbStorageTest"
./gradlew :core:test --tests "*MariaDbStorageTest.inTransaction_commit_savesAreVisible"
```

Full test mechanics — Docker compose, throwaway databases, the self-skip behavior — are on
[[Running the Tests]].

> 📌 **Note** — `-parameters` is set on both `compileJava` and `compileTestJava`, so parameter names
> survive into the compiled jars (handy for reflection-based mapping). Don't strip it.

---

## Publishing locally

To consume your local build from another project on the same machine, publish to your Maven cache
(`~/.m2/repository`):

```bash
./gradlew :core:publishToMavenLocal        # jar + sources + pom for everydatabase-core
./gradlew publishToMavenLocal              # all modules at once
```

Each module sets its own `everydatabase-*` artifactId under group `br.com.finalcraft.everydatabase`,
version **1.0.1**. Then point the consumer at `mavenLocal()`:

```groovy
repositories { mavenLocal() }
dependencies {
    implementation 'br.com.finalcraft.everydatabase:everydatabase-core:1.0.1'
}
```

> 💡 **Tip** — publishing to the *remote* Maven repo (`maven.petrus.dev/public`) is credential-gated
> (`PETRUSMAVEN_ACTOR` / `PETRUSMAVEN_TOKEN` env vars) and is a maintainer action. For local
> development always use `publishToMavenLocal`. Artifact coordinates and the install snippets live on
> [[Installation]].

---

## Build invariants not to regress

A few Gradle-9 / shadow quirks are already handled in the build. If you edit the build scripts, keep
them:

- Every test JVM needs `testRuntimeOnly libs.junit.platform.launcher` — Gradle 9 stopped providing the
  JUnit Platform launcher from its own distribution. It's declared once for all `subprojects`;
  `:standalone` re-adds it to its replaced `smokeTest` classpath.
- `shadowJar` (in `:standalone`) needs `duplicatesStrategy = DuplicatesStrategy.INCLUDE`, or
  `mergeServiceFiles()` silently keeps only the **first** `META-INF/services/java.sql.Driver` entry —
  and the bundled drivers stop being discoverable.

---

## See also

- [[Running the Tests]] — Docker compose, throwaway DBs, `-PnoDocker` / `-PskipStress`.
- [[Project Layout]] — the module map and the core package tree.
- [[Distribution Flavors]] — what `:core` / `:standalone` / `:libby` each produce.
- [[Dependency Versions & Overrides|Dependency-Versions-and-Overrides]] — the Java floors and pinned dependency lines.
- [[Editing this Wiki]] — the submodule edit/commit/push flow for these docs.
