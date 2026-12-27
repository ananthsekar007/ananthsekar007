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
| **120,000 requests/day** with **p99 under 50 ms** on Collaboratory by Avviato Inc. | **2,000+ workloads** moved from VMware to AWS with my team at Presidio | **$20,000/month saved** through AWS and Azure automation at Presidio |

## My work on the Social Embeddedness team

On **Collaboratory**, my work spans Go services, React interfaces, and the CircleCI pipelines that deploy changes to Kubernetes. Across my ASU projects, I work with PostgreSQL, graph databases, and AI applications.

Part of my role is forward-deployed engineering. I work directly with community partners to understand their day-to-day processes, build a first version, and review it with the people who will use it. One example is a Google Workspace add-on for contact logging. I built and locally tested an initial version with a Node.js backend. The design lets a staff member choose the family associated with a contact and record the interaction from their existing workspace. Getting that right involves sitting down with the partner to verify how staff, families, and contact records relate in their database.

## Featured projects

### Deploying a multi-service AI chat application

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![NGINX](https://img.shields.io/badge/NGINX-19733A?style=flat-square&logo=nginx&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-263C82?style=flat-square&logo=helm&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

*Team proof of concept*

I built the customer chat UI and connected it to the backend through an NGINX proxy. I also contributed Helm deployment and ingress configuration, plus Make targets for rolling out PostgreSQL and inspecting logs. One change shows the work across layers, from the browser request to the service address inside Minikube. [Review my implementation](https://github.com/performance-ai-poc/poc/commit/97daff2024a433304cdb4916f516a316277cce44) · [Explore the repository](https://github.com/performance-ai-poc/poc)

### Documenting an unfamiliar SQL Server database

![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-94373B?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-126BB6?style=flat-square&logo=docker&logoColor=white)

When a database has no declared foreign key between two related tables, a schema export can miss an important part of how an application works. This read-only .NET tool extracts the schema, infers candidate relationships, and generates an entity-relationship diagram and per-table data dictionaries. The repository includes a Dockerized SQL Server demo with 24 seeded tables so you can inspect the output yourself. [Explore the SQL Server discovery tool](https://github.com/ananthsekar007/db-discovery-mssql)

### Implementing a GPU graph executor

![CUDA](https://img.shields.io/badge/CUDA-427900?style=flat-square&logo=nvidia&logoColor=white) ![cuBLAS](https://img.shields.io/badge/cuBLAS-427900?style=flat-square&logo=nvidia&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

*ASU coursework*

Working from a course-provided runtime and test suite, I implemented GPU operators including ReLU, broadcasting, and reduction, integrated matrix multiplication through cuBLAS, and worked on executor memory planning. My commit history includes fixes for transposed matrix shapes and allocation for computed graph nodes. [Inspect the CUDA implementation](https://github.com/ananthsekar007/GPU-Graph-Executor/blob/main/src/gpu_op.cu) · [Explore the repository](https://github.com/ananthsekar007/GPU-Graph-Executor)

### Measuring LLM serving performance

![PyTorch](https://img.shields.io/badge/PyTorch-BA432C?style=flat-square&logo=pytorch&logoColor=white) ![vLLM](https://img.shields.io/badge/vLLM-1B6C90?style=flat-square) ![NVIDIA A100](https://img.shields.io/badge/NVIDIA_A100-427900?style=flat-square&logo=nvidia&logoColor=white)

For an ASU systems course, I benchmarked GPT-2 inference on an NVIDIA A100. I compared KV caching, batch sizes, and serving engines while controlling prompt and output lengths. On the same 50-request workload, vLLM averaged **11,642 output tokens/s**, compared with **769 output tokens/s** for Hugging Face static batching at batch size 16. The repository includes the workload, timing scripts, and per-run results. [Explore the LLM serving benchmarks](https://github.com/ananthsekar007/LLM-Inference-Performance-Engine)

## Experience

**Full-Stack Developer · ASU Social Embeddedness · Current**  
I work on Collaboratory by Avviato Inc. and build software with nonprofits and community partners.

**Cloud Engineer · Presidio**  
I helped migrate **2,000+ workloads** from on-premises VMware to AWS, automating provisioning with Terraform, Jenkins, and Python. I built serverless automation that reduced AWS and Azure costs by **$20,000 per month** and deployed an Amazon AppStream 2.0 environment for **10,000+ users**. I also worked on retrieval-augmented generation with Nasuni Edge Storage and Amazon Bedrock, using React and Node.js to bring document search into a web application.

**Full-Stack Developer · GogoSoon**  
I led a four-person team that built an accounting module for HOA Messenger, a platform serving **10,000+ users**. We integrated ACH and Stripe payments using React, Node.js, and Spring Boot. On Mileage2Go, I developed a React interface that lets notaries calculate mileage from calendar imports. Alongside delivery, I mentored developers in test-driven development, CI/CD, and Git workflows.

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

**Databases and search**<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-286C91?style=flat-square&logo=neo4j&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-94373B?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-236580?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-166341?style=flat-square&logo=mongodb&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-135488?style=flat-square&logo=opensearch&logoColor=white)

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

**Testing and operations**<br/>
![Cypress](https://img.shields.io/badge/Cypress-1D5147?style=flat-square&logo=cypress&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-2E7537?style=flat-square&logo=selenium&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-244C90?style=flat-square&logo=trivy&logoColor=white)
![Okta](https://img.shields.io/badge/Okta-2449A5?style=flat-square&logo=okta&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-A54D0D?style=flat-square&logo=cloudflare&logoColor=white)

## Teaching and technical interests

I’ve taught Spring Boot to more than 20 learners, coached developers on test-driven development, and given guest lectures on cloud engineering and DevOps. My graduate interests include distributed systems, databases, and ML serving. I’m especially interested in how a design decision shows up in measurements, whether that’s a change in tail latency, GPU throughput, or the monthly cloud bill.

**Certifications** · Microsoft Certified Azure Administrator Associate · Red Hat Certified OpenShift Administrator

## GitHub activity

<p align="center">
<a href="https://github.com/ananthsekar007?tab=overview">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ananthsekar007&amp;theme=github_dark" width="98%" alt="Ananth’s GitHub contribution activity" /><br />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ananthsekar007&amp;theme=github_dark" width="48%" alt="Ananth’s public GitHub statistics" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ananthsekar007&amp;theme=github_dark" width="48%" alt="Top languages by number of public repositories" />
</a>
</p>

[View my contributions on GitHub](https://github.com/ananthsekar007?tab=overview)
