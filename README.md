# Task Management Application — End-to-End Java CI/CD with GitHub Actions, SonarQube, Nexus & Tomcat

---

## CI/CD Pipeline Architecture

```mermaid
flowchart LR
    Dev["Developer (git push)"] --> GH["GitHub Repository (main)"]
    GH --> CI["CI Workflow\n(.github/workflows/ci.yml)"]
    CI -->|1. Build & JUnit Tests| MVN["Maven (clean verify)"]
    CI -->|2. Code Scan & Quality Gate| SQ["SonarQube\n(Port 9000)"]
    CI -->|3. Publish Versioned WAR| NX["Sonatype Nexus 3\n(Port 8082)"]
    CI -->|On CI Success| CD["CD Workflow\n(.github/workflows/cd.yml)"]
    CD -->|4. Download WAR| NX
    CD -->|5. Deploy via Manager API| TC["Apache Tomcat 11\n(Port 8080)"]
    CD -->|6. Verify /task-manager/health| TC
```

## Repository Structure

```text
.
├── .github/workflows/
│   ├── ci.yml                  # Build, JUnit tests, SonarQube scan & Quality Gate, Nexus upload
│   └── cd.yml                  # Download WAR from Nexus, deploy to Tomcat, verify /health
├── docs/images/                # Setup and verification screenshots
├── src/
│   ├── main/java/
│   │   ├── com/example/web/HealthServlet.java
│   │   └── com/taskmanager/
│   │       ├── Main.java
│   │       ├── model/Task.java
│   │       ├── service/TaskService.java
│   │       └── web/{HelloServlet.java,TaskWebServer.java}
│   └── main/webapp/            # index.html, index.jsp
│   └── test/java/              # TaskServiceTest.java (JUnit 5)
├── .gitignore
├── pom.xml
└── README.md
```

---

## Step 1: Run the Java Application Locally

### Prerequisites
- **Java JDK 17+** (`java -version`)
- **Apache Maven 3.8+** (`mvn -v`)

### Run Unit Tests
```bash
mvn test
```

### Option A: Run via Built-in Web Server (or CLI)
```bash
mvn clean compile
java -cp target/classes com.taskmanager.Main
```
- Open **`http://localhost:8081`** in your browser.
- To run in terminal menu mode instead:
  ```bash
  java -cp target/classes com.taskmanager.Main --cli
  ```

### Option B: Package as a WAR File
```bash
mvn clean package
```
This produces `target/task-manager.war`.

---

## Step 2: AWS EC2 Infrastructure & Security Group Setup

1. **Launch an Ubuntu EC2 Instance** (`t3.large` — 2 vCPU, 8 GB RAM, 30 GiB storage recommended to run SonarQube, Nexus, and Tomcat together).
2. **Configure Security Group Inbound Rules** (use `0.0.0.0/0` so GitHub Actions runners can reach the services):

   | Protocol / Type | Port | Source | Service |
   | :--- | :--- | :--- | :--- |
   | SSH | `22` | Your IP | EC2 Terminal Access |
   | Custom TCP | `8080` | `0.0.0.0/0` | Apache Tomcat 11 |
   | Custom TCP | `8082` | `0.0.0.0/0` | Sonatype Nexus 3 |
   | Custom TCP | `9000` | `0.0.0.0/0` | SonarQube |

3. **SSH into the EC2 instance** and install Docker + configure kernel/swap memory:
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y docker.io

   # Add 4GB swap for stability
   sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile
   sudo mkswap /swapfile && sudo swapon /swapfile
   echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

   # Required by SonarQube's Elasticsearch
   sudo sysctl -w vm.max_map_count=262144
   sudo sysctl -w fs.file-max=65536
   echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
   echo "fs.file-max=65536" | sudo tee -a /etc/sysctl.conf
   ```

---

## Step 3: Start SonarQube, Nexus, and Tomcat in Docker

### 3.1 Start SonarQube (`sonarqube:community`)
> **Important:** Use `sonarqube:community` (active release) rather than older 9.x LTS tags so the latest `sonar-maven-plugin` does not reject the server as end-of-life.

```bash
sudo docker run -d \
  --name sonarqube \
  --restart unless-stopped \
  -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  -v sonarqube_logs:/opt/sonarqube/logs \
  sonarqube:community
