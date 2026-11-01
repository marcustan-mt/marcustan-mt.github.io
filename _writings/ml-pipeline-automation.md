---
title: "Automation of ML Pipelines Using Dockers & ECS"
subtitle: "Operationalizing ML models with AWS services and Docker containerization"
category: "Data & Analytics"
tags: [mlops, docker, ecs, aws, deployment, automation]
order: 14
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Have you built many ML models using your favorite IDEs, and not knowing how to operationalize it regularly? Do you also face the problem of larger data sizes and your compute resource is insufficient to train/launch your models? If yes, this writeup is for you - we’ll discuss how we can automate the ML pipelines using AWS services with containers such as dockers to simplify the monthly run of your models!

</div>

## \[1\] Introduction

**Have you built multiple machine learning (ML) models in your favorite IDEs but struggled to operationalize them for regular use?** Do you also find yourself running into limitations with data sizes or insufficient compute resources, making it difficult to efficiently train and deploy your models?

If so, this guide is for you.

In this write-up, we will explore how to **automate ML pipelines using AWS services**, leveraging containerization technologies such as Docker. By integrating AWS with Docker, we can simplify and scale the recurring tasks of training and deploying models, allowing you to run your models on-demand, whether on a monthly or more frequent basis, without manual intervention.

(And no, I’m not sponsored by any of the tools that you see!)

## \[2\] Assumptions

