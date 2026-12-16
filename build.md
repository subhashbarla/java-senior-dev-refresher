Why we have maven? what it will do?

maven pom.xml dependency and dependency management,

Will it work dependency and dependency management one is not there and other one is there?

Maven - dependencies to be fetched from Company’s internal repo and not from a public repo, how to do that? What are some tags in pom? How to
manage versions of dependency in multiple poms using a parent-pom? How to force a version on transient dependencies.


---

# BATCH 21 (part 1) — build.md: Why Maven, `dependencies` vs `dependencyManagement`, Internal Repository, Parent POM, Forcing Transitive Versions
Follow-up answers are included inside each question (section 5).

---

# Q1. Why Maven? What Does It Do? `dependencies` vs `dependencyManagement`; Does It Work if Only One Is Present?

## 1. Production Outage Scenario
**Payments platform, Friday release.** Service A (built Thursday) works; service B (same team, same library) fails in production with `NoSuchMethodError: com.fasterxml.jackson.databind.ObjectMapper.…` and Jackson deserialization errors, while both "use Jackson".

- **Metrics:** 5xx 100% on B after rollout, canary failed within 3 minutes; `mvn dependency:tree` shows A on jackson 2.15.2 and B on 2.9.10 pulled transitively by an old internal SDK.
- **Impact:** a rollback, a blocked release window and a CVE exposure on the old Jackson.

## 2. Root Cause & Broken Code
Versions are declared ad hoc in each module; "nearest wins" resolution silently picked different versions.
```xml
<!-- BROKEN: version repeated per module, a transitive dependency decides the version -->
<dependency><groupId>com.fasterxml.jackson.core</groupId><artifactId>jackson-databind</artifactId><version>2.12.0</version></dependency>
<dependency><groupId>com.acme</groupId><artifactId>legacy-sdk</artifactId><version>3.1</version></dependency>   <!-- pulls jackson 2.9.10 deeper in the tree -->
<!-- and in a child pom: the "managed" version is declared but the dependency itself is not, so nothing is added at all -->
<dependencyManagement><dependencies><dependency>...jackson-databind 2.15.2...</dependency></dependencies></dependencyManagement>
```

## 3. Staff-Level Fix
```xml
<!-- parent / BOM: ONE place that decides versions (does not add anything to the classpath) -->
<dependencyManagement>
  <dependencies>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-dependencies</artifactId><version>3.3.2</version><type>pom</type><scope>import</scope></dependency>
    <dependency><groupId>com.fasterxml.jackson.core</groupId><artifactId>jackson-databind</artifactId><version>2.17.2</version></dependency>
  </dependencies>
</dependencyManagement>

<!-- module pom: declares WHAT it needs, inherits WHICH version -->
<dependencies>
  <dependency><groupId>com.fasterxml.jackson.core</groupId><artifactId>jackson-databind</artifactId></dependency>   <!-- no <version> -->
</dependencies>
```
Guard the build so drift fails the build, not production:
```xml
<plugin><artifactId>maven-enforcer-plugin</artifactId><version>3.5.0</version>
  <executions><execution><goals><goal>enforce</goal></goals>
    <configuration><rules><dependencyConvergence/><requireJavaVersion><version>[17,)</version></requireJavaVersion><banDuplicatePomDependencyVersions/></rules></configuration>
  </execution></executions></plugin>
```
Run `mvn -q dependency:tree -Dincludes=com.fasterxml.jackson.core` and `mvn versions:display-dependency-updates`/OWASP `dependency-check` in CI.

