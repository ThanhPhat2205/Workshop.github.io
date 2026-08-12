---

title: "Week 6 Worklog"
date: 2026-07-27
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
----------------------

### Time:

**From July 27, 2026 to July 31, 2026**

### Week 6 Objectives:

* Fully set up the environment required to deploy the system to AWS.
* Become familiar with using Terraform to define and manage infrastructure.
* Organize the Infrastructure directory in a way that is easy to manage and convenient for development.
* Deploy the main components of the serverless architecture to the AWS environment.
* Connect the application to the AWS resources after deployment.
* Document the deployment process to support the development of Workshop materials.

### Tasks Completed:

| Day       | Date       | Tasks Performed                                                                                                                                                                  | Reference Materials                                                                                            |
| --------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Monday    | 27/07/2026 | Checked the development and deployment environment, installed AWS CLI and Terraform, and configured the authentication information and AWS Region used for the project.          | [Terraform AWS - Install CLI](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli) |
| Tuesday   | 28/07/2026 | Organized the Infrastructure directory and began writing Terraform configurations, including the AWS Provider, variables, resources, and outputs.                                | [Terraform Language](https://developer.hashicorp.com/terraform/language)                                       |
| Wednesday | 29/07/2026 | Initialized Terraform using `terraform init`, generated an execution plan with `terraform plan`, reviewed the configuration, and resolved issues before deploying the resources. | [Terraform Init](https://developer.hashicorp.com/terraform/cli/commands/init)                                  |
| Thursday  | 30/07/2026 | Deployed the Infrastructure using `terraform apply` and then verified AWS components such as IAM, Cognito, S3, CloudFront, Lambda, API Gateway, DynamoDB, and SQS FIFO.          | [Terraform Apply](https://developer.hashicorp.com/terraform/cli/commands/apply)                                |
| Friday    | 31/07/2026 | Connected the frontend and backend processing components to the AWS infrastructure and documented the deployment steps, commands, and results to prepare the Workshop materials. | Team source code and deployment documentation                                                                  |

### Results Achieved in Week 6:

* Successfully installed and verified the operation of the tools required for development and deployment:

  * **AWS CLI**
  * **Terraform**
* Configured the working environment, AWS Region, and authentication information required for the project.
* Created the **Infrastructure** directory structure and began managing AWS resources using Terraform.
* Gained an understanding of the basic Terraform workflow:

  * `terraform init`: initializes the project and downloads the required providers.
  * `terraform plan`: reviews and previews the expected changes to the Infrastructure.
  * `terraform apply`: applies the configuration and creates or updates resources on AWS.
* Deployed the main components of the project's architecture:

  * **AWS IAM**
  * **Amazon Cognito**
  * **Amazon S3**
  * **Amazon CloudFront**
  * **AWS Lambda**
  * **Amazon API Gateway**
  * **Amazon DynamoDB**
  * **Amazon SQS FIFO**
* Verified the connectivity between the application source code and the AWS resources after the Infrastructure was provisioned.
* Gained additional experience in troubleshooting configuration and deployment issues using Terraform.
* Documented the deployment procedures, commands used, and actual results as a basis for developing the **Workshop** materials.
