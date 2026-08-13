# DevOpsCode

A hands-on DevOps practice project: a multi-module Java web application built with Maven, compiled and packaged by a Jenkins pipeline, and deployed as a WAR into a Tomcat container.

The repository exists to exercise a complete build-and-deploy toolchain end to end — source control, CI, static analysis, packaging, and containerization — rather than to ship a production application.

![Java](https://img.shields.io/badge/Java-1.8-007396?logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-multi--module-C71A36?logo=apachemaven&logoColor=white)
![Jenkins](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Tomcat-2496ED?logo=docker&logoColor=white)

---

## Contents

- [What this project demonstrates](#what-this-project-demonstrates)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Building locally](#building-locally)
- [Running the webapp locally](#running-the-webapp-locally)
- [The Jenkins pipeline](#the-jenkins-pipeline)
- [Setting up Jenkins](#setting-up-jenkins)
- [Container images](#container-images)
- [Known issues](#known-issues)

---

## What this project demonstrates

| Stage | Tool | Where it lives |
| --- | --- | --- |
| Build & dependency management | Maven | `pom.xml`, `server/pom.xml`, `webapp/pom.xml` |
| Unit testing | JUnit, Hamcrest, Mockito | `server/src/test/` |
| Static analysis | Maven PMD plugin | `Jenkinsfile` (`CodeReview` stage) |
| Continuous integration | Jenkins declarative pipeline | `Jenkinsfile` |
| CI provisioning | Shell | `jenkins-scripts.sh` |
| Packaging & deployment | Docker + Tomcat | `Dockerfile`, `AzureDockerfile` |

---

## Repository structure

```text
DevOpsCode/
├── pom.xml                 # Parent POM — aggregates the two modules
│
├── server/                 # Module 1: packaged as a JAR (business logic)
│   ├── pom.xml
│   └── src/
│       ├── main/java/com/example/Greeter.java
│       └── test/java/com/example/TestGreeter.java
│
├── webapp/                 # Module 2: packaged as a WAR (web layer)
│   ├── pom.xml
│   └── src/main/webapp/
│       ├── index.jsp
│       └── WEB-INF/web.xml
│
├── Jenkinsfile             # Declarative CI pipeline
├── jenkins-scripts.sh      # Installs Jenkins on Debian/Ubuntu
├── Dockerfile              # Tomcat image, expects ./webapp.war
└── AzureDockerfile         # Tomcat image, reads from webapp/target/
```

The parent POM (`com.example.maven-project:maven-project`) declares `server` and `webapp` as modules and centralizes plugin and dependency versions through `<pluginManagement>` and `<dependencyManagement>`.

### The two modules

**`server`** — packaged as a JAR. Contains `Greeter`, a small class with a `greet(String)` method, and its JUnit test. This is the stand-in for application logic.

**`webapp`** — packaged as a WAR. A minimal JSP front end. Servlet and JSP APIs are declared with `<scope>provided</scope>`, since Tomcat supplies them at runtime. The Jetty Maven plugin is wired in for local development.

---

## Prerequisites

- **JDK 8 or later** — the compiler plugin targets `1.8`
- **Maven 3.0.3 or later** — enforced by `<prerequisites>` in the parent POM
- **Docker** — only if you want to build the container images
- **Jenkins** — only if you want to run the pipeline

Verify your toolchain:

```bash
java -version
mvn -version
```

---

## Building locally

Clone and build both modules from the repository root:

```bash
git clone https://github.com/imostack/DevOpsCode.git
cd DevOpsCode
mvn clean package
```

This produces:

```text
server/target/server.jar
webapp/target/webapp.war
```

Other useful targets:

```bash
mvn compile      # Compile only
mvn test         # Run the JUnit tests
mvn pmd:pmd      # Static analysis report (same check the CI pipeline runs)
mvn site         # Generate the project site
```

---

## Running the webapp locally

The `webapp` module includes the Jetty Maven plugin, so you can serve the JSP without installing Tomcat:

```bash
cd webapp
mvn jetty:run
```

Then open <http://localhost:8080>.

---

## The Jenkins pipeline

`Jenkinsfile` defines a declarative pipeline with four stages:

```mermaid
flowchart LR
    A["Checkout<br/><i>git clone</i>"] --> B["Compile<br/><i>mvn compile</i>"]
    B --> C["CodeReview<br/><i>mvn pmd:pmd</i>"]
    C --> D["Package<br/><i>mvn package</i>"]
```

The pipeline declares two named tools that must exist in your Jenkins configuration:

| Tool type | Name expected by the pipeline |
| --- | --- |
| JDK | `myjava` |
| Maven | `mymaven` |

Configure these under **Manage Jenkins → Tools** before running the job, or the pipeline will fail at startup.

> **Note:** the `Checkout` stage currently clones an external repository rather than the one the job is running against. Point it at your own remote — or drop the explicit `git` step and let Jenkins use the job's configured SCM — before relying on the pipeline.

---

## Setting up Jenkins

`jenkins-scripts.sh` installs Jenkins on a Debian or Ubuntu host: it adds the Jenkins signing key and APT repository, installs `fontconfig`, OpenJDK 17, and Jenkins, then enables and starts the service.

```bash
chmod +x jenkins-scripts.sh
./jenkins-scripts.sh
```

Jenkins then listens on port `8080`. Retrieve the initial admin password with:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

> The script uses `sudo` throughout and modifies APT sources. Read it before running it, and run it on a disposable VM rather than your workstation.

---

## Container images

Two Dockerfiles build the same Tomcat-based image; they differ only in where they expect the WAR to be.

**`Dockerfile`** — expects `webapp.war` beside the Dockerfile, which suits a CI job that copies the artifact into the build context first:

```bash
cp webapp/target/webapp.war .
docker build -t devopscode:latest .
docker run -p 8080:8080 devopscode:latest
```

**`AzureDockerfile`** — reads directly from `webapp/target/`, so it can build straight from the repository root after `mvn package`:

```bash
docker build -f AzureDockerfile -t devopscode:azure .
docker run -p 8080:8080 devopscode:azure
```

Both images copy Tomcat's bundled `webapps.dist` contents into `webapps`, restoring the default Tomcat applications that the base image ships disabled.

Once running, the app is at <http://localhost:8080/webapp>.

---

## Known issues

These are tracked here so the repository's state is not mistaken for intent:

- **A full Apache Maven 3.9.9 distribution is committed** under `webapp/src/main/webapp/apache-maven-3.9.9/`, including its JARs. It is not used by the build — Maven should come from the local toolchain or the Jenkins tool configuration — and it inflates the clone considerably.
- **A file named `:`** exists at `webapp/src/main/webapp/`. It cannot be checked out on Windows, so `git clone` fails there with `invalid path`.
- **Editor and IDE metadata is tracked** — `.settings/`, `.project`, `.classpath`, and a Vim swap file (`.index.jsp.swp`). These belong in `.gitignore`.
- **`webhookfile` and `workfile`** are scratch files from webhook and Git exercises.

---

## License

No license has been specified for this repository. Without one, default copyright applies and others have no permission to reuse the code.
