To configure the SilvaEngine, follow these steps:

1. **Clone the Repository:**
Start by cloning the repository to your local machine. This gives you access to all the necessary files and resources.
    
    Repository Link: https://github.com/ideabosque/silvaengine_docker
    
2. **Set up and Configure Docker:**
Docker is vital for the operation of SilvaEngine. Ensure that Docker is installed and properly configured on your system for smooth SilvaEngine execution. Here are the sub-steps:
    1. Add the RSA key under `python/.ssh`.
    2. Create `www/logs/` and `projects/` folders.
    3. Create and update the `.env` file.
        
        ```bash
        LC_ALL=C.UTF-8
        LANG=C.UTF-8
        TZ=America/Los_Angeles
        PROJECTS_FOLDER={the folder of projects}
        DEBUGPY={the debug py file}
        
        ```
        
    4. Build the image using `docker compose build`.
3. **Prepare the SilvaEngine Environment:**
Ensure that the environment is correctly set up by configuring necessary variables, dependencies, or specific settings tailored to your setup. Follow these sub-steps:
    1. Download `silvaengine_aws` and other related projects under the projects folder (PROJECTS_FOLDER).
        
        https://github.com/ideabosque/silvaengine_aws
        
    2. Launch the container using `docker compose up -d`.
    3. Add a symbolic link for the python virtual environment in the docker container.
        
        ```bash
        ## Get into the container.
        docker exec -it container-aws-suits-310 /bin/bash
        ## Inside the container.
        [root@0ed1d4728e0f projects]# cd silvaengine_aws/deployment/
        [root@0ed1d4728e0f projects]# ln -s /var/python3.10/silvaengine/env/ env
        
        ```
        
4. **Deploy into AWS:**
After completing the preceding steps, you're ready to deploy the SilvaEngine into AWS. This involves deploying required resources, configuring security settings, and ensuring that the SilvaEngine functions seamlessly in the AWS environment.
    1. Configure .env.
        
        ```bash
        #### Setting for the stack deployment
        root_path=../                                                   # The root path of the stack.
        site_packages=env/lib/python3.10/site-packages                  # The path of the python packages.
        
        #### local dev
        bucket=XXXXX                                                    # The S3 bucket to store the zip packages.
        region_name=us-west-2                                           # The AWS region.
        aws_access_key_id=XXXXXXXXXXXXXXXXXXXX                          # AWS ACCESS KEY ID.
        aws_secret_access_key=XXXXXXXXXXXXXXXXXXX                       # AWS SECRET ACCESS KEY.
        iam_role_name=silvaengine_exec                                  # AWS IAM Role Name.
        ## Sync variables for functions and layers
        functions=silvaengine_area_resource,silvaengine_agenttask,silvaengine_microcore
        layers=silvaengine_layer,silvaengine_microcore_layer
        ## Variables for aws lambda functions
        REGIONNAME=us-west-2
        runtime=python3.10                                                  # The runtime of the lambda function (optional).
        security_group_ids=sg-XXXXXXXXXXXXXXXXXXXX                          # security_groupd_id for the access permission of lambda (optional).
        subnet_ids=subnet-XXXXXXXXXXXXXXXXXXXX,subnet-XXXXXXXXXXXXXXXXXXXX  # subnets for the access permission of lambda (optional).
        DYNAMODBSTREAMENDPOINTID=XXXX                                       # DynamoDB stream endpoint for lambda (optional).
        ## Versions for Lambda functions and layers in S3 bucket (optional)
        silvaengine_area_resource_version=XXXXXXXXXXXXXXXXXXX           # The version of the silvaengine_area_resource_version.
        silvaengine_agenttask_version=XXXXXXXXXXXXXXXXXXX               # The version of the silvaengine_agenttask_version.
        silvaengine_layer_version=XXXXXXXXXXXXXXXXXXX                   # The version of the silvaengine_layer_version.
        silvaengine_microcore_version=XXXXXXXXXXXXXXXXXXX               # The version of the silvaengine_microcore.
        silvaengine_microcore_layer_version=XXXXXXXXXXXXXXXXXXX         # The version of the silvaengine_microcore_layer.
        
        ```
        
    2. Deploy the SilvaEngine framework foundation.
        
        ```bash
        ## Get into the container.
        docker exec -it container-aws-suits-310 /bin/bash
        ## Inside the container.
        [root@0ed1d4728e0f projects]# cd silvaengine_aws/deployment/
        [root@0ed1d4728e0f projects]# source env/bin/activate
        [root@0ed1d4728e0f projects]# python cloudformation_stack.py silvaengine
        
        ```
        
    3. Install the required packages for microcore.
        
        ```bash
        ## Get into the container.
        docker exec -it container-aws-suits-310 /bin/bash
        ## Inside the container.
        [root@0ed1d4728e0f projects]# source silvaengine_aws/deployment/env/bin/activate
        [root@0ed1d4728e0f projects]# pip install ./sample_module
        
        ```
        
    4. Update **lambda_config.json** at packages for required packages for **silvaengine_microcore_layer**.
        
        ```json
        "silvaengine_microcore_layer": {
            "packages": [
                "sample_module"
            ],
            "package_files": [],
            "files": {}
        }
        
        ```
        
    5. Deploy microcore.
        
        ```bash
        ## Get into the container.
        docker exec -it container-aws-suits-310 /bin/bash
        ## Inside the container.
        [root@0ed1d4728e0f projects]# cd silvaengine_aws/deployment/
        [root@0ed1d4728e0f projects]# source env/bin/activate
        [root@0ed1d4728e0f projects]# python cloudformation_stack.py silvaengine-microcore
        
        ```
        

Remember, meticulous adherence to each step is critical for the successful setup of the SilvaEngine.