## 4. Concepts & Internals
**Why Maven / what it does:** a build and dependency-management tool built on **convention over configuration** (`src/main/java`, `src/test/java`, `target/`). It gives: a standard **lifecycle** (`validate → compile → test → package → verify → install → deploy`, plus `clean` and `site`), **dependency resolution** (downloads jars and their transitive jars from repositories into `~/.m2`), **plugins** (compiler, surefire/failsafe, shade, jacoco, docker), **reproducible builds** and release/versioning, and multi-module builds. GAV coordinates: `groupId:artifactId:version`.
| | `<dependencies>` | `<dependencyManagement>` |
|---|---|---|
| Effect | **adds** the artifact to this project's classpath | **declares/pins versions (and scope, exclusions)** only; adds nothing |
| Inherited | yes, by children | yes, children may omit `<version>` |
| Use | what the module needs | central version policy in the parent/BOM |
**"Will it work if one is there and the other is not?"**
- Only `<dependencies>` (no management): **works**: every module states its own version (risk: version drift).
- Only `<dependencyManagement>` (no `<dependencies>`): **builds, but the dependency is not on the classpath**: the managed entry has no effect until a module lists the dependency (you get compile errors `package … does not exist`).
- A `<dependencies>` entry **without `<version>`** and **no management** anywhere: build error (`'dependencies.dependency.version' is missing`).
- Both present: the child's explicit `<version>` overrides the managed one; managed versions also apply to **transitive** dependencies of the same GA (that is how a BOM fixes transitives).
**Resolution rules:** *nearest-definition wins* (shortest path in the tree), ties → first declared; scopes: `compile` (default), `provided`, `runtime`, `test`, `import` (BOM only).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** Maven is XML-verbose and slower than incremental Gradle builds; rigid conventions; transitive resolution surprises; SNAPSHOTs make builds non-reproducible.

**Q: What does `mvn clean install` do vs `deploy`?**
`install` puts the artifact in the **local** repo (`~/.m2`) for other local builds; `deploy` uploads to the **remote** repository (Nexus/Artifactory). `clean` deletes `target/`.

**Q: How do you debug "works on my machine, fails in CI"?**
`mvn -U dependency:tree -Dverbose`, `mvn help:effective-pom`, check `settings.xml`/mirrors, `-o` (offline) vs stale `~/.m2` (corrupt `.lastUpdated`), JDK differences (enforce Java version), and use the Maven wrapper (`mvnw`) so everyone has the same Maven.

---

# Q2. Fetch Dependencies Only From the Company's Internal Repo; Important POM Tags; Parent-POM Version Management; Forcing Transitive Versions

## 1. Production Outage Scenario
**Supply-chain incident, Tuesday.** A build pulls a **typosquatted / dependency-confused** artifact from public Maven Central that shares a name with an internal library (`com.acme:billing-core` at a higher version), and a compromised build agent exfiltrates environment variables. Separately, `mvn` builds fail when Central is slow because the project mixes repos.

- **Metrics:** unknown artifact in the SBOM; checksum/GPG mismatch, build agent outbound traffic to an unknown host; `~/.m2` has `billing-core-99.0.0` that was never published internally.
- **Impact:** a security incident (secrets rotated), halted pipelines.

## 2. Root Cause & Broken Code
Builds resolved from multiple repositories (Central plus internal) in an order that allowed external artifacts to satisfy internal coordinates, and credentials sat in the POM.
```xml
<!-- BROKEN: public + internal repos mixed, credentials in the pom, SNAPSHOT/range versions -->
<repositories>
  <repository><id>central</id><url>https://repo.maven.apache.org/maven2</url></repository>
  <repository><id>internal</id><url>https://nexus.acme.com/repo</url></repository>
</repositories>
<properties><nexus.password>S3cret!</nexus.password></properties>
<dependency><groupId>com.acme</groupId><artifactId>billing-core</artifactId><version>[1.0,)</version></dependency>   <!-- open range: picks 99.0.0 -->
```

## 3. Staff-Level Fix
Route **everything** through the company repository manager (Nexus/Artifactory) using a **mirror** in `~/.m2/settings.xml` (or a CI-managed settings file), and keep secrets out of the POM.
```xml
<!-- settings.xml -->
<settings>
  <mirrors>
    <mirror><id>acme-nexus</id><mirrorOf>*</mirrorOf><url>https://nexus.acme.com/repository/maven-public/</url></mirror>   <!-- * = intercept ALL repos incl. central -->
  </mirrors>
  <servers>
    <server><id>acme-nexus</id><username>${env.NEXUS_USER}</username><password>${env.NEXUS_TOKEN}</password></server>      <!-- or Maven-encrypted passwords -->
  </servers>
</settings>
```
The "maven-public" group in Nexus proxies Central **after** the internal hosted repo, with **routing rules / "block external for internal groupIds"** so `com.acme.*` can only come from the hosted repo (defeats dependency confusion). Publish with:
```xml
<distributionManagement>
  <repository><id>acme-nexus</id><url>https://nexus.acme.com/repository/maven-releases/</url></repository>
  <snapshotRepository><id>acme-nexus</id><url>https://nexus.acme.com/repository/maven-snapshots/</url></snapshotRepository>
</distributionManagement>
```
Pin versions (no ranges/`LATEST`), verify checksums (`-C` strict checksums), run `dependency-check`/Dependabot, and generate an SBOM (CycloneDX plugin).