```

Verify SonarQube is up (`HTTP/1.1 200`):
```bash
docker ps
curl -i http://localhost:9000/api/system/status
```

![SonarQube Container Running and Status 200](docs/images/01-sonarqube-docker-setup.jpg)

### 3.2 Start Sonatype Nexus 3
```bash
sudo docker run -d \
  --name devops-nexus \
  --restart unless-stopped \
  -p 8082:8081 \
  -v nexus_data:/nexus-data \
  sonatype/nexus3:latest
```

Retrieve the initial Nexus admin password:
```bash
docker exec -it devops-nexus cat /nexus-data/admin.password
```

### 3.3 Start Apache Tomcat 11 (`tomcat:11-jdk21-temurin`)
```bash
sudo docker run -d \
  --name tomcat-app \
  --restart unless-stopped \
  -p 8080:8080 \
  tomcat:11-jdk21-temurin
```

Verify all three containers (`tomcat-app`, `devops-nexus`, and `sonarqube`) are running:
```bash
docker ps -a
```

![All Containers Running on EC2](docs/images/02-docker-containers-running.jpg)

---

## Step 4: Configure the Tools

### 4.1 Configure SonarQube (`http://<EC2_IP>:9000`)
1. Log in with default credentials `admin` / `admin` and change the password.
2. Create a manual project with key **`task-manager`** and display name **`Task Management Application`**.
3. Go to **My Account &rarr; Security &rarr; Generate Token** (User Token) and copy the token for GitHub Secrets (`SONAR_TOKEN`).

*(Note: If you run an older SonarQube v9.9.8 container, you will see an active-version warning banner and newer Maven scanners will fail unless upgraded to `sonarqube:community`:)*

![SonarQube v9.9.8 EOL Warning](docs/images/03-sonarqube-v9-eol-warning.jpg)

With `sonarqube:community` (v26.x), the Quality Gate passes cleanly without EOL warnings:

![SonarQube Community Build Quality Gate Passed](docs/images/04-sonarqube-community-passed.jpg)

---

### 4.2 Configure Sonatype Nexus (`http://<EC2_IP>:8082`)
1. Sign in as `admin` using the password from `/nexus-data/admin.password` and complete the setup wizard.
2. Open **Settings (Gear icon) &rarr; Repository &rarr; Repositories &rarr; `maven-releases`**.
3. Under **Deployment policy**, select **Allow redeploy** (or bump `<version>` in `pom.xml` on each release) and click **Save**.
4. Ensure `<distributionManagement>` in `pom.xml` points to your Nexus `maven-releases` URL:
   ```xml
   <distributionManagement>
       <repository>
           <id>nexus-releases</id>
           <url>http://<EC2_IP>:8082/repository/maven-releases/</url>
       </repository>
   </distributionManagement>
   ```

Once CI runs `mvn -B deploy -DskipTests`, your WAR artifact appears in `maven-releases`:

![Nexus Repository maven-releases Artifact](docs/images/05-nexus-maven-releases.jpg)

---

### 4.3 Configure Apache Tomcat Manager (`http://<EC2_IP>:8080`)
Enable the Tomcat Manager text API so GitHub Actions can deploy WAR files remotely:

