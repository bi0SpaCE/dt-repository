# Digital Twin Repository

Digital Twin (DT) Repository - a component of the [bi0SpaCE](https://bi0space.com) system.

Additionally to being a digital twin (DT) repository, this component also allows to instantiate batch DTs when a process DT is hosted and the CreateBatchDT operation is invoked, with the same functionality also for batch and product DPPs, if the instantiated batch DT contains the operations CreateBatchDPP and CreateProductDPP.

Templates for process and batch DTs are available in `docs/templates`.

## Usage

Requirements: `docker`.

> [!NOTE]
> Pulling docker images from the GitHub container registry (`ghcr.io`) requires a GitHub token with the `read:packages` attribute: [create one](https://github.com/settings/tokens)

### Pre-built (recommended):

Instead of building it yourself, the docker image can simply be downloaded:

```sh
docker pull ghcr.io/bi0space/dt-repository:latest
docker run -p 443:443 ghcr.io/bi0space/dt-repository:latest
```

To configure the repository, pass environment variables as seen in `.env.example`.

### DIY:

Requirements:
- JDK 21 (tested with JDK 21.0.12)
- Maven >= 3.9.9 (tested with maven 3.9.9)
- A GitHub personal access token (PAT, explained below)


> [!NOTE]  The `eu.bi0space` dependencies are downloaded from GitHub Packages, which does not allow anonymous access. You therefore need a personal access token with the `read:packages` scope ([creating a personal access token](https://docs.github.com/en/packages/working-with-a-maven-repository-in-github-packages#authenticating-to-github-packages)) and the following server entry in your `~/.m2/settings.xml`, where the `id` must match the repository id `github` in the `pom.xml`:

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

Build and run the docker image:

> [!NOTE]  
> Here, you can configure the repository with the config.json file. See [the official docs](https://faaast-service.readthedocs.io/en/latest/basics/configuration.html).


```sh
# Build jar file
mvn package

# Replace ARTIFACT_FILE arg with the actual file name inside the target directory (not the one starting with "original-"):
docker build -t dt-repository:latest . --build-arg ARTIFACT_FILE=dt-repository-0.5.0-SNAPSHOT.jar
docker run -p 443:443 dt-repository:latest
```
