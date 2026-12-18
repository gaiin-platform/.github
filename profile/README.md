# Amplify

> ## :new: Latest release: v0.9.5.1 (bug fixes and quality of life)
>
> The latest release of both the [frontend](https://github.com/gaiin-platform/amplify-genai-frontend/releases/latest) and the [backend](https://github.com/gaiin-platform/amplify-genai-backend/releases/latest) is **v0.9.5.1**. It is a maintenance release on top of v0.9.5 (the **New UI** release) with bug fixes, quality-of-life improvements, more reliable model and Outlook connections, and security and dependency updates. No new feature flag is required.
>
> - **Deploy the backend before the frontend.**
> - **Read the release notes before upgrading:** [backend v0.9.5.1 notes](https://github.com/gaiin-platform/amplify-genai-backend/blob/main/RELEASE_NOTES_v0.9.5.1.md) and [frontend v0.9.5.1 notes](https://github.com/gaiin-platform/amplify-genai-frontend/blob/main/RELEASE_NOTES_v0.9.5.1.md). They cover the move of three backend stacks to Python 3.12, the breaking change to Outlook attachment downloads (now presigned URLs), ordinary-chat routing now defaulting to on, and the new Alpine standalone frontend image (no change to local development, container count or ports).
> - **Upgrading from v0.9.4 or earlier?** Read the v0.9.5 notes first ([backend](https://github.com/gaiin-platform/amplify-genai-backend/blob/main/RELEASE_NOTES_NEW_UI.md), [frontend](https://github.com/gaiin-platform/amplify-genai-frontend/blob/main/RELEASE_NOTES_NEW_UI.md)). v0.9.5 introduced the New UI, which ships switched off (an administrator turns it on with a feature flag, and the Classic UI remains available), the switch to `osls` (`npm install`, then `npx sls`), and the new document (RAG) pipeline, which needs Amazon Bedrock access to the Nova multimodal embedding model and Amazon Textract.
> - **Upgrading from v0.8.x or earlier?** v0.9.0 moved shared configuration to AWS Parameter Store. Read the [Migration Guide](https://github.com/gaiin-platform/amplify-genai-backend/blob/main/scripts/MIGRATION_README.md) before deploying.

## Overview of Amplify

Amplify is Vanderbilt University's open-source enterprise platform for generative AI, designed to empower organizations with the ability to innovate across disciplines. By offering a flexible and cost-efficient chat-based interface, Amplify allows users to experiment with and deploy generative AI solutions tailored to their specific needs. Its architecture supports vendor independence, ensuring that users can select and switch between a variety of AI models, such as those from OpenAI and Anthropic, without being locked into a single provider.

## Get Help, Report Issues, and Contribute

Everything below is public. **Questions and ideas go to the organization Discussions; bugs and concrete requests go to Issues in the repository the problem lives in.**

| I want to... | Go to |
|---|---|
| Learn where to post what | [Start here](https://github.com/orgs/gaiin-platform/discussions/41) |
| Ask a question, share an idea, or show what I built | [Discussions](https://github.com/orgs/gaiin-platform/discussions) (Q&A, Ideas, Show and tell) |
| Report a bug or request a change to the web UI | [Frontend issues](https://github.com/gaiin-platform/amplify-genai-frontend/issues) |
| Report a bug or request a change to APIs, models, or integrations | [Backend issues](https://github.com/gaiin-platform/amplify-genai-backend/issues) |
| Report a problem with deployment or infrastructure (Terraform) | [IaC issues](https://github.com/gaiin-platform/amplify-genai-iac/issues) |
| Contribute code or documentation | [Contributing guide](https://github.com/gaiin-platform/.github/blob/main/CONTRIBUTING.md) |
| Get help | [Support](https://github.com/gaiin-platform/.github/blob/main/SUPPORT.md) |
| Report a security vulnerability (privately) | [Security policy](https://github.com/gaiin-platform/.github/blob/main/SECURITY.md) |
| Read our community expectations | [Code of Conduct](https://github.com/gaiin-platform/.github/blob/main/CODE_OF_CONDUCT.md) |

## Key Use Cases

Amplify has been deployed in diverse contexts, including:
* **Higher Education**: Streamlining content creation, such as generating quizzes, study guides, or visual aids for lectures.
* **Administrative Operations**: Automating tasks like policy summarization and contract review to improve efficiency.
* **Cross-Disciplinary Research**: Enabling teams from various fields to experiment with generative AI applications, such as data visualization or text generation, while maintaining control over their data.
Amplify’s customization options, such as creating reusable templates and domain-specific assistants, make it an adaptable tool for institutional needs.

## Open-Source Advantage

As an open-source platform, Amplify offers the following benefits:
* **Modification**: Users can tailor the platform to suit unique requirements.
* **Accessibility**: Organizations can deploy Amplify in their own AWS environments, reducing dependency on external providers.
* **Community-Driven Improvements**: Amplify’s open-source model fosters a collaborative ecosystem where users can contribute enhancements and share best practices.

## Amplify Costs & Pricing Overview

Amplify is an **open-source platform**, meaning there are no licensing fees to use it. However, users must cover costs associated with **hosting** and **AI token** usage based on the cloud provider and AI models.

### Estimating Costs

Please Note: the minimum cost associated with hosting an instance of Amplify with no usage is ~$250/mo. This is due to the fact that there are some provisioned resources in AWS do not scale completely to zero, and there is some cost associated with keeping the instance alive.

* Hosting Costs:
  * Users are responsible for paying for AWS costs associated with hosting Amplify.
  * Cost may vary based on usage and configuration.
* AI Token Usage Costs:
  * Amplify connects to AI models that charge per 1,000 input and output tokens (a token is approximately 4 characters of text).
  * Costs depend on the AI model used in your conversations.

For more details on pricing, refer to:

🔗 [AWS Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)

🔗 [OpenAI Pricing](https://openai.com/pricing/)

🔗 [Azure OpenAI Pricing](https://azure.microsoft.com/en-us/products/cognitive-services/openai-service/#pricing)

---

# Getting Started With Amplify

## Architecture

<a href="Amplify_GenAI_Diag.png" target="_blank">
  <img src="Amplify_GenAI_Diag.png" alt="Amplify GenAI Architecture" width="450" height="326">
</a>

## System Requirements
To deploy and operate Amplify, the following system prerequisites are recommended:
* **Hardware/Software Requirements**:
  * AWS account with appropriate IAM permissions
  * Terraform installed and configured
  * Python 3.11, pip, and Node.js with npm (the backend installs its own Serverless Framework fork, `osls`, locally; run it with `npx sls`)
  * Docker installed and configured
  * Domain hosted in Amazon Route 53
  
* **Integration Requirements**:
  * Model access enabled in the AWS Bedrock console for chosen Bedrock-hosted models
  * For the document (RAG) pipeline introduced in v0.9.5: Bedrock access to the Amazon Nova multimodal embedding model (`amazon.nova-2-multimodal-embeddings-v1:0`, offered in us-east-1) and Amazon Textract in your stack's region
  * Optional: a Mixpanel account, if you want usage analytics

---
# How To Use Amplify

* [Using The Chat Interface](https://github.com/gaiin-platform/.github/blob/main/docs/Legacy%20Documentation/chat-interface.md)
* [Conversations View](https://github.com/gaiin-platform/.github/blob/main/docs/Legacy%20Documentation/conversation-view.md)
* [Sharing View](https://github.com/gaiin-platform/.github/blob/main/docs/Legacy%20Documentation/sharing-view.md)
* Workspace View [Deprecated]
* [Assistants, Templates, and Instructions](https://github.com/gaiin-platform/.github/blob/main/docs/Legacy%20Documentation/assistants-templates-instructions.md)
* [How To Share in Amplify](https://github.com/gaiin-platform/.github/blob/main/docs/Legacy%20Documentation/sharing.md)

---

## Setting Up Billing for Amplify’s Supported AI Models

Amplify is open-source and free to use, but users are responsible for AI model costs incurred through Amazon Bedrock, OpenAI, or Azure OpenAI. This guide walks you through setting up billing for these services to ensure uninterrupted access to AI-powered features.

### Setting Up Billing for Amazon Bedrock
Amazon Bedrock provides access to models from Amazon, Anthropic, Meta, Mistral, and other provider models. To enable billing for AI model usage:

**Step 1: Enable Amazon Bedrock in AWS**
* Sign in to your AWS Management Console.
* Navigate to Amazon Bedrock: [AWS Bedrock Console](https://aws.amazon.com/bedrock/).
* Click "Enable Bedrock" if not already activated.

**Step 2: Set Up Billing**
* Go to AWS Billing Dashboard: [AWS Billing](https://console.aws.amazon.com/billing/home).
* Under "Billing Preferences", set up a payment method.
* Enable Cost Alerts to track usage.

**Step 3: Assign IAM Permissions (If Needed)**
* Ensure your AWS user role has "Bedrock:InvokeModel" permissions to use models.
* Use the IAM console to grant access to specific teams.

### Setting Up Billing for OpenAI API (GPT Models)
To use OpenAI’s GPT models in Amplify, you need an OpenAI API key with a valid billing account.

**Step 1: Create an OpenAI Account & API Key**
* Go to [OpenAI Platform](https://platform.openai.com/).
* Sign in or create an account.
* Navigate to API Keys under your account settings.
* Click "Create API Key", then securely store it.

**Step 2: Set Up Billing**
* Go to [OpenAI Billing](https://platform.openai.com/account/billing).
* Add a payment method.
* Set monthly usage limits to avoid unexpected charges.

**Step 3: Enable Usage Monitoring**
* Check "Usage" under OpenAI’s dashboard to track token consumption.
* If needed, set spending caps to prevent excessive costs.

### Setting Up Billing for Azure OpenAI
Azure OpenAI provides access to GPT models (GPT-3.5, GPT-4, GPT-4o, etc.) within an enterprise cloud environment.

**Step 1: Create an Azure Subscription**
* Sign in to [Azure Portal](https://portal.azure.com/).
* Go to Azure OpenAI Service and select "Create a Resource".
* Choose a region that supports OpenAI models.

**Step 2: Enable Billing**
* Go to [Azure Cost Management](https://azure.microsoft.com/en-us/products/cost-management).
* Select "Payment Methods" and add a credit card or invoice-based billing.
* Set up spending limits and cost alerts.

**Step 3: Generate an API Key**
* Navigate to Azure OpenAI Resource.
* Go to Keys and Endpoint.
* Copy your API Key and endpoint for Amplify integration.

#### Monitoring & Managing Costs
To avoid unexpected expenses, follow these best practices:

* ✔ Set up cost alerts in AWS, OpenAI, or Azure.
* ✔ Monitor token usage in your provider’s billing dashboard.
* ✔ Use lower-cost models (e.g., Claude Instant, GPT-3.5) when applicable.
* ✔ Enable spending caps to control monthly costs.

### Next Steps
Once billing is set up, you can integrate your API key with Amplify to start using AI-powered features

## Amplify Deployment Steps

These are the deployment instructions to deploy Amplify-GenAI in your own AWS environment. This deployment will create many resources in your account. Please be aware that there are costs associated with deploying the following application.

### 1. Clone Repositories

- Clone all three repositories (`amplify-genai-frontend`, `amplify-genai-backend`, and `amplify-genai-iac`) from `https://github.com/gaiin-platform` into the same directory on your local machine.

### 2. Terraform Initialization and Application

- Navigate to the `amplify-genai-iac` project on your local machine.
- Configure the Terraform variables by copying the `amplify-genai-iac/<env>/terraform.tfvars_sample` file to `amplify-genai-iac/<env>/terraform.tfvars`.
- Update the `terraform.tfvars` file with the specific values for your deployment. You will need to configure the following variables:
  - Load balancing vars: `public_subnet_cidrs`, `private_subnet_cidrs`, `alb_name`, `domain_name`, `app_route53_zone_id`
  - Cognito vars: `cognito_domain`, `cognito_route53_zone_id`
  - ECS vars: `ecs_alarm_email`
- If this is the first time you are deploying, initialize your Terraform environment by running `terraform init`.
- Apply your Terraform configuration using `terraform apply`. Occassionally, you will see an "access denied" error when trying to apply a policy to a resource. You may need to run `terraform apply` again to correct this issue.

### 3. Configure Serverless Framework Variables

- After applying Terraform configurations, save the outputs from the Terraform state. These will be used in the variables needed for the Serverless Framework deployment.
- Create and configure a `amplify-genai-backend/var/<env>-var.yml` file using the values from the Terraform outputs. Use `amplify-genai-backend/<env>-var.yml-example` as a reference for the required format and variables. You will need to configure all variables. The reference sample includes comments to denote which variable from the Terraform outputs are to be used.
- If you wish to use Bedrock Guardrail, add the following parameters:
  - `BEDROCK_GUARDRAIL_ID`: The ID of the Amazon Bedrock Guardrail to use. _This is optional and should be left blank to not enable use of a Guardrail._
  - `BEDROCK_GUARDRAIL_VERSION`: The version number of the Bedrock Gaurdrail to use. _This is optional and should be left blank if a Guardrail is not to be used and the Gaurdrail ID is empty._


### 4. Backend Package Installation

- Install the necessary Serverless plugins by running the following commands in the `amplify-genai-backend` directory. If you previously installed the upstream `serverless` package globally, remove it so it does not shadow the local `osls` copy:

  ```sh
  npm install 
  ```

- For the JavaScript dependencies, navigate to the `amplify-genai-backend/amplify-lambda-js` directory install the necessary Node.js packages:

  ```sh
  npm install 
  ```

- Package `markitdown` for deployment by nagivating to the `amplify-genai-backend/amplify-lambda/markitdown` directory, then run the install script (elevation may be required as sudo):

  ```sh
  sudo ./markitdown.sh
  ```

### 5a. Populate AWS Parameter Store

Before deploying any backend services, you must populate AWS Parameter Store with your shared environment variables. Navigate to the `amplify-genai-backend/scripts` directory and run:

  ```sh
  python3 populate_parameter_store.py --stage <env> --dep-name <dep-name>
  ```

- `<env>` is your deployment stage (e.g., `dev`, `prod`)
- `<dep-name>` is your deployment name as defined in your var file
- This script reads your `<env>-var.yml` file and populates the corresponding SSM parameters
- All Lambda services resolve shared configuration from Parameter Store at deploy time — **services will fail to deploy without this step**
- For more details, see the [Migration Guide](https://github.com/gaiin-platform/amplify-genai-backend/blob/main/scripts/MIGRATION_README.md)

### 5b. Deploy Serverless Backend Services

- To deploy the Python 3.11 backend services using the Serverless Framework, navigate to the `amplify-genai-backend` directory.
- Deploy all backend lambdas by running the following commands:

  ```sh
  npx sls deploy --stage <env>
  ```

- If an individual service fails to deploy, and you cannot resolve the issue through the Serverless Framework, you may need to manually delete the associated CloudFormation stack from the AWS console before retrying the deployment.

- To deploy an individual service, execute:

  ```sh
  npx sls <service-name>:deploy --stage <env>
  ```

- where `service-name` is the specific service key as defined in `serverless-compose.yml`.

- If you deploy services individually, deploy `amplify-lambda` to completion before `embedding`: `embedding` reads a Parameter Store value that `amplify-lambda` creates during its deploy.

### 5c. Deploy Optional Standalone Services

The following services are **not included** in `serverless-compose.yml` because they are not universally deployed. If your deployment uses any of these, you must deploy them individually by navigating into each service directory:

- **Agent Loop** (`amplify-agent-loop-lambda/`) — Required if using agent loop functionality.
- **Assistants API** (`amplify-lambda-assistants-api/`) — Required if using the Assistants API.
- **Office 365 Integration** (`amplify-lambda-assistants-api-office365/`) — Required if using Office 365 integration.
- **Google Integration** (`amplify-lambda-assistants-api-google/`) — Required if using Google Workspace integration.

To deploy each standalone service (these directories have no `package.json` of their own; if `npx sls` cannot find the local `sls`, run `../node_modules/.bin/sls deploy --stage <env>` instead):

  ```sh
  cd amplify-agent-loop-lambda
  npx sls deploy --stage <env>
  cd ..

  cd amplify-lambda-assistants-api
  npx sls deploy --stage <env>
  cd ..

  # Deploy if using Office 365 integration
  cd amplify-lambda-assistants-api-office365
  npx sls deploy --stage <env>
  cd ..

  # Deploy if using Google Workspace integration
  cd amplify-lambda-assistants-api-google
  npx sls deploy --stage <env>
  cd ..
  ```

### 6. Update Task Definition and Apply Terraform Configuration

After deploying the backend services, you will need to update certain variables in your Terraform (IAC) configuration:

- Obtain the following environment specific (e.g., `dev`, `prod`) variables from the deployed backend services and AWS Console:
  - `API_BASE_URL`: The base URL for your API endpoints. This should be the custom API domain within the API gateway console.
  - `CHAT_ENDPOINT`: The exported variable from the `amplify-js-<env>`` CloudFormation stack.
  - `COGNITO_CLIENT_ID`: Found in the App Client settings within the Cognito console on AWS.
  - `COGNITO_ISSUER`: The base URL for your Cognito user pool, found in the Cognito console on AWS.
  - `COGNITO_DOMAIN`: The custom Cognito domain, found in the App integration tab of the Cognito console on AWS.
  - `NEXTAUTH_SECRET`: A new random secret used during the auth stage (you will use this in the next step as well)
  - `NEXTAUTH_URL`: The fully protocol and domain name for where you are hosting your installation

- Update the `amplify-genai-iac/<env>/terraform.tfvars` file with the newly obtained values for the respective variables.

- Apply the updated Terraform configuration by running `terraform apply` within the `amplify-genai-iac/<env>` project directory.

Additionally, certain secrets must be updated manually in the AWS Secrets Manager or via AWS CLI:

- Navigate to the AWS Secrets Manager and locate the secret named `amplify-app-secrets`.
- Manually update the following secret values:
  - `COGNITO_CLIENT_SECRET`: Can be found in the App Client settings within the Cognito console in AWS.
  - `GEMINI_API_KEY`: If using Gemini models, create and populate this with your API key.
  - `NEXTAUTH_SECRET`: The random secret for next auth that you used in tfvars above.
  - `OPENAI_API_KEY`: Insert your OpenAI API Key.

### 7. Build and Deploy to ECR

- To build the container and deploy it to the service, follow these steps:
  - Authenticate to Amazon ECR using the AWS CLI. (For steps, visit Amazon ECR in the AWS Management Console, select the private repository, and click `View Push Commands`.)
  - Build the Docker image from the Frontend Repository directory using this command: 

    ```sh
    docker build -t <env>-<ecr_repo_name> .
    ```

  Replace `env` with the deployment environment, and `ecr_repo_name` is the name given in the `amplify-genai-iac/<env>/terraform.tfvars` file.

  - Tag the Docker image with the `latest` tag and a unique tag that includes the date and SHA digest of the image.
  - Push the Docker image to the Amazon ECR repository with the `docker push` command.
  - Update the ECS service to use the new Docker image by forcing a new deployment with the AWS CLI or via the AWS Management Console.

### 8. Configure Secrets and Azure Endpoints

- Configure the `amplify-genai-backend/misc_deployment_files/endpoints.json` file with your Azure endpoints and associated keys. Update the AWS Secrets Manager secret titled `<env>-openai-endpoints`.

### 9. Enable and configure SSO (optional)

We recommend validating your environment by first logging in with a Cognito user. When ready, to enable Single Sign-On (SSO) support, you will need to update certain variables in your Terraform (IAC) configuration.

- Obtain the SAML metadata URL for your SSO/SAML provider.

- Determine the attribute mapping between your provider and Cognito.

- Update the `amplify-genai-iac/<env>/terraform.tfvars` file:
  - Change `use_saml_idp` from `false` to `true`
  - Update `sp_metadata_url` value with your SAML provider's metadata URL
  - Add `attribute_mapping` parameter following this format (adjusting the mapping as neeeded for your environment):

    ```
    attribute_mapping = {
      email       = "E-Mail Address"
      name        = "Name"
      given_name  = "Given Name"
      family_name = "Surname"
      "custom:saml_groups" = "groups"
    }
    ```

- Apply the updated Terraform configuration by running `terraform apply` within the `amplify-genai-iac/<env>` project directory.

### 10. Clean Up & Config Protection

- After the deployment, remove any temporary files or secrets that were created during the process. This includes any local configuration files or sensitive information that should not be stored permanently.
- We recommend committing your cloned repos with your specific configuration to your organization Git/code repository for backup and version control.

## User Guides

For guides on how to use the Amplify platform, please refer to [the documentation located here](../docs). Currently, there is documentation for: 
1) [API Guides](../docs/API%20Guides)
2) [Assistant Guides](../docs/Assistant%20Guides)
3) [Integration Guides](../docs/Integration%20Guides)
4) [Sharing Guides](../docs/Sharing%20Guides)
5) [Utility Guides](../docs/Utility%20Guides)

For the legacy documentation, check [here.](../docs/Legacy%20Documentation)



## Notes

- Throughout the deployment process, ensure that you are in the correct directories when executing commands.
- Always verify the output of each command to ensure that there are no errors before proceeding to the next step.
- It is recommended to document the values of important variables and outputs for future reference and troubleshooting.
- If you have any questions or encounter issues during the deployment process, ask in the [org Discussions](https://github.com/orgs/gaiin-platform/discussions), or open an issue in the relevant repository (see [where to post what](https://github.com/orgs/gaiin-platform/discussions/41)).

Copyright (c) 2024-2025 Vanderbilt University  
Authors: Jules White, Allen Karns, Karely Rodriguez, Max Moundas
Contributions: Jason Bradley (AWS), Kai Xu (AWS), Maria Fassinger (AWS)
