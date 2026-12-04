# dt-repository

Digital Twin Repository - component of bi0SpaCE

Additionally to the digital twin (DT) repository feature, this component also allows to instantiate batch DTs when a process DT is hosted and the CreateBatchDT operation is invoked, with the same functionality also for batch and product DPPs, if the instantiated batch DT contains the operations CreateBatchDPP and CreateProductDPP.

Templates for process and batch DTs are available in `docs/templates`.

## Usage

Instead of building it yourself, the docker image can simply be downloaded:

```sh
docker pull ghcr.io/bi0space/dt-repository:latest
docker run -p 443:443 -v ./config.json:/app/config.json ghcr.io/bi0space/dt-repository:latest
```

Requirements: `mvn, docker`.

> **Note:** The `eu.bi0space` dependencies are downloaded from GitHub Packages, which does not allow anonymous access. You therefore need a personal access token with the `read:packages` scope ([creating a personal access token](https://docs.github.com/en/packages/working-with-a-maven-repository-in-github-packages#authenticating-to-github-packages)) and the following server entry in your `~/.m2/settings.xml`, where the `id` must match the repository id `github` in the `pom.xml`:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0">
    <servers>
        <server>
            <id>github</id>
            <username>YOUR_GITHUB_USERNAME</username>
            <password>YOUR_GITHUB_PERSONAL_ACCESS_TOKEN</password>
        </server>
    </servers>
</settings>
```

Build the docker image:

```sh
mvn package

# Replace the ARTIFACT_FILE name with the actual file name inside the target directory:
docker build -t dt-repository:latest . --build-arg ARTIFACT_FILE=dt-repository-0.5.0-SNAPSHOT.jar
```

Run the image:

```sh
docker run -p 443:443 -v ./config.json:/app/config.json dt-repository:latest
```