- **#1: AWS CLI Installation and Configuration**
  - Assume you have already installed the AWS CLI and successfully authenticated.
  - You can follow this guide to install and configure it: [AWS CLI Installation and SSO Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso-tutorial.html#cli-configure-sso-tutorial-commands).
  - To configure AWS credentials, use the command `aws configure`, which stores your credentials locally.
  - Ensure you have access to S3 buckets by following these steps:
    1. Navigate to the AWS Management Console and select the IAM service.
    2. If you don't already have an IAM user, create one. Copy the access key and secret, which will be needed later. If you already have a user but lack the key, use the **Create Access Key** button under the **Security Credentials** tab to generate a new one.
    3. Run `aws configure` on your development machine and input the access key, secret, and optionally set the default region (`us-east-1`) and output format (`text`).
    4. In IAM, open your user profile, click **Add Permissions**, select **Attach existing policies directly**, search for and attach both **AmazonS3FullAccess** and **AmazonEC2ContainerRegistryFullAccess**.
- **#2: Linux/Unix Development Environment**
  - Assume your development environment is already set up on a Linux or Unix-based operating system.
  - If needed, refer to this guide to set up EC2 instances: [Getting Started with EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html).
  - Keep in mind this setup is for development purposes, and your instance is sized accordingly for working with training data.
- **#3: Docker Installation**
  - Assume Docker is installed on your development machine.
  - If it isn't installed, follow this guide to get it set up: [Install Docker for AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-docker.html).
- **#4: Small Dataset Available**
  - Assume you have a small dataset that can be processed locally on your dev machine.
  - A simple example dataset could include housing prices as the target variable (`y`) and square footage as the feature (`x`).
- **#5: Pre-existing Model Code for Predictions**
  - Assume you already have code for a simple model, such as a linear regression, which you'll use to make predictions.
  - A simple linear regression implementation can be found here: [scikit-learn LinearRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html).

## \[3\] Okay, I’ve setup my environment. What next?

**I’ve attached a folder here that contains all the code that you might need. Folder Overview** (to be cloned into your development environment):

<p class="file-attachment">📎 <a href="/assets/files/writings/ml-pipeline-automation/ml-pipeline-template.zip">ml-pipeline-template.zip</a> (Dockerfile, build.sh, run.py and src/model_pipeline.py)</p>

- **build.sh**: A bash script that automates the process of building your Docker image and pushing it to Amazon ECR (Elastic Container Registry). Update the AWS account ID, region and repository name at the top (marked `# UPDATE`).
- **Dockerfile**: Defines the environment for your application. It outlines the necessary dependencies, installs required packages, and specifies the entry point for running the application inside a Docker container.
- **requirements.txt**: A list of Python libraries needed to run your application. These dependencies will be installed inside the Docker container as part of the build process.
- **run.py**: The entry point that the Docker container and the AWS Batch job call. It passes an optional run label (e.g. a date) to the model script, which uses it to name the output folder in S3.
- **src/model_pipeline.py**: The main Python script containing the core logic for your machine learning model. This is where the model is trained, evaluated, and executed. Focus your development efforts here: all the settings you need to change (S3 bucket and paths, column names, model settings, optional email summary) are in the configuration block at the top, marked `# UPDATE`.

## \[4\] Let’s Roll!

Now the fun stuff - actually setting up the right commands so that you can launch/productionize your models at scale!

#### Step 1: Test in Development Environment with a Small Dataset

1. **Build the Docker Image**

   Use the following command to build your Docker image:

   ```shell
   docker build -t ml-pipeline .
   ```

2. **Run the Docker Image**

   Execute the Docker container, mounting your AWS credentials for authentication:

   ```shell
   docker run --rm -v ${HOME}/.aws/credentials:/root/.aws/credentials:ro ml-pipeline python3 /app/run.py 2024-11-01
   ```

   1. This command runs your application inside the container: `run.py` calls `src/model_pipeline.py` with the run label `2024-11-01`.
   2. To confirm a successful run, check your S3 bucket for `model_summary.csv` and `recommendations.csv` under `<output prefix>/2024-11-01/`. The functions for reading from and writing to S3 (`s3_read` and `s3_write`) are already available in `src/model_pipeline.py`.

#### Step 2: Set Up Cloud Resources for Model Runs

[![How the pieces fit together: the image is pushed to ECR, a Batch job definition points to it, and jobs run through a job queue on a managed EC2 compute environment that reads from and writes to S3.](/assets/img/writings/ml-pipeline-automation/architecture.svg)](/assets/img/writings/ml-pipeline-automation/architecture.svg)

Once you've successfully run a sample model in your development environment, follow these steps to create the necessary cloud infrastructure for future model runs:

1. **IAM Roles Setup**

   Ensure you have the correct IAM roles to execute the job. If the required roles do not exist, create a new IAM role with the following policies attached:

   1. `AmazonEC2FullAccess`
   2. `AmazonECSTaskExecutionRolePolicy`
   3. `AmazonS3FullAccess`
   4. `AWSLambda_FullAccess`

2. **Create an ECR Repository**

   Navigate to the **Elastic Container Registry (ECR)** in the AWS Console and create a new repository to store your Docker images.

   - **Visibility:** Private
   - **Repository name:** something descriptive, e.g. `ml-pipeline`
   - Keep the other settings as default and create the repository, then copy its **URI** (`<account-id>.dkr.ecr.<region>.amazonaws.com/ml-pipeline`). This is where `build.sh` pushes the image.

Once the ECR repository has been created, you can push your Docker image by running the `build.sh` script. After SSH-ing into your development desktop, simply execute the following command:

```shell
./build.sh
```

This will automate the process of building your Docker image and pushing it to your ECR repository.

{: start="3"}
1. **Go to AWS Batch; create a job definition**

   The job definition tells AWS Batch *what* to run: which Docker image, which command, and how much CPU and memory it needs.

   1. In the AWS Batch console, open **Job definitions** and choose **Create**.
   2. **Orchestration type:** Amazon EC2 (single-node job).
   3. **Container configuration**
      - **Image:** the ECR image URI from the previous step, e.g. `<account-id>.dkr.ecr.<region>.amazonaws.com/ml-pipeline:latest`
      - **Command:** the same command you tested locally, with each input replaced by a `Ref::` placeholder, e.g. `["python3", "/app/run.py", "Ref::run_date"]`
      - **vCPUs and memory:** size these for your model. They must fit on the instance types allowed in the compute environment, otherwise the job never starts (see [memory management](https://docs.aws.amazon.com/batch/latest/userguide/memory-management.html)).
      - **Execution role / job role:** the IAM role from step 1, so the container can pull the image and read and write S3.
   4. **Parameters:** add a default value for every `Ref::` placeholder (e.g. `run_date` = `2024-11-01`, which the template uses to name the output folder in S3). These defaults can be overridden each time you submit a job.
   5. Keep the other settings as default and create the job definition.

{: start="4"}
1. **Create a compute environment and have the following instance configuration**

   The compute environment decides *where* jobs run: which EC2 instance types, and how many can run at the same time.

   1. Open **Compute environments** and choose **Create**.
   2. **Configuration:** Amazon EC2, **Managed**, and the default Batch service role. Adding an EC2 key pair is optional; it is only needed if you want to SSH into a running host to debug.
   3. **Instance configuration**
      - **Provisioning model:** On-Demand
      - **Minimum vCPUs:** `0`, so instances are shut down and you pay nothing while no jobs are running
      - **Maximum vCPUs:** the cap on parallel work (max vCPUs ÷ vCPUs per instance = how many hosts can run at once)
      - **Allowed instance types:** `optimal`, or a specific family that fits the vCPU and memory set in the job definition
   4. **Launch template:** only needed if a job needs more than the default ~20 GB of disk. Create one that enlarges the root volume and select it here ([how to](https://repost.aws/knowledge-center/batch-ebs-volumes-launch-template)).
   5. Keep the other settings as default and create the compute environment.

{: start="5"}
1. **Create a job queue**

   Jobs wait in the queue until the compute environment has capacity for them.

   1. Open **Job queues** and choose **Create**, with **Amazon EC2** as the orchestration type.
   2. Give it a name and a priority (any value works if this is your only queue).
   3. Under **Connected compute environments**, select the compute environment from step 4, then create the job queue.

#### Step 3: Run the job!

1. In the AWS Batch console, open **Jobs** and choose **Submit new job**.
2. Select the **job definition** and **job queue** created above.
3. Under **Parameters**, override the defaults with the values for this run (e.g. `run_date` = `2024-12-01`), then submit.
4. Follow the job as it moves through `SUBMITTED` → `RUNNABLE` → `STARTING` → `RUNNING` → `SUCCEEDED`. The container logs are in CloudWatch Logs, linked from the job's detail page.
5. Check the S3 bucket for the output file written by your code, the same check as in Step 1.

**If a job stays in `RUNNABLE`:** the most common causes are that the job definition asks for more vCPUs or memory than any allowed instance type has, or that the account has hit its On-Demand EC2 vCPU quota (check *Service Quotas → Amazon EC2*). See [Why is my AWS Batch job stuck in RUNNABLE status?](https://repost.aws/knowledge-center/batch-job-stuck-runnable-status)

## \[5\] Conclusion/Next Steps

To update your code and push the changes to ECR, simply re-run the `build.sh` script. This will automatically prune any old Docker images and push the latest version to your ECR repository.

For more efficient automation, you can explore additional AWS services like **Lambda** and **Step Functions**. These tools can help streamline your workflows, such as automating the execution of your Docker container.

Learn more here: [AWS Lambda and Step Functions Integration](https://docs.aws.amazon.com/step-functions/latest/dg/sample-batch-lambda.html).

Thanks for reading,

😊Marcus
