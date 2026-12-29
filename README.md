<div align="center">

# Ananth Sundararajan Sekar

**Full-Stack Developer on the Social Embeddedness team at Arizona State University**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ananthsekar) [![Email Ananth](https://img.shields.io/badge/Email-Gmail-8C1D40?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ananthsundararajansekar@gmail.com) [![GitHub repositories](https://img.shields.io/badge/GitHub-Repositories-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ananthsekar007?tab=repositories)

</div>

At ASU, I work as a forward-deployed engineer with nonprofits and community partners. I visit their offices, learn how staff do their work, and plan and deliver projects with them. Depending on the problem, that can mean systems engineering, cloud infrastructure, networking, or AI.

I also develop **Collaboratory**, a platform by Avviato Inc., where I build Go services, React interfaces, and AI features and deploy them on Kubernetes. My background spans full-stack development, cloud and DevOps engineering, large-scale cloud migrations, and AI engineering. I’m pursuing my MS in Computer Science at ASU, with a focus on distributed systems and ML serving.

[Featured projects](#featured-projects) · [Experience](#experience) · [Tech stack](#tools-i-work-with) · [GitHub activity](#github-activity)

| Product engineering | Cloud migration | Infrastructure automation |
| --- | --- | --- |
| **120,000 requests/day** with **p95 under 50 ms** and **p99 under 100 ms** on Collaboratory by Avviato Inc. | **2,000+ workloads** moved from VMware to AWS with my team at Presidio, cutting annual hosting cost by **53%** | **$20,000/month saved** through Azure FinOps automation at Presidio |

## My work on the Social Embeddedness team

On **Collaboratory**, my work spans Go services, React interfaces, and the CircleCI pipelines that deploy changes to Kubernetes. I co-designed and built an event-driven cache re-warming platform (Go, RabbitMQ, Redis, PostgreSQL) that lifted the visitor cache hit rate from **66–78% to 89–91%** and cut Aurora Serverless v2 capacity by **36%**. I also co-architected the move of **12 production services** from HashiCorp Nomad to Amazon EKS, with Helm charts and HPA and KEDA autoscaling in place of always-on services, and set up Playwright end-to-end tests that cut manual release validation from **20+ hours to 2–3 hours**. Across my ASU projects, I work with PostgreSQL, graph databases, and AI applications.

Part of my role is forward-deployed engineering. I work directly with community partners to understand their day-to-day processes, build a first version, and review it with the people who will use it. One example is a Google Workspace add-on for contact logging. I built and locally tested an initial version with a Node.js backend. The design lets a staff member choose the family associated with a contact and record the interaction from their existing workspace. Getting that right involves sitting down with the partner to verify how staff, families, and contact records relate in their database. Other partner projects include an LLM application that turns caseworker notes into structured summaries and action items backed by exact quotes, saving caseworkers about **5 hours per week**, and a financial reporting pipeline for a university leadership team.

## Featured projects

### Performance AI · Observability for a multi-agent chat system

**AI and backend**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![OpenAI-compatible API](https://img.shields.io/badge/OpenAI-compatible_API-412991?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-344456?style=flat-square) ![FastMCP](https://img.shields.io/badge/FastMCP-344456?style=flat-square) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![HTTPX](https://img.shields.io/badge/HTTPX-375369?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Psycopg](https://img.shields.io/badge/Psycopg-375369?style=flat-square)

**Observability and analytics**<br/>
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white) ![OTLP / gRPC](https://img.shields.io/badge/OTLP_%2F_gRPC-375369?style=flat-square) ![OpenObserve](https://img.shields.io/badge/OpenObserve-265565?style=flat-square) ![Distributed Tracing](https://img.shields.io/badge/Distributed_Tracing-375369?style=flat-square) ![PSI Drift Detection](https://img.shields.io/badge/PSI_Drift_Detection-375369?style=flat-square) ![WebSockets](https://img.shields.io/badge/WebSockets-375369?style=flat-square)

**Frontend and platform**<br/>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-5C47BF?style=flat-square&logo=vite&logoColor=white) ![NGINX](https://img.shields.io/badge/NGINX-19733A?style=flat-square&logo=nginx&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-126BB6?style=flat-square&logo=docker&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-126BB6?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-263C82?style=flat-square&logo=helm&logoColor=white) ![Minikube](https://img.shields.io/badge/Minikube-326CE5?style=flat-square) ![Go](https://img.shields.io/badge/Go-007C91?style=flat-square&logo=go&logoColor=white) ![Bubble Tea](https://img.shields.io/badge/Bubble_Tea-375369?style=flat-square) ![GNU Make](https://img.shields.io/badge/GNU_Make-704562?style=flat-square&logo=gnu&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-3776AB?style=flat-square&logo=pytest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-287A42?style=flat-square&logo=playwright&logoColor=white)

I designed the system architecture and led a team of **20+ members** on this research project with **Professor Hasan Davulcu at Arizona State University**. I owned the end-to-end architecture and implementation across the AI agent workflows, backend services, MCP tool integration, observability and drift analytics, React interfaces, and Kubernetes deployment, while coordinating deliverables across the team.

The prototype lets researchers follow a request across an AI application. For example, a question about an order and its shipment can trigger both a database lookup and a shipment API call. A rule-based orchestrator routes the steps to agents that use tools exposed through MCP. OpenTelemetry traces connect those calls, and an operator dashboard compares recent telemetry with a baseline to surface drift. [Explore the research prototype](https://github.com/performance-ai-poc/poc) · [See the end-to-end demo](https://github.com/performance-ai-poc/poc/tree/main/demo)

### YoDb (AQL) · A typed query layer for heterogeneous RAG

**Retrieval and planning**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-375369?style=flat-square) ![Apache AGE](https://img.shields.io/badge/Apache_AGE-375369?style=flat-square) ![Cypher](https://img.shields.io/badge/Cypher-375369?style=flat-square) ![Typed IR](https://img.shields.io/badge/Typed_IR-375369?style=flat-square) ![Validate-and-Repair](https://img.shields.io/badge/Validate--and--Repair-375369?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-375369?style=flat-square)

**Evaluation**<br/>
![vLLM](https://img.shields.io/badge/vLLM-375369?style=flat-square) ![Yelp Open Dataset](https://img.shields.io/badge/Yelp_Open_Dataset-375369?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-3776AB?style=flat-square&logo=pytest&logoColor=white)

With two teammates in ASU's CSE 598 (Data-Intensive Systems for Machine Learning), I built a read-only query layer for AI agents whose evidence spans relational tables, vector indexes, and graphs in PostgreSQL. The model writes a small JSON plan against a catalog. The plan is validated before anything runs, coded errors go back to the model for repair, and a valid plan compiles to SQL, pgvector, or Cypher. I designed the typed intermediate representation and its validator, and built the validate-and-repair loop and the three compilers.

On 206 held-out questions over a 100,000-review Yelp sample, the typed planner reached an answer-set F1 of **0.925**, against **0.852** for a tool-calling agent and **0.808** for a router. It sent no invalid query to the database, where the tool agent had 25.8% of its statements rejected, and used a third of the tool agent's prompt tokens. The lead over the tool agent is directional, since the confidence intervals overlap. [Explore the engine and benchmark](https://github.com/rohithputha/YoDb)

### SQL Server discovery · Mapping undocumented relationships

**Languages and data**<br/>
![C#](https://img.shields.io/badge/C%23-64328A?style=flat-square) ![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-94373B?style=flat-square) ![T-SQL](https://img.shields.io/badge/T-SQL-375369?style=flat-square) ![Microsoft.Data.SqlClient](https://img.shields.io/badge/Microsoft.Data.SqlClient-375369?style=flat-square)

**Tooling**<br/>
![Mermaid](https://img.shields.io/badge/Mermaid-A63B79?style=flat-square&logo=mermaid&logoColor=white) ![Puppeteer](https://img.shields.io/badge/Puppeteer-287A42?style=flat-square&logo=puppeteer&logoColor=white) ![Chromium](https://img.shields.io/badge/Chromium-375369?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-126BB6?style=flat-square&logo=docker&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-126BB6?style=flat-square&logo=docker&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-34463A?style=flat-square&logo=gnubash&logoColor=white)

I built a read-only .NET tool for engineers taking over an unfamiliar SQL Server database. It extracts declared foreign keys, then looks for undocumented links where an ID column matches another table’s single-column primary key in both name and type. An optional check counts sampled values with no matching parent. The generated diagrams and data dictionaries distinguish declared relationships from inferred ones, so an engineer can decide which links to trust. [Explore the tool and its 24-table Docker demo](https://github.com/ananthsekar007/db-discovery-mssql)

### GPU graph executor · Running neural-network operations on CUDA

**GPU and runtime**<br/>
![CUDA](https://img.shields.io/badge/CUDA-427900?style=flat-square&logo=nvidia&logoColor=white) ![cuBLAS](https://img.shields.io/badge/cuBLAS-427900?style=flat-square&logo=nvidia&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![CUDA Runtime](https://img.shields.io/badge/CUDA_Runtime-375369?style=flat-square) ![Automatic Differentiation](https://img.shields.io/badge/Automatic_Differentiation-375369?style=flat-square) ![GPU Memory Management](https://img.shields.io/badge/GPU_Memory_Management-375369?style=flat-square)

**Build and testing**<br/>
![NVCC](https://img.shields.io/badge/NVCC-427900?style=flat-square&logo=nvidia&logoColor=white) ![GCC / G++](https://img.shields.io/badge/GCC_%2F_G%2B%2B-375369?style=flat-square) ![GNU Make](https://img.shields.io/badge/GNU_Make-704562?style=flat-square&logo=gnu&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-3776AB?style=flat-square&logo=pytest&logoColor=white) ![MNIST](https://img.shields.io/badge/MNIST-375369?style=flat-square)

For an ASU systems course, I extended a Python computation-graph runtime to execute neural-network operations on a GPU. I implemented CUDA kernels for operations including ReLU, reductions, and softmax, and used cuBLAS for matrix multiplication. On the executor side, I implemented shape inference and allocation of GPU buffers for intermediate results, so repeated runs with the same input shapes can reuse those buffers. The course harness exercises the runtime by training logistic regression and a multilayer perceptron on MNIST. [Inspect the CUDA operators](https://github.com/ananthsekar007/GPU-Graph-Executor/blob/main/src/gpu_op.cu) · [Explore the executor](https://github.com/ananthsekar007/GPU-Graph-Executor)

### LLM serving · Measuring the cost of static batching

**ML and inference**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-BA432C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face Transformers](https://img.shields.io/badge/Hugging_Face_Transformers-B58900?style=flat-square) ![GPT-2](https://img.shields.io/badge/GPT-2-375369?style=flat-square) ![vLLM](https://img.shields.io/badge/vLLM-1B6C90?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-427900?style=flat-square&logo=nvidia&logoColor=white) ![NVIDIA A100](https://img.shields.io/badge/NVIDIA_A100-427900?style=flat-square&logo=nvidia&logoColor=white) ![KV Cache](https://img.shields.io/badge/KV_Cache-375369?style=flat-square) ![Static / Continuous Batching](https://img.shields.io/badge/Static_%2F_Continuous_Batching-375369?style=flat-square)

**Benchmarking and analysis**<br/>
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-375369?style=flat-square) ![Bash](https://img.shields.io/badge/Bash-34463A?style=flat-square&logo=gnubash&logoColor=white)

I benchmarked GPT-2 on a single NVIDIA A100 to study how prompt length, KV caching, and batching affect inference. For the serving comparison, I ran the same 50 requests through Hugging Face static batching and vLLM, matching each request’s prompt and output lengths. The benchmark counts useful output tokens separately from extra tokens generated for shorter requests in a static batch. Across three timed runs, vLLM averaged **11,642 useful output tokens/s** versus **769** for static batches of 16 on this workload. [Inspect the benchmark and raw results](https://github.com/ananthsekar007/LLM-Inference-Performance-Engine)

## Experience

**Full-Stack Developer · ASU Social Embeddedness · Current**  
I work on Collaboratory by Avviato Inc. and build software with nonprofits and community partners.

**Cloud Engineer · Presidio**  
I was a delivery lead on an 8-month migration of **2,000+ workloads** from on-premises VMware to AWS, which cut the client's annual hosting cost from $20 million to $9.33 million, and I automated provisioning with Terraform, Jenkins, and Make. I built a rule-based FinOps engine on Azure Functions that finds stale servers and reduced Azure costs by **$20,000 per month**. I replaced always-on Citrix systems with Amazon AppStream 2.0 Multi-Session fleets, cutting compute capacity by **more than 50%**. I also built a retrieval-augmented generation proof of concept that connects Nasuni Edge Appliances to Amazon Bedrock Knowledge Bases, with a React and Node.js interface for document search.

**Full-Stack Developer · GogoSoon**  
I led a four-person team that built an accounting module for HOA Messenger, a platform with **10,000+ daily active users**. We integrated ACH and Stripe payments using React, Node.js, and Spring Boot. On Mileage2Go, I developed a React interface that lets notaries calculate mileage from calendar imports. Alongside delivery, I mentored 8+ developers in test-driven development, CI/CD, and Git workflows.

<a id="tools-i-work-with"></a>

## 🛠️ Tech stack

**Languages and scripting**<br/>
![Go](https://img.shields.io/badge/Go-007C91?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-AD3827?style=flat-square&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-64328A?style=flat-square)
![C](https://img.shields.io/badge/C-325982?style=flat-square&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-375369?style=flat-square)
![Bash](https://img.shields.io/badge/Bash-34463A?style=flat-square&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-1468A0?style=flat-square)

**Web and application development**<br/>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-12617B?style=flat-square&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-161616?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-337A36?style=flat-square&logo=nodedotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-34752E?style=flat-square&logo=springboot&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-AE217C?style=flat-square&logo=graphql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-096984?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5C47BF?style=flat-square&logo=vite&logoColor=white)
![Google Apps Script](https://img.shields.io/badge/Google_Apps_Script-3159A7?style=flat-square&logo=googleappsscript&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-5146BA?style=flat-square&logo=stripe&logoColor=white)

**Databases, search and messaging**<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-286C91?style=flat-square&logo=neo4j&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-94373B?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-236580?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-166341?style=flat-square&logo=mongodb&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-135488?style=flat-square&logo=opensearch&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-375369?style=flat-square)
![Apache AGE](https://img.shields.io/badge/Apache_AGE-375369?style=flat-square)
![Amazon Redshift](https://img.shields.io/badge/Amazon_Redshift-375369?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-375369?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-375369?style=flat-square)

**Containers, infrastructure and delivery**<br/>
![Docker](https://img.shields.io/badge/Docker-126BB6?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Red Hat OpenShift](https://img.shields.io/badge/Red_Hat_OpenShift-B51E35?style=flat-square&logo=redhatopenshift&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7142B5?style=flat-square&logo=terraform&logoColor=white)
![AWS CDK](https://img.shields.io/badge/AWS_CDK-344456?style=flat-square)
![CloudFormation](https://img.shields.io/badge/CloudFormation-963C6A?style=flat-square)
![Bicep](https://img.shields.io/badge/Bicep-006D9D?style=flat-square)
![CircleCI](https://img.shields.io/badge/CircleCI-263238?style=flat-square&logo=circleci&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-99433B?style=flat-square&logo=jenkins&logoColor=white)
![Azure Pipelines](https://img.shields.io/badge/Azure_Pipelines-166AB0?style=flat-square)
![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-9E3A20?style=flat-square&logo=gitlab&logoColor=white)
![Git](https://img.shields.io/badge/Git-BC4932?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-24292F?style=flat-square&logo=github&logoColor=white)
![GNU Make](https://img.shields.io/badge/GNU_Make-704562?style=flat-square&logo=gnu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-F5C842?style=flat-square&logo=linux&logoColor=black)
![VMware vSphere](https://img.shields.io/badge/VMware_vSphere-475A62?style=flat-square&logo=vmware&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-375369?style=flat-square)
![KEDA](https://img.shields.io/badge/KEDA-375369?style=flat-square)
![Argo CD](https://img.shields.io/badge/Argo_CD-375369?style=flat-square)
![HashiCorp Nomad](https://img.shields.io/badge/HashiCorp_Nomad-375369?style=flat-square)
![Consul](https://img.shields.io/badge/Consul-375369?style=flat-square)

**AWS services**<br/>
![AWS](https://img.shields.io/badge/AWS-26384A?style=flat-square)
![EC2](https://img.shields.io/badge/EC2-98570F?style=flat-square)
![EKS](https://img.shields.io/badge/EKS-91511A?style=flat-square)
![S3](https://img.shields.io/badge/S3-487324?style=flat-square)
![CloudFront](https://img.shields.io/badge/CloudFront-7041A8?style=flat-square)
![Lambda](https://img.shields.io/badge/Lambda-A34D11?style=flat-square)
![API Gateway](https://img.shields.io/badge/API_Gateway-953C75?style=flat-square)
![IAM](https://img.shields.io/badge/IAM-9F303B?style=flat-square)
![SQS](https://img.shields.io/badge/SQS-933567?style=flat-square)
![Route 53](https://img.shields.io/badge/Route_53-6343A2?style=flat-square)
![Cognito](https://img.shields.io/badge/Cognito-9E3142?style=flat-square)
![AppStream 2.0](https://img.shields.io/badge/AppStream_2.0-1B705D?style=flat-square)
![DataSync](https://img.shields.io/badge/DataSync-407737?style=flat-square)
![AWS MGN](https://img.shields.io/badge/AWS_MGN-406D52?style=flat-square)
![Direct Connect](https://img.shields.io/badge/Direct_Connect-614298?style=flat-square)
![Amazon FSx](https://img.shields.io/badge/Amazon_FSx-467624?style=flat-square)
![Aurora Serverless v2](https://img.shields.io/badge/Aurora_Serverless_v2-375369?style=flat-square)
![ElastiCache](https://img.shields.io/badge/ElastiCache-375369?style=flat-square)
![ECR](https://img.shields.io/badge/ECR-375369?style=flat-square)
![CloudWatch](https://img.shields.io/badge/CloudWatch-375369?style=flat-square)
![Parameter Store](https://img.shields.io/badge/Parameter_Store-375369?style=flat-square)

**Azure services**<br/>
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078B5?style=flat-square)
![Virtual Machines](https://img.shields.io/badge/Virtual_Machines-1B689E?style=flat-square)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-00758E?style=flat-square)
![Azure Automation](https://img.shields.io/badge/Azure_Automation-315BA1?style=flat-square)
![API Management](https://img.shields.io/badge/API_Management-7C467F?style=flat-square)
![Virtual Networks](https://img.shields.io/badge/Virtual_Networks-176F83?style=flat-square)
![Private Endpoints](https://img.shields.io/badge/Private_Endpoints-3B6397?style=flat-square)
![Azure Policy](https://img.shields.io/badge/Azure_Policy-375A9E?style=flat-square)

**AI, ML and data tools**<br/>
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-265565?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-93553D?style=flat-square&logo=claude&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-BA432C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-1B6C90?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-A24C19?style=flat-square&logo=jupyter&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-3462A4?style=flat-square&logo=googlecloud&logoColor=white)
![Kubeflow](https://img.shields.io/badge/Kubeflow-3266B4?style=flat-square&logo=kubeflow&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-375369?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-375369?style=flat-square)

**Testing and operations**<br/>
![Cypress](https://img.shields.io/badge/Cypress-1D5147?style=flat-square&logo=cypress&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-2E7537?style=flat-square&logo=selenium&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-244C90?style=flat-square&logo=trivy&logoColor=white)
![Okta](https://img.shields.io/badge/Okta-2449A5?style=flat-square&logo=okta&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-A54D0D?style=flat-square&logo=cloudflare&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-375369?style=flat-square)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-375369?style=flat-square)

## Teaching and technical interests

I’ve taught Spring Boot to more than 20 learners, coached developers on test-driven development, and given guest lectures on cloud engineering and DevOps at Mailam Engineering College and St. Joseph's College of Engineering. My graduate interests include distributed systems, databases, and ML serving. I’m especially interested in how a design decision shows up in measurements, whether that’s a change in tail latency, GPU throughput, or the monthly cloud bill.

**Certifications** · Red Hat Certified OpenShift Administrator (Jul 2024 – Jul 2027) · Microsoft Certified: Azure Administrator Associate (Jan 2024 – Jan 2025)

## GitHub activity

<p align="center">
<a href="https://github.com/ananthsekar007?tab=overview">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ananthsekar007&amp;theme=github_dark" width="98%" alt="Ananth’s GitHub contribution activity" /><br />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ananthsekar007&amp;theme=github_dark" width="48%" alt="Ananth’s public GitHub statistics" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ananthsekar007&amp;theme=github_dark" width="48%" alt="Top languages by number of public repositories" />
</a>
</p>

[View my contributions on GitHub](https://github.com/ananthsekar007?tab=overview)
