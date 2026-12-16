# Netflix Project: Jenkins CI/CD Pipeline

A practice project for learning CI/CD with Jenkins. Maven packages a Netflix-style sign-in page as a Java web app (WAR), and a Jenkins pipeline builds it and deploys it to Apache Tomcat.

The page is a visual demo only. There are no accounts, database, or movies, and the form doesn't send or save anything.

> **Educational use only.** This project is not affiliated with Netflix. The page design is based on a free template by CodingNepal. Keep your copy on your own computer or a restricted test server, because a public copy could be mistaken for the real sign-in page. Never enter a real password.

![Animated architecture diagram: Netflix Project: Jenkins to Tomcat](docs/images/architecture.svg)

## Quick start

With JDK 17 or newer, Maven, and Tomcat 9 installed:

```bash
git clone https://github.com/the-jodingo/Netflix-Project.git
cd Netflix-Project
mvn clean package -DskipTests
cp target/NETFLIX-1.2.4.war <TOMCAT_HOME>/webapps/
<TOMCAT_HOME>/bin/startup.sh
```

Replace `<TOMCAT_HOME>` with your Tomcat folder, then open <http://localhost:8080/NETFLIX-1.2.4/>. For more detail, see [Run it locally](#run-it-locally).

## Contents

- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Requirements](#requirements)
- [Run it locally](#run-it-locally)
- [Run it with Jenkins](#run-it-with-jenkins)
- [Optional: publish to Nexus](#optional-publish-to-nexus)
- [Troubleshooting](#troubleshooting)

## How it works

```mermaid
flowchart LR
    A["Developer pushes code"] --> B["GitHub repository"]
    B --> C["Jenkins<br/>Stage 1: Clone"]
    C --> D["Stage 2: Maven build<br/>target/NETFLIX-1.2.4.war"]
    D --> S["Stage 3: SonarQube scan<br/>(planned)"]
    S --> E["Stage 4: Copy WAR to<br/>Tomcat webapps/"]
    E --> F["Tomcat serves<br/>http://server:8080/NETFLIX-1.2.4/"]
```

The pipeline has three working stages (see the `Script` file), with a SonarQube scan planned before deployment:

| Stage | What it does |
|---|---|
| 1. Clone the Code | Pulls the source from GitHub |
| 2. Maven Build | Runs `mvn clean package -DskipTests` to produce the WAR |
| 3. SonarQube Scan (planned) | Checks the code for bugs, security issues, and quality problems before deployment |
| 4. Deployment Stage | Copies the WAR into Tomcat's `webapps/` folder; Tomcat deploys it automatically |

## Project structure

```text
Netflix-Project/
├── pom.xml                  # Maven build (WAR packaging, Java 17)
├── Script                   # Jenkins pipeline scripts, stage by stage
├── README.md
├── .gitignore
└── src/
    ├── main/
    │   ├── java/in/javahome/myweb/controller/
    │   │   └── Calculator.java      # Sample class (not used by the page)
    │   └── webapp/
    │       ├── index.jsp            # The sign-in page
    │       ├── style.css            # Page styling
    │       └── WEB-INF/web.xml      # Web application descriptor
    └── test/java/in/javahome/myweb/controller/
        └── CalculatorTest.java      # JUnit tests
```

## Requirements

| Tool | Version | Needed for |
|---|---|---|
| Git | any recent | Cloning the code |
| JDK | 17 or newer | Compiling (the project targets Java 17) |
| Apache Maven | 3.x | Building the WAR |
| Apache Tomcat | 9.0.x | Running the app |
| Jenkins | any recent LTS | Running the pipeline |
| Linux server | for example Ubuntu on AWS EC2 | Hosting Jenkins and Tomcat |

The server needs inbound access on port `8080` (Jenkins) and the Tomcat port. Limit both to your own IP address, for example with an AWS security group. Jenkins and Tomcat both default to `8080`, so if they run on the same machine, move Tomcat to another port such as `8081` (see [Troubleshooting](#troubleshooting)).

Internet access is needed on the first build, when Maven downloads dependencies.

## Run it locally

### 1. Clone

```bash
git clone https://github.com/the-jodingo/Netflix-Project.git
cd Netflix-Project
```

### 2. Build

```bash
mvn clean package -DskipTests
```

This creates `target/NETFLIX-1.2.4.war`. The file name comes from `artifactId` and `version` in `pom.xml`.

`-DskipTests` is required with current Maven, because the project uses JUnit 3.8.1, which newer Maven test runners no longer support. See [Troubleshooting](#troubleshooting) to fix this.

### 3. Deploy to Tomcat

```bash
cp target/NETFLIX-1.2.4.war <TOMCAT_HOME>/webapps/
<TOMCAT_HOME>/bin/startup.sh
```

On macOS with Homebrew (`brew install tomcat@9`), `<TOMCAT_HOME>` is `$(brew --prefix tomcat@9)/libexec`.

### 4. Open the app

<http://localhost:8080/NETFLIX-1.2.4/>

Stop Tomcat with `<TOMCAT_HOME>/bin/shutdown.sh`.

## Run it with Jenkins

These steps assume Jenkins and Tomcat on one Ubuntu server.

### 1. Install Java, Jenkins and Tomcat

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk git
```

- **Jenkins:** follow the official guide at <https://www.jenkins.io/doc/book/installing/linux/>, then open `http://<server-ip>:8080` and finish the setup wizard with the suggested plugins.
- **Tomcat 9:** download it from <https://tomcat.apache.org/download-90.cgi> and extract it, for example to `/opt/tomcat`. Change its port to `8081` in `conf/server.xml` so it does not clash with Jenkins, then start it with `/opt/tomcat/bin/startup.sh`.

### 2. Configure Jenkins

1. **Maven tool:** go to *Manage Jenkins > Tools > Maven installations*, click *Add Maven*, name it exactly `maven s/w` and tick *Install automatically*. The pipeline refers to this name.
2. **Plugins:** make sure *Pipeline*, *Git* and *Workspace Cleanup* are installed (*Manage Jenkins > Plugins*). `cleanWs()` needs Workspace Cleanup.

### 3. Allow Jenkins to copy the WAR

The deploy stage uses `sudo cp`. On the server run:

```bash
sudo visudo
```

and add this line at the end:

```text
jenkins ALL=(ALL) NOPASSWD: /bin/cp
```

**Security note:** this rule lets Jenkins overwrite any file on the server, so use it only on a throwaway practice server. A safer alternative is to give the `jenkins` user write access to Tomcat's `webapps/` folder and drop `sudo` from the pipeline.

### 4. Create the pipeline job

1. On the Jenkins dashboard click *New Item*, enter a name, choose *Pipeline* and click *OK*.
2. Under *Pipeline > Definition* choose *Pipeline script* and paste the script below.
3. Click *Save*, then *Build Now*.

Before pasting, change two values to match your setup:

- the repository URL (the `Script` file still points to the original course repository)
- the Tomcat path in the deploy stage

```groovy
pipeline {
    agent any

    tools {
        maven 'maven s/w'
    }

    stages {
        stage('Clone the Code') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/the-jodingo/Netflix-Project.git'
            }
        }
        stage('Maven Build') {
            steps {
                sh 'mvn clean package -T 1C -DskipTests'
            }
        }
        stage('Deployment Stage') {
            steps {
                sh 'ls -l target'
                sh 'sudo cp target/NETFLIX-*.war /opt/tomcat/webapps/'
            }
        }
    }

    post {
        always {
            echo 'Cleaning up after build...'
            cleanWs()
        }
    }
}
```

The `Script` file contains the same pipeline built up one stage at a time, which is useful for learning. Note that its deploy stage copies `NETFLIX-1.2.2.war` from an old version; the wildcard `NETFLIX-*.war` above works for any version.

This repository is public, so Jenkins needs no GitHub credentials. For a private copy, add a `credentialsId` to the `git` step.

### 5. Check the result

- Click the build number, then *Console Output*. A successful run ends with `Finished: SUCCESS`.
- Open `http://<server-ip>:8081/NETFLIX-1.2.4/` (or whichever port Tomcat uses).

To release a new version, change the page, bump `<version>` in `pom.xml`, push, and run the job again.

## Optional: publish to Nexus

`pom.xml` has a `distributionManagement` section for publishing the WAR to a Nexus repository with `mvn deploy`. It points to the course instructor's server (`13.233.230.166`), which you do not control. To use it:

1. Replace both URLs with your own Nexus server's `maven-releases` and `maven-snapshots` repositories.
2. Add the Nexus username and password to `~/.m2/settings.xml` under a `<server>` with `<id>nexusRepo</id>`. Never put them in `pom.xml` or commit them.
3. Run `mvn clean deploy -DskipTests`.

If you do not use Nexus, ignore this section; it does not affect `mvn package`.

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `The used JUnit Version 3.8.1 is not supported anymore` | Build with `-DskipTests`, or change the `junit` version in `pom.xml` to `4.13.2`. |
| `invalid target release: 17` | The JDK is older than 17. Install JDK 17 and point `JAVA_HOME` at it (in Jenkins, under *Manage Jenkins > Tools > JDK*). |
| `Tool type "maven" does not have an install of "maven s/w"` | The Maven tool in Jenkins is missing or named differently. See [Configure Jenkins](#2-configure-jenkins). |
| `sudo: a terminal is required` in the deploy stage | The `visudo` rule is missing or the path is not `/bin/cp`. Check with `which cp`. |
| `No such DSL method 'cleanWs'` | Install the Workspace Cleanup plugin. |
| Jenkins and Tomcat both on `8080` | Change Tomcat's `<Connector port="8080"` in `conf/server.xml` to `8081` and restart Tomcat. |
| `404` at the Tomcat root | The app is served under `/NETFLIX-1.2.4/`, named after the WAR file. |
| Logo missing | The logo loads from an external GitHub URL, so the browser needs internet access. |
