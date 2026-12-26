# AI-300 Study Guide: Microsoft Certified: Machine Learning Operations Engineer Associate

A free, open study guide for the **Microsoft Certified: Machine Learning Operations Engineer Associate (AI-300)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Design and implement an MLOps infrastructure](#domain-1-design-and-implement-an-mlops-infrastructure)
  - [Domain 2: Implement machine learning model lifecycle and operations](#domain-2-implement-machine-learning-model-lifecycle-and-operations)
  - [Domain 3: Design and implement a GenAIOps infrastructure](#domain-3-design-and-implement-a-genaiops-infrastructure)
  - [Domain 4: Implement generative AI quality assurance and observability](#domain-4-implement-generative-ai-quality-assurance-and-observability)
  - [Domain 5: Optimize generative AI systems and model performance](#domain-5-optimize-generative-ai-systems-and-model-performance)
- [How to study for AI-300](#how-to-study-for-ai-300)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | AI-300 |
| Level | Associate |
| Questions | 40–60 |
| Time limit | 120 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $165 (US; varies by country) |
| Valid for | 1 year (free renewal) |

Exam details change. Always confirm them in the official [Study guide for Exam AI-300: Operationalizing Machine Learning and Generative AI Solutions (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-300) from Microsoft.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Design and implement an MLOps infrastructure](#domain-1-design-and-implement-an-mlops-infrastructure) | 18% | 3 |
| 2 | [Implement machine learning model lifecycle and operations](#domain-2-implement-machine-learning-model-lifecycle-and-operations) | 28% | 4 |
| 3 | [Design and implement a GenAIOps infrastructure](#domain-3-design-and-implement-a-genaiops-infrastructure) | 24% | 3 |
| 4 | [Implement generative AI quality assurance and observability](#domain-4-implement-generative-ai-quality-assurance-and-observability) | 15% | 2 |
| 5 | [Optimize generative AI systems and model performance](#domain-5-optimize-generative-ai-systems-and-model-performance) | 15% | 2 |

That is 5 domains and 14 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Design and implement an MLOps infrastructure

**Weight: 18%.** Azure Machine Learning workspaces, datastores, compute, environments, components and registries, workspace security, and infrastructure as code with Bicep, Azure CLI and GitHub Actions.

- [ ] **Create and manage resources in a Machine Learning workspace**
  <br>Create and manage a workspace; Create and manage datastores; Create and manage compute targets; Configure identity and access management for workspaces.
  - 📖 Lesson: [AI-300 Azure Machine Learning Workspaces, Datastores, Compute and Access](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-machine-learning-workspace-datastores-compute/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: A new workspace gets storage, a key vault and Application Insights at once; its container registry may not exist until the first custom image is built.
  - Must know: Default storage must be standard, without hierarchical namespace; premium and ADLS Gen2 accounts join later as datastores.
- [ ] **Create and manage assets in a Machine Learning workspace**
  <br>Create and manage data assets; Create and manage environments; Create and manage components; Share assets across workspaces by using registries.
  - 📖 Lesson: [AI-300 Azure Machine Learning Assets: Data Assets, Environments, Components and Registries](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-data-assets-environments-components-registries/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: One file: uri_file. One folder: uri_folder. Tabular data with read steps, automated ML, or files across several locations: mltable, defined by a file named exactly MLTable in the folder you register.
  - Must know: A data asset version is a pointer: its path never changes, but the files behind it can. Write each load to a new dated folder and never overwrite data a version points to.
- [ ] **Implement IaC for Machine Learning**
  <br>Configure GitHub integration with Machine Learning to enable secure access; Deploy Machine Learning workspaces and resources by using Bicep and; Azure CLI; Automate resource provisioning by using GitHub Actions workflows; Restrict network access to Machine Learning workspaces; Manage source control for machine learning projects by using Git.
  - 📖 Lesson: [AI-300 Infrastructure as Code for Azure Machine Learning: Bicep, Azure CLI, GitHub Actions and Network Isolation](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-mlops-infrastructure-as-code-github-actions/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: OpenID Connect lets a workflow sign in with no stored credential: a federated credential on an app registration or user-assigned managed identity, azure/login with client, tenant and subscription IDs, and id-token: write (plus contents: read when a permissions block is set).
  - Must know: A federated credential matches one exact subject. A job with an environment presents the environment subject; a pull request presents pull_request. Add a credential per subject; a mismatch gives AADSTS70021.

### Domain 2: Implement machine learning model lifecycle and operations

**Weight: 28%.** Training with MLflow tracking, automated ML, sweeps and pipelines, registering and versioning models, deploying online and batch endpoints with safe rollout, and monitoring drift and retraining.

- [ ] **Orchestrate model training**
  <br>Configure experiment tracking with MLflow; Use automated machine learning to explore optimal models; Use notebooks for experimentation and exploration; Automate hyperparameter tuning; Run model training scripts; Manage distributed training for large and deep learning models; Implement training pipelines; Compare model performance across jobs.
  - 📖 Lesson: [AI-300 Model Training in Azure Machine Learning: MLflow Tracking, AutoML, Sweeps, Distributed Training and Pipelines](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-training-mlflow-automl-sweeps-pipelines/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: On Azure compute (studio notebooks, compute instances, jobs) MLflow already points at the workspace; elsewhere install azureml-mlflow and set the tracking URI to the workspace's mlflow_tracking_uri.
  - Must know: Inside a job the job is the run: the experiment comes from experiment_name in the job definition, and the script only calls the logging functions.
- [ ] **Implement model registration and versioning**
  <br>Package a feature retrieval specification with the model artifact; Register an MLflow model; Evaluate a model by using responsible AI principles; Manage model lifecycle, including archiving models.
  - 📖 Lesson: [AI-300 Model Registration and Versioning in Azure Machine Learning: MLflow Models, Feature Retrieval Specs, Responsible AI and Archiving](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-model-registration-versioning/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Register from the job to keep lineage: runs:// (= azureml://jobs//outputs/artifacts/paths/) for MLflow-logged models, azureml://jobs//outputs/ for named outputs. models:/ and azureml:: point at models already registered.
  - Must know: Registering under an existing name creates the next version number; nothing is overwritten.
- [ ] **Deploy machine learning models for production environments**
  <br>Deploy models as real-time or batch endpoints with managed inference options; Test and troubleshoot model endpoints; Implement progressive rollout and safe rollback strategies.
  - 📖 Lesson: [AI-300 Deploying Models to Production in Azure Machine Learning: Online and Batch Endpoints, Troubleshooting and Safe Rollout](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-online-batch-endpoints-safe-rollout/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Caller waits on one payload: online endpoint. Many files, nobody waiting: batch endpoint. Several existing pipeline steps behind one endpoint: a pipeline component deployment on a batch endpoint.
  - Must know: Managed online endpoints run on Azure-managed compute; Kubernetes online endpoints run on your AKS or Arc-enabled cluster. Mirrored traffic and aad_token scoring are managed-only.
- [ ] **Monitor and maintain machine learning models in production**
  <br>Detect and analyze data drift; Monitor performance metrics of models deployed to production; Configure retraining or alert triggers when thresholds are exceeded.
  - 📖 Lesson: [AI-300 Model Monitoring in Azure Machine Learning: Data Drift, Data Collection, Endpoint Metrics, Alerts and Retraining Triggers](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-azure-ml-model-monitoring-drift-retraining/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Inputs changing shape is data drift, outputs changing shape is prediction drift, broken values are data quality, and correctness needs the model performance signal with ground truth.
  - Must know: The out-of-box monitor tracks data drift, prediction drift and data quality against recent past production data and emails its creator; it works only for online deployments with data collection.

### Domain 3: Design and implement a GenAIOps infrastructure

**Weight: 24%.** Foundry resources and projects, identity and private networking, Bicep deployments, choosing and deploying foundation models (serverless, managed compute, provisioned throughput) and prompt versioning in Git.

- [ ] **Implement Foundry environments and platform configuration**
  <br>Create and configure Foundry resources and project environments; Configure identity and access management with managed identities and role-based access control (RBAC); Implement network security and private networking configurations; Deploy infrastructure using Bicep templates and Azure CLI.
  - 📖 Lesson: [AI-300 Microsoft Foundry Environments: Resources, Projects, RBAC, Keyless Auth, Private Networking and Bicep](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-resources-projects-rbac-private-networking/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Share at the Foundry resource (deployments, networking, connections, keys); isolate at the project (agents, files, evaluations). OpenAI Batch, fine-tuning and stored completions run only in the default project; APIs such as Translator only on the resource endpoint.
  - Must know: A resource that holds projects needs kind AIServices, a globally unique custom subdomain, a managed identity and allowProjectManagement; projects are Microsoft.CognitiveServices/accounts/projects children.
- [ ] **Deploy and manage foundation models for production workloads**
  <br>Deploy foundation models by using serverless API endpoints and managed compute options; Select appropriate models for specific use cases; Implement model versioning and production deployment strategies; Configure provisioned throughput units for high-volume workloads.
  - 📖 Lesson: [AI-300 Foundry Model Deployment: Serverless API, Managed Compute, Model Versioning and Provisioned Throughput](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-model-deployment-provisioned-throughput/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Serverless API is Microsoft's preferred option (per-token or PTU billing, built-in content filters); managed compute runs open-weight and custom models on Microsoft-run GPUs, bills per accelerator hour and has no content filtering, so call Azure AI Content Safety yourself.
  - Must know: Managed compute scales by model instances, keeps data in the US or EU zone with DataZoneManagedCompute (zone from the account region), and uses its own quota per accelerator family and scope, separate from VM quota and PTU quota.
- [ ] **Implement prompt versioning and management with source control**
  <br>Design and develop prompts; Create prompt variants and compare performance across different prompts; Implement version control for prompts by using Git repositories.
  - 📖 Lesson: [AI-300 Prompt Engineering, Variants and Versioning: Foundry Agent Versions, Evaluation Comparison and Git](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-prompt-engineering-versioning-git/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Clear syntax (--- separators, uppercase headings, Markdown or XML), task breakdown, an explicit output structure and tables for reference data are separate fixes for separate symptoms.
  - Must know: Few-shot examples go after the system message as user/assistant pairs; recency bias means order matters, so interleave labels, repeat key instructions at the end and prime the output.

### Domain 4: Implement generative AI quality assurance and observability

**Weight: 15%.** Evaluating generative AI apps and agents with quality, risk and safety metrics and automated evaluation workflows, plus monitoring, cost tracking, logging and tracing in production.

- [ ] **Configure evaluation and validation for generative AI applications and agents**
  <br>Create test datasets and data mapping for comprehensive model evaluation; Implement AI quality metrics, including groundedness, relevance, coherence, and fluency; Configure risk and safety evaluations for harmful content detection; Set up automated evaluation workflows by using built-in and custom evaluation metrics.
  - 📖 Lesson: [AI-300 Generative AI Evaluation in Microsoft Foundry: Test Datasets, Quality and Safety Metrics, Custom Evaluators and CI](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-foundry-genai-evaluation-quality-safety-metrics/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Synthetic Simple QnA (grounded with a reference file) builds a pre-launch single-turn test set; simulation seeds feed multi-turn simulation; production traces capture real user behaviour. Review a small batch first, and regenerate and version when instructions change.
  - Must know: Stored responses are scored from a dataset; reference an uploaded, versioned dataset by ID for CI, and use inline file_content for quick small tests. Target runs generate new answers, and an agent target without a version follows the latest version.
- [ ] **Implement observability for generative AI applications and agents**
  <br>Examine continuous monitoring in Foundry; Monitor performance metrics, including latency, throughput, and response times; Track and optimize cost metrics, including token consumption and resource usage; Configure detailed logging, tracing, and debugging capabilities for production troubleshooting.
  - 📖 Lesson: [AI-300 Generative AI Observability in Microsoft Foundry: Monitoring, Latency Metrics, Token Costs and Tracing](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-genai-observability-tracing-latency-token-costs/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: The Monitor tab, Traces page and Insights all read the Application Insights resource connected to the Foundry project; connect it first, and set retention there.
  - Must know: Continuous evaluation scores Foundry agent responses as they complete; external agents use scheduled trace evaluation targeting their otel_agent_id.

### Domain 5: Optimize generative AI systems and model performance

**Weight: 15%.** Tuning retrieval-augmented generation (chunking, thresholds, embeddings, hybrid search, A/B tests) and advanced fine-tuning with synthetic data through to production.

- [ ] **Optimize retrieval-augmented generation (RAG) performance and accuracy**
  <br>Optimize retrieval performance by tuning similarity thresholds, chunk sizes, and retrieval strategies; Select and fine-tune embedding models for domain-specific use cases and accuracy improvements; Implement and optimize hybrid search approaches combining semantic and keyword-based retrieval; Evaluate and improve RAG system performance by using relevance metrics and A/B testing frameworks.
  - 📖 Lesson: [AI-300 RAG Optimization: Chunking, Similarity Thresholds, Embeddings, Hybrid Search, Evaluation and A/B Testing](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-rag-optimization-chunking-hybrid-search-evaluation/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Start fixed-size chunks at about 512 tokens with 25% overlap; in the Text Split skill pageOverlapLength must be under half of maximumPageLength, and maximumPagesToTake should stay 0 (all chunks).
  - Must know: Fix chunk-content problems at the chunk: overlap for clauses cut in half, the document title for mid-document chunks, Content Understanding semantic chunking for sections that span pages.
- [ ] **Implement advanced fine-tuning and model customization**
  <br>Design and implement advanced fine-tuning methods; Create and manage synthetic data for fine-tuning; Monitor and optimize fine-tuned model performance; Manage a fine-tuned model from development through production deployment.
  - 📖 Lesson: [AI-300 Advanced Fine-Tuning in Microsoft Foundry: SFT, DPO, RFT, Synthetic Data and Deployment](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/ai-300-advanced-fine-tuning-synthetic-data-deployment/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
  - Must know: Demonstrations mean SFT, chosen-versus-rejected pairs mean DPO, and responses a grader can reliably score mean RFT.
  - Must know: Fine-tuning moves style, structure and tool use into the weights; current facts still come from retrieval, and app-level safety controls stay.

## How to study for AI-300

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [AI-300 revision notes](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide), free with an account.
2. **Practice straight after reading.** Answer [AI-300 practice questions](https://www.savemycert.com/practice/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [AI-300 mock exam](https://www.savemycert.com/mocks/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [AI-300 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked AI-300 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Study guide for Exam AI-300: Operationalizing Machine Learning and Generative AI Solutions (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-300): the official source (Microsoft)
- [AI-300 certification overview](https://www.savemycert.com/certifications/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide)
- [AI-300 revision notes](https://www.savemycert.com/revision/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide): every lesson, free with an account
- [AI-300 practice questions](https://www.savemycert.com/practice/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide): with an explanation on every option
- [AI-300 mock exams](https://www.savemycert.com/mocks/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [AI-300 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-machine-learning-operations-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=ai-300-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft. Microsoft Certified: Machine Learning Operations Engineer Associate and AI-300 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
