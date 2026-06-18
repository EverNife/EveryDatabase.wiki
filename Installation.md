# Installation

**What this page covers:** the Maven repository, the three distribution flavors at a glance,
pick-one guidance, and a copy-pasteable dependency block. All three flavors expose the **exact same
API** — they differ only in *how* the dependency set reaches your classpath.

> 📌 **Note** — pick **exactly one** flavor. They all carry the same backend code; mixing two on one
> classpath only invites duplicate-class headaches.

---

## The smallest thing that works

Add the repository and the **recommended** flavor (`everydatabase-core`), and you're done — every
backend works out of the box.

**Gradle**

```groovy
repositories {
    maven { url 'https://maven.petrus.dev/public' }
    mavenCentral()
}

dependencies {
    implementation 'br.com.finalcraft.everydatabase:everydatabase-core:1.0.1'
}
```

**Maven**

```xml
<repositories>
  <repository>
    <id>petrus-public</id>
    <url>https://maven.petrus.dev/public</url>
  </repository>
</repositories>

<dependency>
  <groupId>br.com.finalcraft.everydatabase</groupId>
  <artifactId>everydatabase-core</artifactId>
  <version>1.0.1</version>
</dependency>
```

Now jump to [[Quick Start]] for an end-to-end save/find, or [[Defining Entities]] to learn the
descriptor.

---

## The three flavors at a glance

Same group (`br.com.finalcraft.everydatabase`), same version (`1.0.1`), same public API. Same default
dependency set too — HikariCP, Jackson (`databind` + `yaml`), the MongoDB driver, H2, and the
MySQL + PostgreSQL JDBC drivers. They only differ in **packaging**.

| Flavor | Artifact | How deps reach you | Pick it when… |
|---|---|---|---|
| **Core** *(recommended)* | `everydatabase-core` | normal POM dependencies | you control your build and want to override/exclude versions the normal way |
| **Standalone** | `everydatabase-standalone` | shaded + relocated into one fat jar, zero transitive deps | you ship a plugin/app onto a classpath you don't control and want zero clashes |
| **Libby** | `everydatabase-libby` | downloaded at runtime via [Libby](https://github.com/AlessioDP/libby) | you want a tiny jar and are fine fetching the set at first launch |

> 🧭 **Decision** — start with **core** unless you have a concrete packaging reason not to. Reach for
> **standalone** when you're dropping into a host classpath you don't own (e.g. a Bukkit/Paper plugin
> sharing a JVM with others) and want bundled, relocated deps that can't collide. Reach for **libby**
> when jar size matters more than first-launch network access. The full comparison — relocation map,
> the GPL/MySQL exclusion, libby bundles — is on [[Distribution Flavors]].

---

## Flavor details (one paragraph each)

### `everydatabase-core` — recommended

The library with every backend dependency declared as a **normal POM dependency**. It works
unmodified, and you keep full control through standard dependency management: upgrade, downgrade, or
exclude any library by declaring your own. This is the only flavor where version overrides are
possible — see the recipes on [[Dependency Versions & Overrides|Dependency-Versions-and-Overrides]].

```groovy
implementation 'br.com.finalcraft.everydatabase:everydatabase-core:1.0.1'
```

### `everydatabase-standalone` — fat jar

One self-contained jar: the library plus the whole default set, **shaded and relocated** under
`br.com.finalcraft.everydatabase.libs.*` so it can never clash with another version on your
classpath. Its POM declares **zero** dependencies.

```groovy
implementation 'br.com.finalcraft.everydatabase:everydatabase-standalone:1.0.1'
```

> ⚠️ **Gotcha** — the **MySQL driver is *not* bundled** in the fat jar. `mysql-connector-j` is
> GPLv2 (with the Universal FOSS Exception); redistributing it inside the jar would impose GPL terms
> on the artifact, so it is left out. Everything actually bundled is Apache-2.0 / BSD / MIT / MPL+EPL.
> Targeting MySQL/MariaDB with this flavor? Add the driver yourself — see
> [[Dependency Versions & Overrides|Dependency-Versions-and-Overrides]] for the exact coordinate.

### `everydatabase-libby` — runtime download

A thin coordinator (package `br.com.finalcraft.everydatabase.libby`) that downloads the canonical,
non-relocated libraries at runtime. Bootstrap it **before touching any storage class** (e.g. in a
plugin's `onLoad`):

```java
import br.com.finalcraft.everydatabase.libby.DependencyManager;
import br.com.finalcraft.everydatabase.libby.EveryDatabaseDependencies;

DependencyManager manager = new DependencyManager("MyPlugin", getDataFolder(), "libs");
EveryDatabaseDependencies.loadAll(manager);   // then use Storages normally
```

> 📌 **Note** — `everydatabase-libby` itself depends on `net.byteflux:libby-core`, resolved from
> `https://repo.alessiodp.com/releases/`. Add that repository to your build alongside the one above.

---

## Adding the manager add-on (optional)

Typed references between entities and per-type caching live in a separate, optional artifact. It
pulls `everydatabase-core` transitively, so add it *instead of* core (not alongside):

```groovy
implementation 'br.com.finalcraft.everydatabase:everydatabase-manager:1.0.1'
```

It's a feature layer, not a fourth flavor — see [[Caching & References|Caching-and-References]].

---

## Java requirements

Everything runs on **Java 8+**. The published artifacts are Java 8 bytecode, and the default
dependency versions are deliberately pinned to the last Java-8-compatible lines. If you run on Java
11+ and want newer majors (HikariCP 5.x, H2 2.x), override them with the **core** flavor — the
specific version numbers and the override recipes live on [[Dependency Versions & Overrides|Dependency-Versions-and-Overrides]].

---

## See also

- [[Quick Start]] — the minimal end-to-end example.
- [[Defining Entities]] — describe an entity with `EntityDescriptor`.
- [[Distribution Flavors]] — the deep comparison: relocation map, the GPL exclusion, libby bundles.
- [[Dependency Versions & Overrides|Dependency-Versions-and-Overrides]] — every version number, Java floors, and override recipes.
- [[Choosing a Backend]] — which engine to point your storage at.