```bash
# 1. Enable manager webapps inside the Tomcat container
docker exec -it tomcat-app cp -rn /usr/local/tomcat/webapps.dist/* /usr/local/tomcat/webapps/

# 2. Add a user with the manager-script role in conf/tomcat-users.xml
docker exec -i tomcat-app bash -c 'cat << "EOF" > /usr/local/tomcat/conf/tomcat-users.xml
<?xml version="1.0" encoding="UTF-8"?>
<tomcat-users xmlns="http://tomcat.apache.org/xml"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="http://tomcat.apache.org/xml tomcat-users.xsd"
              version="1.0">
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <user username="deployer" password="admin" roles="manager-gui,manager-script"/>
</tomcat-users>
EOF'

# 3. Remove RemoteAddrValve restriction in manager context.xml
docker exec -i tomcat-app bash -c 'cat << "EOF" > /usr/local/tomcat/webapps/manager/META-INF/context.xml
<?xml version="1.0" encoding="UTF-8"?>
<Context antiResourceLocking="false" privileged="true">
  <CookieProcessor className="org.apache.tomcat.util.http.Rfc6265CookieProcessor"
                   sameSiteCookies="strict" />
</Context>
EOF'

# 4. Restart Tomcat
docker restart tomcat-app
```

Verify Manager API access (`200 OK - Server info`):
```bash
curl -i -u "deployer:admin" "http://localhost:8080/manager/text/serverinfo"
```

---

## Step 5: Configure GitHub Repository Secrets

Go to **GitHub Repository &rarr; Settings &rarr; Secrets and variables &rarr; Actions &rarr; Repository secrets** and add:

| Secret Name | Example Value | Used In |
| :--- | :--- | :--- |
| `SONAR_HOST` | `http://<EC2_IP>:9000` | `ci.yml` |
| `SONAR_TOKEN` | `sqp_...` | `ci.yml` |
| `NEXUS_URL` | `http://<EC2_IP>:8082` *(no trailing `/`)* | `cd.yml` |
| `NEXUS_USERNAME` | `admin` | `ci.yml`, `cd.yml` |
| `NEXUS_PASSWORD` | Your Nexus password | `ci.yml`, `cd.yml` |
| `TOMCAT_HOST` | `http://<EC2_IP>` *(no `:8080`, no trailing `/`)* | `cd.yml` |
| `TOMCAT_PORT` | `8080` | `cd.yml` |
| `TOMCAT_USER` | `deployer` | `cd.yml` |
| `TOMCAT_PASSWORD` | `admin` | `cd.yml` |

> **Important:** Make sure the `HEALTH_URL` line in `.github/workflows/cd.yml` matches your `TOMCAT_HOST` format (if `TOMCAT_HOST` already starts with `http://`, use `HEALTH_URL="${TOMCAT_HOST}:${TOMCAT_PORT}/task-manager/health"` without an extra `http://`).

---

## Step 6: Trigger & Verify the CI/CD Pipeline

1. **Push to `main`** (or trigger manually from the **Actions** tab):
   ```bash
   git add .
   git commit -m "docs: add step-by-step README with deployment screenshots"
   git push origin main
   ```
2. **CI Pipeline (`Java CI - SonarQube - Nexus`)**:
   - Checks out code (`fetch-depth: 0`) and sets up Java 21 + Maven cache.
   - Runs `mvn -B clean verify`, executes SonarQube analysis, and waits for Quality Gate (`-Dsonar.qualitygate.wait=true`).
   - Publishes `task-manager-<version>.war` to Nexus `maven-releases`.
3. **CD Pipeline (`Java CD - Deploy to Tomcat`)**:
   - Automatically triggers via `workflow_run` once CI succeeds.
   - Downloads the WAR from Nexus (`<version>` matching `pom.xml`).
   - Deploys to `/task-manager` via Tomcat Manager REST API (`/manager/text/deploy?path=/task-manager&update=true`).
   - Polls `/task-manager/health` until `HealthServlet` returns `status=UP`.

![GitHub Actions CD Deployment to Tomcat](docs/images/07-github-actions-cd-deploy.jpg)
![GitHub Actions CI Deployment](docs/images/06-github-actions-ci-success.jpg)

### Live Application Endpoints
- **Task Manager Web UI:** `http://<EC2_IP>:8080/task-manager/`
- **Health Check Endpoint:** `http://<EC2_IP>:8080/task-manager/health`

![Live Task Management System on Tomcat 11](docs/images/08-live-task-manager-ui.jpg)

---


