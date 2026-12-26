# AI-300 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Machine Learning Operations Engineer Associate (AI-300)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AI-300 practice questions](https://www.savemycert.com/practice/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide) on SaveMyCert.

## Question 1

*Design and implement an MLOps infrastructure*

**An engineer creates an Azure Machine Learning workspace by running az ml workspace create with only a name and a resource group. The resource group now holds a storage account, a key vault and an Application Insights instance, but no container registry. What explains the missing registry?** Choose one.

- **a.** The registry is skipped unless the create command passes a registry ID
- **b.** The registry is created in a Microsoft-managed resource group in the subscription
- **c.** The registry is created the first time the workspace builds a custom image
- **d.** The workspace pulls its images from Microsoft's registry, so it needs no registry

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Naming an existing registry is optional. When none is named, the workspace still gets one automatically, just not at creation time.
- **b** ❌ A Microsoft-managed resource group appears with customer-managed keys (subscription-side encryption) and holds Cosmos DB, search and storage, not the registry.
- **c** ✅ Azure Machine Learning creates the workspace's container registry when it first needs one, for example to build a custom environment image.
- **d** ❌ Curated environments use Microsoft base images, but custom environments are built and stored in the workspace's own registry.

**The concept.** A workspace's container registry is created lazily.

**Why this is correct.** The storage account, key vault and Application Insights are created with the workspace when you don't bring your own. The container registry is different: Azure Machine Learning provisions it automatically the first time it has to build a custom Docker image, such as a custom environment or an AutoML deployment image. A missing registry right after creation is therefore expected, not a failed deployment.

**How to reason it out**

1. List the resources a workspace depends on: storage, key vault, Application Insights, container registry.
2. Recall which ones are created with the workspace.
3. Recall that the registry is created on first image build, so its absence is normal.

> **Exam tip:** No custom image built yet means no container registry yet.

</details>

