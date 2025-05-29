# How to install INSIDER
## Table of Contents

-   [Installation](#installation)
    -   [Prerequisites](#prerequisites)
    -   [Installation Steps](#installation-steps)

## Installation

### Prerequisites

The following software must be installed on your system:

-   Docker (https://docs.docker.com/get-docker/)
-   Git and Github CLI

The rest of the dependencies will be installed automatically when running the `docker-compose.yml` file.

### Installation Steps

1. **Clone this repository**:

    ```bash
    git clone https://github.com/AleandroPresta/eccd-init.git
    ```
2. **Add the OpenAI API key**:

    Inside the `INSIDER/ecc-workflow-api-server/Dockerfile.dev` file substitute this
    ```bash
    ENV GPT_KEY <OpenAI_API_KEY>
    ```
    with your own OPENAI API key
3. **Build the Docker images**:

    Navigate to the cloned repository directory and run the following command to build the Docker images:

    ```bash
    docker compose build --progress=plain
    ```

    **NOTE**: the `--progress=plain` flag is used to show the build progress in plain text format, which can be helpful for debugging purposes.

4. **Start the Docker containers**:
   After the build is complete, you can start the Docker containers by running:

    ```bash
    docker compose up
    ```

    This will start the ECCD application and its dependencies.

    **NOTE**: the `-d` or `--detach` flag is not advised because all the logs will be sent to the background and you won't be able to see them.

5. **Access the INSIDER application**:
   Open your web browser and navigate to `http://localhost:3000`. This will take you to the INSIDER application interface.