**Parent POM for many modules/services:**
```xml
<!-- acme-parent/pom.xml -->
<project>
  <groupId>com.acme</groupId><artifactId>acme-parent</artifactId><version>5.2.0</version><packaging>pom</packaging>
  <properties><java.version>17</java.version><jackson.version>2.17.2</jackson.version></properties>
  <dependencyManagement><dependencies>
    <dependency><groupId>com.fasterxml.jackson</groupId><artifactId>jackson-bom</artifactId><version>${jackson.version}</version><type>pom</type><scope>import</scope></dependency>
  </dependencies></dependencyManagement>
  <build><pluginManagement><plugins><!-- plugin versions + config in one place --></plugins></pluginManagement></build>
</project>

<!-- a service pom -->
<parent><groupId>com.acme</groupId><artifactId>acme-parent</artifactId><version>5.2.0</version><relativePath/></parent>
<artifactId>order-service</artifactId>
<dependencies><dependency><groupId>com.fasterxml.jackson.core</groupId><artifactId>jackson-databind</artifactId></dependency></dependencies>
```
**Forcing a version on a transitive dependency** (three ways):
```xml
<!-- 1) Manage it: dependencyManagement overrides the version of any transitive artifact with the same GA (preferred) -->
<dependencyManagement><dependencies><dependency><groupId>org.apache.logging.log4j</groupId><artifactId>log4j-core</artifactId><version>2.23.1</version></dependency></dependencies></dependencyManagement>
<!-- 2) Declare it directly (nearest wins) -->
<dependency><groupId>org.apache.logging.log4j</groupId><artifactId>log4j-core</artifactId><version>2.23.1</version></dependency>
<!-- 3) Exclude the bad transitive and supply your own -->
<dependency><groupId>com.acme</groupId><artifactId>legacy-sdk</artifactId><version>3.1</version>
  <exclusions><exclusion><groupId>org.apache.logging.log4j</groupId><artifactId>log4j-core</artifactId></exclusion></exclusions></dependency>
```
In Spring Boot you can override a managed version with a property: `<jackson-bom.version>2.17.2</jackson-bom.version>`. Verify with `mvn dependency:tree -Dincludes=…`.

## 4. Concepts & Internals
**Important POM tags:** `<modelVersion>`, GAV (`groupId, artifactId, version`), `<packaging>` (jar, war, pom), `<parent>`, `<modules>` (multi-module aggregation), `<properties>`, `<dependencies>`, `<dependencyManagement>`, `<build>` (`<plugins>`, `<pluginManagement>`, `<resources>`), `<profiles>` (environment-specific config), `<repositories>`/`<pluginRepositories>`, `<distributionManagement>`, `<scm>`, `<licenses>`, `<exclusions>`, `<scope>`, `<optional>`, `<classifier>`, `<type>`.
**Inheritance vs aggregation:** `<parent>` = inherit config; `<modules>` = build several projects together; they are independent (a parent need not list modules). **BOM:** a POM with only `dependencyManagement`, imported with `<scope>import</scope><type>pom</type>`: it provides version alignment without forcing single inheritance (a project can have only one parent but import many BOMs). **Mirror vs repository:** `<mirrorOf>*</mirrorOf>` redirects every repo request (including those declared in POMs) to your manager; the manager caches and controls what comes in.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** a central proxy is a single point of failure (run it HA), forced versions can break binary compatibility of the library that needed the older one (test!), and a big parent POM couples all services' release cadence (version the parent and upgrade deliberately).

**Q: How do you prevent dependency confusion specifically?**
Mirror `*`, reserve your `groupId` namespace in the repo manager (route rules), use unique/owned groupIds, pin versions (no ranges), enable checksum verification and signed artifacts, and fail on unexpected sources with the enforcer plugin.
```xml
<rules><bannedRepositories><bannedRepositories><bannedRepository>*://repo.maven.apache.org/**</bannedRepository></bannedRepositories></bannedRepositories></rules>
```

**Q: SNAPSHOT vs release, and how do you release?**
SNAPSHOT = mutable development version re-fetched on update; release = immutable. Use the release plugin or CI (`mvn versions:set -DnewVersion=1.4.0`, `mvn deploy`, tag), never depend on SNAPSHOTs in release builds (enforcer `requireReleaseDeps`).

---

**Batch 21 (build.md) done.**