📖 Learn this topic: [AI-300 Azure Machine Learning Workspaces, Datastores, Compute and Access](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-machine-learning-workspace-datastores-compute/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 2

*Design and implement an MLOps infrastructure*

**A platform team wants new Azure Machine Learning workspaces to reuse storage accounts the team already manages as the workspace default storage. Which two existing accounts can't be used for this? (Select TWO.)** Choose 2.

- **a.** A Premium_LRS account that hosts low-latency block blobs
- **b.** A Standard_LRS account with the hierarchical namespace enabled
- **c.** A Standard_LRS general-purpose v1 account the team plans to upgrade
- **d.** A Standard_ZRS general-purpose v2 account in the workspace region
- **e.** A Standard_GRS general-purpose v2 account in another resource group

<details>
<summary>Show answer and explanation</summary>

**Answer: a, b**

- **a** ✅ Premium storage (Premium_LRS or Premium_GRS) can't be the workspace default storage. It can be added later as a datastore.
- **b** ✅ An account with hierarchical namespace (Data Lake Storage Gen2) can't be the default storage. Use it as an ADLS Gen2 datastore instead.
- **c** ❌ A general-purpose v1 account can be brought and upgraded to general-purpose v2 after the workspace is created.
- **d** ❌ Zone-redundant standard general-purpose v2 storage meets the default storage requirements.
- **e** ❌ A standard general-purpose v2 account works, and it can sit in a different resource group from the workspace.

**The concept.** The workspace default storage account has to be a standard account with blob and file support and no hierarchical namespace.

**Why this is correct.** The default storage account holds job logs, snapshots and notebook files, and it needs both Azure Blob and Azure Files capabilities. Microsoft rules out BlobStorage-kind accounts, premium accounts and accounts with hierarchical namespace for this role. Standard redundancy options (LRS, ZRS, GRS) and accounts in other resource groups are fine, and a general-purpose v1 account can be upgraded afterwards. Premium and Data Lake Storage Gen2 accounts can still be connected as extra datastores.

**How to reason it out**

1. Separate the default storage role from datastores.
2. Recall the exclusions: BlobStorage kind, premium, hierarchical namespace.
3. Check each option's SKU and namespace setting against them.
4. Remember both excluded kinds can still be datastores.

> **Exam tip:** Default storage: standard, blob plus file, no hierarchical namespace. Anything else is a datastore.

</details>

📖 Learn this topic: [AI-300 Azure Machine Learning Workspaces, Datastores, Compute and Access](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-machine-learning-workspace-datastores-compute/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 3

*Design and implement an MLOps infrastructure*

**A computer vision team keeps 40,000 labelled JPEG images in one folder on an Azure Machine Learning datastore. Training jobs must mount the whole folder, and the team doesn't want to author an MLTable file. Which kind of data asset should they register?** Choose one.

- **a.** A uri_folder data asset that points at the image folder
- **b.** A uri_file data asset that points at the image folder
- **c.** An mltable data asset that lists the image folder path
- **d.** A datastore registered for the image folder's container

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ uri_folder references a directory, the canonical choice for unstructured files like images in one folder, and needs no MLTable file.
- **b** ❌ uri_file references a single file; a folder of 40,000 images is not one file.
- **c** ❌ mltable needs an MLTable file, which the team wants to avoid, and adds nothing for images in a single folder.
- **d** ❌ A datastore is a connection to storage, not a versioned data asset that jobs reference by name and version.

**The concept.** Data asset types map to the shape of the data: one file, one folder, or a table definition.

**Why this is correct.** uri_folder is the type for a directory of files, including unstructured data such as images, and jobs can mount or download it. uri_file points at exactly one file. mltable is meant for tabular data with a schema or transformations, or for data spread across several locations, and it requires an MLTable file. A datastore only stores connection details; the data asset is what gives the data a name and version.

**How to reason it out**

1. Identify the shape of the data: many files in one directory.
2. Map shapes to types: one file, one folder, or a table definition.
3. Apply the constraint: no MLTable file.
4. Choose uri_folder.

> **Exam tip:** One file: uri_file. One folder: uri_folder. Table with schema or many locations: mltable.

</details>

📖 Learn this topic: [AI-300 Azure Machine Learning Assets: Data Assets, Environments, Components and Registries](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-data-assets-environments-components-registries/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 4

*Design and implement an MLOps infrastructure*

**A team's GitHub Actions workflow signs in to Azure with a client secret stored as a repository secret, then runs az ml commands against a workspace. The security team wants no long-lived Azure credential stored in GitHub at all. What should the team configure for the workflow's sign-in?** Choose one.

- **a.** A federated identity credential on a user-assigned managed identity that trusts the repository
- **b.** A client secret on the same app registration that a scheduled workflow rotates monthly
- **c.** A certificate credential on the app registration, stored as an encoded repository secret
- **d.** The workspace's system-assigned managed identity, referenced by its client ID in the workflow

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Workload identity federation lets azure/login exchange the GitHub-issued OIDC token for an Entra token, so no secret or certificate is stored in GitHub. Microsoft recommends it for Azure Machine Learning workflows.
- **b** ❌ Rotating the secret shortens its life, but a secret is still stored in GitHub, which the requirement rules out.
- **c** ❌ A certificate is still a long-lived credential kept in GitHub; it only changes the credential type.
- **d** ❌ A system-assigned identity belongs to the workspace and can't carry federated credentials for GitHub; a runner outside Azure can't sign in as it.

**The concept.** GitHub Actions can sign in to Azure with OpenID Connect: a federated identity credential on an Entra application or a user-assigned managed identity trusts tokens GitHub issues for the repository.

**Why this is correct.** The requirement is that no long-lived credential lives in GitHub. Only federation meets it: the workflow requests a short-lived OIDC token from GitHub and azure/login exchanges it with Entra ID, so the repository holds only identifiers (client, tenant and subscription IDs). Secrets and certificates, rotated or not, are still stored credentials, and a workspace's system-assigned identity can't be used from a GitHub runner.

**How to reason it out**

1. Note the constraint: nothing long-lived may be stored in GitHub.
2. Rule out every option that stores a secret or certificate, however it is managed.
3. Recall that federated credentials go on an Entra app or a user-assigned managed identity.
4. Choose the federated credential and sign in with client-id, tenant-id and subscription-id.

> **Exam tip:** No stored secret in GitHub means OIDC: a federated credential on an app or user-assigned identity.

</details>

📖 Learn this topic: [AI-300 Infrastructure as Code for Azure Machine Learning: Bicep, Azure CLI, GitHub Actions and Network Isolation](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-mlops-infrastructure-as-code-github-actions/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 5

*Implement machine learning model lifecycle and operations*

**A data scientist trains scikit-learn models in a Jupyter notebook on her own laptop. She wants each run's parameters and metrics recorded in the team's Azure Machine Learning workspace through MLflow, adding only setup lines to the training code. Which two actions should she take? (Select TWO.)** Choose 2.

- **a.** Set the MLflow tracking URI to the workspace's mlflow_tracking_uri value
- **b.** Set the MLFLOW_EXPERIMENT_NAME variable to the name of the workspace
- **c.** Place the workspace's downloaded config.json file next to the notebook
- **d.** Register the laptop as an attached compute target in the workspace
- **e.** Install the azureml-mlflow plugin alongside the mlflow package

<details>
<summary>Show answer and explanation</summary>

**Answer: a, e**

- **a** ✅ Outside Azure compute, MLflow logs to a local mlruns folder until the tracking URI points at the workspace.
- **b** ❌ This only chooses an experiment on whichever tracking server is configured. Without a workspace tracking URI, that is still the local store.
- **c** ❌ config.json is read by MLClient.from_config() in the Azure ML SDK. MLflow doesn't read it, so runs would still be logged locally.
- **d** ❌ Attached compute runs submitted jobs. It doesn't change where an interactive notebook process sends its MLflow data.
- **e** ✅ The plugin lets MLflow talk to the workspace's tracking server and handles Azure authentication. Without it, MLflow can't use an azureml:// tracking URI.

**The concept.** Remote MLflow tracking to an Azure Machine Learning workspace

**Why this is correct.** An Azure Machine Learning workspace acts as an MLflow tracking server, but only Azure compute (studio notebooks, compute instances, jobs on clusters) is configured for it automatically. On a laptop you install mlflow plus the azureml-mlflow plugin, read the workspace's tracking URI (az ml workspace show --query mlflow_tracking_uri, or MLClient), and call mlflow.set_tracking_uri(). config.json and an experiment name don't redirect MLflow, and attaching compute affects jobs, not a local kernel.

**How to reason it out**

1. Notice the code runs outside Azure compute, so nothing is preconfigured.
2. MLflow needs to know where to send data: the workspace tracking URI.
3. MLflow needs the Azure plugin to speak to an azureml:// URI and authenticate.
4. Discard options that configure the SDK, the experiment or job compute instead.

> **Exam tip:** Off Azure compute: pip install azureml-mlflow, then mlflow.set_tracking_uri(<workspace URI>).

</details>

📖 Learn this topic: [AI-300 Model Training in Azure Machine Learning: MLflow Tracking, AutoML, Sweeps, Distributed Training and Pipelines](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-training-mlflow-automl-sweeps-pipelines/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 6

*Implement machine learning model lifecycle and operations*

**A team moved its exploration notebooks from laptops into Azure Machine Learning studio, where they now run on compute instances. Each notebook still begins with a cell that signs in with a service principal secret and calls mlflow.set_tracking_uri(). Security asks for the secret to be removed with the least effort, and runs must keep reaching the workspace. What should the team do?** Choose one.

- **a.** Replace the secret with an interactive browser sign-in in the first cell
- **b.** Delete the sign-in and tracking URI cell and keep the logging code as it is
- **c.** Set MLFLOW_TRACKING_URI on each compute instance and keep the sign-in cell
- **d.** Move the secret into Azure Key Vault and read it in the first notebook cell

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Interactive sign-in would work, but it adds prompts to every session and still configures something that is already configured.
- **b** ✅ Notebooks on compute instances already have MLflow pointed at the workspace, so the cell and its secret are not needed.
- **c** ❌ The sign-in cell still holds the service principal secret, which security asked to remove.
- **d** ❌ This protects the secret better but keeps a credential and extra code that compute instances don't need. It is more effort than removing the cell.

**The concept.** Automatic MLflow configuration on Azure compute

**Why this is correct.** Microsoft documents that the tracking URI is configured automatically in Azure Machine Learning notebooks, Jupyter on compute instances, and jobs on compute clusters. The setup cell was only needed on laptops, so deleting it removes the secret with no other change. Key Vault or browser sign-in would also work but keep unnecessary authentication code, and setting the variable while keeping the sign-in cell leaves the secret in place.

**How to reason it out**

1. Identify where the code now runs: a compute instance.
2. Recall that MLflow is preconfigured there.
3. Choose the option that removes the secret and adds nothing.
4. Reject options that keep or relocate a credential.

> **Exam tip:** On compute instances, studio notebooks and jobs, MLflow already points at the workspace.

</details>

📖 Learn this topic: [AI-300 Model Training in Azure Machine Learning: MLflow Tracking, AutoML, Sweeps, Distributed Training and Pipelines](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-training-mlflow-automl-sweeps-pipelines/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 7

*Implement machine learning model lifecycle and operations*

**A data scientist trained a fraud model on features from an Azure Machine Learning managed feature store. The scoring script of the future online deployment must read the model's feature list from the registered model itself. Where should the training job write feature_retrieval_spec.yaml before the model is registered?** Choose one.

- **a.** In the root folder of the model artifact, keeping the file's default name
- **b.** In the feature store workspace, beside the feature set specification
- **c.** In the code folder of the deployment, next to the scoring script file
- **d.** In a subfolder of the model artifact named after the source feature store

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The spec must sit directly under the model artifact's root folder and its file name can't be changed; that is where the scoring code and lineage tracking look for it.
- **b** ❌ Feature set specifications live in the feature store; the retrieval spec describes one model's inputs and travels with that model's artifact.
- **c** ❌ The code folder isn't part of the registered model, so the model wouldn't carry its feature list and lineage to feature sets wouldn't be tracked.
- **d** ❌ A spec in a subfolder isn't found: Azure Machine Learning expects it under the root of the model folder, not nested.

**The concept.** A feature retrieval specification lists the features a model consumes and is packaged with the model artifact.

**Why this is correct.** Microsoft's guidance is explicit: the feature retrieval specification must be placed under the root folder of the model artifact and its file name (feature_retrieval_spec.yaml) can't be changed. Packaged there, it lets the scoring script load the feature list at inference time and lets the workspace show lineage between the model and its feature sets. A nested folder, the deployment's code folder or the feature store itself all leave the registered model without its spec.

**How to reason it out**

1. Identify what must travel with the model: the list of features it was trained on.
2. Recall where Azure Machine Learning looks for it: the model artifact's root folder.
3. Keep the fixed file name, feature_retrieval_spec.yaml.

> **Exam tip:** Feature retrieval spec: model folder root, fixed name feature_retrieval_spec.yaml.

</details>

📖 Learn this topic: [AI-300 Model Registration and Versioning in Azure Machine Learning: MLflow Models, Feature Retrieval Specs, Responsible AI and Archiving](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-model-registration-versioning/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 8

*Implement machine learning model lifecycle and operations*

**An insurer receives about two million scanned claim files in Blob Storage each day. A registered model must classify all of them overnight, and nobody waits on an individual result. The team wants Azure Machine Learning to handle parallelism across nodes. Which way of serving the model fits?** Choose one.

- **a.** A managed online endpoint called in a loop by a pipeline
- **b.** A Kubernetes online endpoint on an attached AKS cluster
- **c.** A batch endpoint whose model deployment runs on a compute cluster
- **d.** A managed online endpoint with an autoscale rule on CPU usage

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A loop of HTTP calls rebuilds batching by hand. Batch endpoints already provide mini-batching, retries and parallel nodes.
- **b** ❌ This is still a real-time HTTP endpoint, and it adds cluster management; it doesn't read a folder of files and fan it out as a job.
- **c** ✅ Batch endpoints run asynchronous scoring jobs over large file sets, split the input into mini-batches and spread them across the cluster's nodes, which is exactly the overnight, nobody-waiting pattern.
- **d** ❌ Online endpoints answer synchronous HTTP requests one payload at a time; scoring two million files would mean two million calls and paying for always-on instances.

**The concept.** Online endpoints serve low-latency synchronous requests; batch endpoints run asynchronous scoring jobs over large volumes of data.

**Why this is correct.** Microsoft recommends batch endpoints when inference runs over large amounts of data spread across many files, low latency isn't needed and you want parallelism. Invoking the endpoint starts a job that splits the input into mini-batches and runs them across the instances of a compute cluster. Online endpoints, managed or Kubernetes, are for payloads that fit in one HTTP request and callers that wait for the answer.

**How to reason it out**

1. Note the volume: millions of files, not single requests.
2. Note that nobody waits on a result, so latency doesn't matter.
3. Match that pattern to a job-based batch endpoint on a compute cluster.
4. Reject the HTTP endpoints, which would need millions of calls.

> **Exam tip:** Many files, no caller waiting: batch endpoint. One payload, caller waiting: online endpoint.

</details>

📖 Learn this topic: [AI-300 Deploying Models to Production in Azure Machine Learning: Online and Batch Endpoints, Troubleshooting and Safe Rollout](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-online-batch-endpoints-safe-rollout/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 9

*Implement machine learning model lifecycle and operations*

**A retailer serves a demand model from an Azure Machine Learning managed online endpoint. The team wants an alert when the values customers send for features such as basket size and region start to look statistically different from the data the model learned from. Which monitoring signal should they configure?** Choose one.

- **a.** Data quality, comparing model inputs with the training data
- **b.** Data drift, comparing model inputs with the training data
- **c.** Model performance, comparing model outputs with ground truth
- **d.** Prediction drift, comparing model outputs with validation data

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Data quality checks integrity (nulls, wrong types, out-of-range values), not whether a feature's distribution has shifted.
- **b** ✅ Data drift compares the distribution of each input feature in production with a baseline, and Microsoft recommends training data as that baseline.
- **c** ❌ Model performance needs ground truth labels and measures accuracy-type metrics; it doesn't compare input distributions.
- **d** ❌ Prediction drift looks at the distribution of the model's outputs, not at the features customers send in.

**The concept.** Azure Machine Learning model monitoring offers separate built-in signals for input distributions, output distributions, input integrity, feature importance and objective performance.

**Why this is correct.** The requirement is about the statistical distribution of the input features changing compared with what the model learned from. That is the definition of the data drift signal: it computes the baseline distribution of each feature from the reference data, computes the latest production distribution and compares them with a distance or test metric. Prediction drift watches outputs, data quality watches integrity problems, and model performance needs labels.

**How to reason it out**

1. Identify what is being watched: the model's inputs.
2. Identify the comparison: distribution in production versus the training baseline.
3. Match that to the data drift signal.

> **Exam tip:** Inputs changing shape = data drift; outputs changing shape = prediction drift.

</details>

📖 Learn this topic: [AI-300 Model Monitoring in Azure Machine Learning: Data Drift, Data Collection, Endpoint Metrics, Alerts and Retraining Triggers](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-model-monitoring-drift-retraining/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 10

*Design and implement a GenAIOps infrastructure*

**A platform team is setting up Microsoft Foundry for three product teams. The teams must share the same model deployments, network settings and connections, which IT configures once. Each team's agents, uploaded files and evaluation runs must stay separate from the other teams' work. What should the platform team create?** Choose one.

- **a.** A separate Foundry resource for each team, each holding a single project
- **b.** One Foundry resource with a separate connection created for each team
- **c.** One Foundry resource with a separate project for each product team
- **d.** One Foundry resource with a single project shared by the three teams

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ This separates the work, but each resource needs its own deployments, networking and connections, so IT can't configure them once and share them.
- **b** ❌ Connections link the resource to other Azure services; they don't create a boundary for agents, files or evaluations.
- **c** ✅ Projects are child resources that inherit the parent's network settings, deployments and shared connections, while agents, files and evaluations are scoped to each project.
- **d** ❌ A single project shares its agents, files and evaluations with everyone in it, so the teams' work isn't kept apart.

**The concept.** A Foundry resource is the governance boundary (networking, security, deployments, shared connections); a project is the development boundary inside it.

**Why this is correct.** Projects within one Foundry resource reuse the resource's model deployments, network security and shared connections, so IT sets them up once. Agents, files and evaluations are project assets, so each team's work stays in its own project. Separate resources would also isolate the work but would duplicate the deployments and networking the teams are meant to share.

**How to reason it out**

1. Separate what must be shared (deployments, networking, connections) from what must be isolated (agents, files, evaluations).
2. Recall that the resource holds shared settings and projects hold assets.
3. Pick one resource with one project per team.

> **Exam tip:** Share at the Foundry resource; isolate at the project.

</details>

📖 Learn this topic: [AI-300 Microsoft Foundry Environments: Resources, Projects, RBAC, Keyless Auth, Private Networking and Bicep](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-resources-projects-rbac-private-networking/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 11

*Design and implement a GenAIOps infrastructure*

**An engineer creates a resource with the Azure CLI:
```
az cognitiveservices account create --name ml-fdy --resource-group rg-ai \
  --kind AIServices --sku S0 --location eastus \
  --custom-domain ml-fdy --assign-identity
```
The next step in the script, az cognitiveservices account project create --name ml-fdy --resource-group rg-ai --project-name churn --location eastus, fails. Which argument should the engineer have added to the first command?** Choose one.

- **a.** --kind OpenAI with the same SKU and name
- **b.** --allow-project-management true
- **c.** --custom-domain ml-fdy-projects
- **d.** --assign-identity with a user-assigned identity

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The OpenAI kind is a standalone Azure OpenAI resource; projects are a feature of the AIServices kind used here.
- **b** ✅ This enables project management on the resource, which is required before any project can be created on it.
- **c** ❌ The command already sets a globally unique custom subdomain; a different name doesn't enable projects.
- **d** ❌ The command already creates the system-assigned identity; the identity type isn't what blocks project creation.

**The concept.** A Foundry resource is Microsoft.CognitiveServices/accounts of kind AIServices with project management enabled.

**Why this is correct.** Creating a Foundry resource that can hold projects needs kind AIServices, a custom subdomain, a managed identity and project management enabled (--allow-project-management true, the allowProjectManagement property in Bicep). The create command has everything except project management, so the project create call fails. Changing the subdomain or identity type doesn't help, and switching to the OpenAI kind moves away from the Foundry resource type.

**How to reason it out**

1. Read which flags the create command already has.
2. Compare them with what a Foundry resource that holds projects needs: AIServices kind, custom domain, identity, project management.
3. The missing piece is project management.

> **Exam tip:** No allowProjectManagement, no projects: set it when you create the Foundry resource.

</details>

📖 Learn this topic: [AI-300 Microsoft Foundry Environments: Resources, Projects, RBAC, Keyless Auth, Private Networking and Bicep](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-resources-projects-rbac-private-networking/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 12

*Design and implement a GenAIOps infrastructure*

**A platform team must host an open-weight model from the Hugging Face collection in the Foundry model catalog. The model must run on dedicated GPU capacity that Microsoft provisions and patches, behind the project's Foundry endpoint. The team doesn't want to own any clusters. Which deployment option should the team choose?** Choose one.

- **a.** A Serverless API deployment of the Global Standard type
- **b.** A Foundry Local deployment to an Azure Local cluster
- **c.** A managed compute deployment in the Foundry project
- **d.** A Serverless API deployment of the Global Provisioned type

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Serverless API deployments serve Foundry Models (sold by Azure and select partner models) on shared, pay-per-token capacity; Hugging Face collection models are deployed with managed compute.
- **b** ❌ Foundry Local on Azure Local runs on clusters the customer owns and operates, which the team wants to avoid.
- **c** ✅ Managed compute hosts open-source, partner and custom-weight models on dedicated GPU capacity that Foundry provisions and patches, served on the project endpoint.
- **d** ❌ Provisioned throughput reserves capacity for Foundry Models sold by Azure; it isn't how Hugging Face collection models are hosted.

**The concept.** Foundry offers Serverless API deployments for Foundry Models and managed compute for open-source, partner and custom models on Microsoft-managed GPUs.

**Why this is correct.** Models from the Hugging Face collection are deployed with managed compute: Foundry sizes the deployment, provisions the accelerators (A100, H100, H200 or MI300X) and keeps the serving runtime patched, and the deployment is reached through the unified Foundry project endpoint. Serverless API deployment types (Global Standard, provisioned and so on) apply to Foundry Models such as Azure OpenAI models, not to these open-weight models. Foundry Local on Azure Local also hosts models, but on infrastructure the customer owns.

**How to reason it out**

1. Note the model source: an open-weight model from the Hugging Face collection.
2. Note the hosting need: dedicated GPUs that Microsoft runs, no customer clusters.
3. Match that to managed compute, not a Serverless API deployment type.

> **Exam tip:** Open-weight catalog models on Microsoft-run GPUs = managed compute.

</details>

📖 Learn this topic: [AI-300 Foundry Model Deployment: Serverless API, Managed Compute, Model Versioning and Provisioned Throughput](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-model-deployment-provisioned-throughput/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 13

*Design and implement a GenAIOps infrastructure*

**A GenAIOps team keeps each agent's system prompt as a file in a Git repository and labels releases with semantic versioning. The current production prompt is 1.4.2. An engineer rewrites it so the agent returns a new JSON output format that downstream parsers can't read without code changes. How should the new prompt be versioned?** Choose one.

- **a.** Keep version 1.4.2 and retag the commit
- **b.** Increment the major version to 2.0.0
- **c.** Increment the patch version to 1.4.3
- **d.** Increment the minor version to 1.5.0

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Reusing a released version number hides the change and makes past behaviour impossible to reproduce from the tag.
- **b** ✅ A change that alters the output format consumers depend on is a breaking change, which semantic versioning marks with a major increment.
- **c** ❌ A patch increment is for fixes or clarifications that don't change intended behaviour; a new output format changes it.
- **d** ❌ A minor increment signals a backward-compatible improvement; parsers that break on the new format show this change isn't backward compatible.

**The concept.** Semantic versioning for prompts: major = breaking behaviour or format change, minor = backward-compatible improvement, patch = fix that keeps intended behaviour.

**Why this is correct.** Treat a prompt like code: when a change breaks what consumers rely on, such as the output format their parsers read, it is a breaking change and the major version increments (1.4.2 becomes 2.0.0). Minor increments are for compatible refinements such as clearer escalation triggers, and patch increments for clarifications that don't change intended behaviour. Retagging an existing version destroys the link between a version number and one exact prompt text.

**How to reason it out**

1. Ask whether downstream consumers must change to cope with the new prompt.
2. They must, because the output format changed, so the change is breaking.
3. Breaking changes increment the major version and reset minor and patch.

> **Exam tip:** Prompt changes that break consumers bump the major version; compatible refinements bump minor; fixes bump patch.

</details>

📖 Learn this topic: [AI-300 Prompt Engineering, Variants and Versioning: Foundry Agent Versions, Evaluation Comparison and Git](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-prompt-engineering-versioning-git/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 14

*Design and implement a GenAIOps infrastructure*

**Developers on a team build and test agents in an existing Foundry project. They use models that an administrator already deployed and connections that already exist. They must not create projects, deploy models or grant access to others. Which built-in role should they receive?** Choose one.

- **a.** Foundry Project Manager
- **b.** Foundry Account Owner
- **c.** Contributor
- **d.** Foundry User

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ It works for building, but it also lets the holder assign the Foundry User role and publish agents, which goes beyond the requirement.
- **b** ❌ It manages projects, models and role assignments but has no data actions, so developers couldn't build agents with it alone.
- **c** ❌ Contributor can create projects and deploy models but has no data actions for building agents in a project.
- **d** ✅ Foundry User gives the data actions to build and test in a project plus read access, without project creation, model management or role assignment.

**The concept.** Foundry's built-in roles split data-plane building (Foundry User) from management (Project Manager, Account Owner, Owner).

**Why this is correct.** Foundry User is the least-privilege role for developers who build and test with pre-deployed models: it carries the project data actions and reader access, nothing more. Project Manager adds role assignment and agent publishing. Account Owner and Contributor are control-plane roles that can't build agents at all.

**How to reason it out**

1. List what the developers must do: build and test in a project.
2. List what they must not do: create projects, deploy models, assign roles.
3. Choose the role with data actions only.

> **Exam tip:** Building agents with existing deployments needs Foundry User, the least-privilege builder role.

</details>

📖 Learn this topic: [AI-300 Microsoft Foundry Environments: Resources, Projects, RBAC, Keyless Auth, Private Networking and Bicep](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-resources-projects-rbac-private-networking/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 15

*Implement generative AI quality assurance and observability*

**An HR assistant answers policy questions from handbook passages retrieved for each query. Reviewers find answers that address the question but add leave entitlements that appear nowhere in the passages. The team wants an AI-assisted metric that flags exactly this failure across a test dataset. Which built-in evaluator should they add?** Choose one.

- **a.** Relevance
- **b.** Response Completeness
- **c.** Coherence
- **d.** Groundedness

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Relevance compares the response with the query only; an answer that addresses the question scores well even when it invents facts.
- **b** ❌ Response Completeness checks the answer against expected answers for missing information; it doesn't flag additions, and no expected answers are mentioned.
- **c** ❌ Coherence scores the logical flow of the answer, not whether its claims appear in the passages.
- **d** ✅ Groundedness judges whether the response's claims are supported by the retrieved context, so invented entitlements lower its score.

**The concept.** Groundedness measures whether a response stays within its retrieved context (the precision side of RAG quality).

**Why this is correct.** The failure described is fabrication: content beyond the grounding passages. Groundedness compares the response with the context and penalises claims the context doesn't support. Relevance only checks that the response addresses the query, so it misses invented facts; Response Completeness looks for missing content against expected answers, and coherence judges how the answer reads, not what it claims.

**How to reason it out**

1. Name the failure: claims that the retrieved passages don't contain.
2. Find the evaluator that compares the response with the context.
3. Rule out evaluators that look only at the query or at writing quality.

> **Exam tip:** Invented facts beyond the retrieved context: Groundedness. Off-topic answers: Relevance.

</details>

📖 Learn this topic: [AI-300 Generative AI Evaluation in Microsoft Foundry: Test Datasets, Quality and Safety Metrics, Custom Evaluators and CI](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-genai-evaluation-quality-safety-metrics/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 16

*Implement generative AI quality assurance and observability*

**A RAG app's latest evaluation run shows an average relevance score of 4.6 and an average groundedness score of 2.1, both on the 1-5 scale, over the same rows. The rows contain the query, the retrieved context and the response. What do these results most likely indicate?** Choose one.

- **a.** Retrieved passages are off topic but the answers stick closely to those passages
- **b.** Answers read awkwardly although the facts in them match the passages
- **c.** Answers are well supported by the passages but often miss what users asked
- **d.** Answers address the questions but make claims the retrieved passages don't support

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Answers that stick to their context would score high on groundedness, not 2.1.
- **b** ❌ Awkward wording shows up in fluency or coherence; matching facts would give high groundedness.
- **c** ❌ That pattern gives high groundedness and low relevance, the reverse of these scores.
- **d** ✅ High relevance means the answers are on topic; low groundedness means their claims go beyond the context.

**The concept.** Relevance scores the response against the query; groundedness scores it against the retrieved context.

**Why this is correct.** The two evaluators look at different pairs. Relevance (query + response) is high, so the answers address what was asked. Groundedness (response + context) is low, so the answers contain material the context doesn't support. Together they describe on-topic but fabricated answers. An answer can be relevant without being grounded, which is why RAG evaluations run both.

**How to reason it out**

1. Recall what each evaluator compares the response with.
2. High relevance: the answers are on topic.
3. Low groundedness: the claims aren't supported by the context.
4. Combine the two readings.

> **Exam tip:** Relevant but ungrounded = on-topic answers with invented content; check both metrics in a RAG run.

</details>

📖 Learn this topic: [AI-300 Generative AI Evaluation in Microsoft Foundry: Test Datasets, Quality and Safety Metrics, Custom Evaluators and CI](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-genai-evaluation-quality-safety-metrics/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 17

*Implement generative AI quality assurance and observability*

**A team created a Foundry project from a template with no connected resources, deployed a prompt agent and sends it production traffic. When an engineer opens the agent's Monitor tab, every chart is empty, including token usage and run success rate. What should the engineer do first?** Choose one.

- **a.** Create a diagnostic setting that routes the Foundry resource's metrics to storage
- **b.** Assign the Foundry User role to the project's managed identity on the resource
- **c.** Create a continuous evaluation rule for the agent with an hourly run limit
- **d.** Connect an existing or new Application Insights resource to the project

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A diagnostic setting copies platform metrics and logs elsewhere; the agent dashboard doesn't read from a storage account.
- **b** ❌ The project identity needs this role for evaluation rules, but no role assignment creates the missing telemetry store.
- **c** ❌ Evaluation rules add scores to the dashboard, but they also need a connected Application Insights resource and don't explain the empty charts.
- **d** ✅ The Monitor tab reads its operational and evaluation data from the Application Insights resource connected to the project; without one there's nothing to chart.

**The concept.** The Agent Monitoring Dashboard in Foundry is built on telemetry stored in the Application Insights resource connected to the project.

**Why this is correct.** Foundry lists a connected Application Insights resource as a prerequisite for the Monitor tab: token usage, latency, run success rate and evaluation charts all come from that resource, and retention and billing follow its configuration. Connecting it (Traces > Connect, or Project details > Connected resources) is therefore the first step. Diagnostic settings, role assignments and evaluation rules are later refinements that depend on the same telemetry.

**How to reason it out**

1. Notice that every chart is empty, not just the evaluation ones.
2. Recall where the Monitor tab reads its data from.
3. Connect Application Insights to the project before tuning anything else.

> **Exam tip:** No Application Insights connection, no agent monitoring data.

</details>

📖 Learn this topic: [AI-300 Generative AI Observability in Microsoft Foundry: Monitoring, Latency Metrics, Token Costs and Tracing](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-genai-observability-tracing-latency-token-costs/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 18

*Optimize generative AI systems and model performance*

**A team is building a RAG index over long product manuals in Azure AI Search (Foundry IQ). They will use fixed-size chunks and want the starting point that Microsoft recommends before they tune against their own queries. Which starting configuration should they use?** Choose one.

- **a.** Chunks of about 512 tokens with an overlap of about 128 tokens
- **b.** Chunks of one sentence each with one sentence of overlap between them
- **c.** Chunks of about 512 tokens with no overlap between neighbouring chunks
- **d.** Chunks of about 8,000 tokens to fill the embedding model input limit

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is the documented starting point: 512 tokens (about 2,000 characters) with an initial 25% overlap, then tune for the content.
- **b** ❌ Single sentences carry too little context for most questions and multiply the number of vectors to store and search.
- **c** ❌ Without overlap, sentences that straddle a boundary lose their context; the guidance starts with 25% overlap.
- **d** ❌ The input limit is a ceiling, not a target; one vector for a huge chunk blurs many subtopics together.

**The concept.** Fixed-size chunking starting point

**Why this is correct.** Microsoft recommends starting fixed-size chunking at 512 tokens (roughly 2,000 characters) with an initial 25% overlap, which is 128 tokens. Overlap keeps continuity across chunk boundaries without much duplication. Filling the embedding model limit produces vectors that average many subtopics, and sentence-level chunks lose context. The values are a starting point to tune against representative queries, not a fixed rule.

**How to reason it out**

1. Recognise that the question asks for a starting point, not a final value.
2. Recall the documented default: 512 tokens with 25% overlap.
3. Convert 25% of 512 tokens to 128 tokens.
4. Rule out extremes: model-limit chunks and single sentences.

> **Exam tip:** Start fixed-size chunks at about 512 tokens with 25% overlap, then tune.

</details>

📖 Learn this topic: [AI-300 RAG Optimization: Chunking, Similarity Thresholds, Embeddings, Hybrid Search, Evaluation and A/B Testing](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-rag-optimization-chunking-hybrid-search-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 19

*Optimize generative AI systems and model performance*

**An engineer configures the Text Split skill with textSplitMode set to "pages", maximumPageLength set to 2000 characters and pageOverlapLength set to 1200 to keep more context. The skillset fails validation. The team wants to keep 2,000-character chunks. Which change fixes the skillset?** Choose one.

- **a.** Set maximumPagesToTake to 0 and keep pageOverlapLength at 1200
- **b.** Set textSplitMode to "sentences" and keep pageOverlapLength at 1200
- **c.** Set maximumPageLength to 4000 and keep pageOverlapLength at 1200
- **d.** Set pageOverlapLength to 500 and keep maximumPageLength at 2000

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ maximumPagesToTake only limits how many chunks are kept (0 already means all); it does not relax the overlap rule.
- **b** ❌ Sentence mode makes one-sentence chunks and ignores the page settings, so the 2,000-character chunks are lost.
- **c** ❌ This would pass validation, but it doubles the chunk size, which breaks the requirement to keep 2,000-character chunks.
- **d** ✅ The overlap must be less than half the maximum page length; 500 is under 1,000 and matches the recommended 2000/500 starting values.

**The concept.** Text Split skill overlap limit

**Why this is correct.** For textSplitMode "pages", pageOverlapLength sets how many characters from the end of one chunk repeat at the start of the next, and it must be less than half of maximumPageLength. With 2,000-character chunks the overlap must stay under 1,000, so 500 (the documented starting pair 2000/500) fixes the skillset. Raising the page length would also validate but changes the chunk size the team wants to keep; sentence mode abandons page chunks altogether.

**How to reason it out**

1. Note the requirement: keep 2,000-character chunks.
2. Recall the rule: overlap must be less than half the maximum page length.
3. Half of 2,000 is 1,000, so 1,200 is invalid.
4. Pick the option that lowers the overlap and keeps the page length.

> **Exam tip:** Text Split pageOverlapLength must be under half of maximumPageLength.

</details>

📖 Learn this topic: [AI-300 RAG Optimization: Chunking, Similarity Thresholds, Embeddings, Hybrid Search, Evaluation and A/B Testing](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-rag-optimization-chunking-hybrid-search-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

## Question 20

*Optimize generative AI systems and model performance*

**A support team has 4,000 past chats, each pairing a customer message with the single reply an expert agent wrote. Today the team pastes several example replies into every prompt to get the right tone and structure. It wants the model to answer in that style with shorter prompts. Which customization approach should the team use?** Choose one.

- **a.** Retrieval of the most similar expert replies from an index into each prompt
- **b.** Reinforcement fine-tuning with a grader that scores each generated reply's tone
- **c.** Supervised fine-tuning on each customer message paired with its expert reply
- **d.** Direct preference optimization on each customer message paired with its expert reply

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Retrieval adds the examples to every request at run time, so prompts stay long; it doesn't change the model's default style.
- **b** ❌ RFT fits tasks with many possible good answers that a grader can score reliably; here the team can simply demonstrate the target replies, and tone is hard to grade objectively.
- **c** ✅ The data already demonstrates the desired output for each input, which is exactly the training signal supervised fine-tuning (SFT) learns from, and it moves the style into the weights so the prompt examples can go.
- **d** ❌ DPO needs a preferred and a non-preferred response to the same input; these records hold only one reply each.

**The concept.** Supervised fine-tuning learns from prompts paired with the desired responses.

**Why this is correct.** When you can demonstrate the behaviour with input and ideal-output pairs, SFT is the method that fits. It changes the model's weights, so the style no longer has to be shown in every prompt, which cuts prompt tokens. DPO needs pairs of preferred and rejected responses, RFT needs a grader, and retrieval keeps adding examples to each request.

**How to reason it out**

1. Identify the training signal the data provides: one ideal reply per input.
2. Match it to the method that learns from demonstrations (SFT).
3. Check the constraint: shorter prompts rules out putting examples in each request.

> **Exam tip:** Demonstrations of the right answer call for SFT; preference pairs for DPO; a grader for RFT.

</details>

📖 Learn this topic: [AI-300 Advanced Fine-Tuning in Microsoft Foundry: SFT, DPO, RFT, Synthetic Data and Deployment](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-advanced-fine-tuning-synthetic-data-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)

---

[← Back to the AI-300 study guide](README.md)
