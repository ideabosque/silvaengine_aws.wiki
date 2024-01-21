# SilvaEngine Setup Guide

To set up SilvaEngine, follow these step-by-step instructions:

## 1. Clone the Repository

Start by cloning the repository to your local machine. This provides access to all the necessary files and resources.

Repository Link: [SilvaEngine Repository](https://github.com/ideabosque/silvaengine_docker)

## 2. Set up and Configure Docker

SilvaEngine relies on Docker for seamless operation. Ensure Docker is installed and configured correctly on your system. Refer to the [SilvaEngine Docker Setup](https://github.com/ideabosque/silvaengine_docker) for comprehensive instructions.

## 3. Prepare the SilvaEngine Environment

Ensure the environment is correctly set up by configuring necessary variables, dependencies, or specific settings tailored to your setup.

### a. Download SilvaEngine AWS

Download `silvaengine_aws` and related projects under the projects folder (`PROJECTS_FOLDER`).

Repository Link: [SilvaEngine AWS](https://github.com/ideabosque/silvaengine_aws)

### b. Launch the Container

Execute the provided commands to initiate the container and establish the symbolic link for the Python virtual environment:

```bash
## Get into the container.
docker exec -it container-aws-suits-310 /bin/bash

## Inside the container.
[root@0ed1d4728e0f projects]# cd silvaengine_aws/deployment/
[root@0ed1d4728e0f projects]# ln -s /var/python3.10/silvaengine/env/ env

```

## 4. Deploy into AWS

After completing the preceding steps, you're ready to deploy SilvaEngine into AWS.

### a. Configure .env

Use the following bash commands to configure `.env`:

```bash
#### Setting for the stack deployment
root_path=../
site_packages=env/lib/python3.10/site-packages

#### local dev
# ... (other configurations)

```

### b. Deploy the SilvaEngine Framework Foundation

Utilize the following commands within the Python virtual environment to deploy the foundational framework of SilvaEngine:

```bash
## Get into the container.
docker exec -it container-aws-suits-310 /bin/bash

## Inside the container.
[root@0ed1d4728e0f projects]# cd silvaengine_aws/deployment/
[root@0ed1d4728e0f projects]# source env/bin/activate
[root@0ed1d4728e0f projects]# python cloudformation_stack.py silvaengine

```

### c. Install Required Packages for Microcore

Set up the essential packages for Microcore within the Python virtual environment by executing the following installation commands:

```bash
## Get into the container.
docker exec -it container-aws-suits-310 /bin/bash

## Inside the container.
[root@0ed1d4728e0f projects]# source silvaengine_aws/deployment/env/bin/activate
[root@0ed1d4728e0f projects]# pip install ./sample_module

```

### d. Update lambda_config.json

Update **lambda_config.json** at packages for required packages for **silvaengine_microcore_layer**:

```json
"silvaengine_microcore_layer": {
    "packages": [
        "sample_module"
    ],
    "package_files": [],
    "files": {}
}

```

### e. Deploy Microcore

Execute the provided commands within the Python virtual environment to deploy Microcore effectively:

```bash
## Get into the container.
docker exec -it container-aws-suits-310 /bin/bash

## Inside the container.
[root@0ed1d4728e0f projects]# cd silvaengine_aws/deployment/
[root@0ed1d4728e0f projects]# source env/bin/activate
[root@0ed1d4728e0f projects]# python cloudformation_stack.py silvaengine-microcore

```

Remember, meticulous adherence to each step is critical for the successful setup of SilvaEngine.