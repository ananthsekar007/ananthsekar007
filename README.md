<div align="center">

# Ananth Sundararajan Sekar

**Full-Stack Developer on the Social Embeddedness team at Arizona State University**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ananthsekar) [![Email Ananth](https://img.shields.io/badge/Email-ASU-8C1D40?style=for-the-badge&logo=gmail&logoColor=white)](mailto:asunda45@asu.edu) [![GitHub repositories](https://img.shields.io/badge/GitHub-Repositories-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ananthsekar007?tab=repositories)

</div>

At ASU, I work as a forward-deployed engineer with nonprofits and community partners. I visit their offices, learn how staff do their work, and plan and deliver projects with them. Depending on the problem, that can mean systems engineering, cloud infrastructure, networking, or AI.

I also develop Collaboratory, a platform by Avviato Inc., where I build Go services, React interfaces, and AI features and deploy them on Kubernetes. My background spans full-stack development, cloud and DevOps engineering, large-scale cloud migrations, and AI engineering. I’m pursuing my MS in Computer Science at ASU, with a focus on distributed systems and ML serving.

[Featured projects](#featured-projects) · [Experience](#experience) · [Tech stack](#tools-i-work-with) · [GitHub activity](#github-activity)

| Product engineering | Cloud migration | Infrastructure automation |
| --- | --- | --- |
| **120,000 requests/day** with **p99 under 50 ms** on Collaboratory by Avviato Inc. | **2,000+ workloads** moved from VMware to AWS with my team at Presidio | **$20,000/month saved** through AWS and Azure automation at Presidio |

## My work on the Social Embeddedness team

On **Collaboratory**, my work spans Go services, React interfaces, and the CircleCI pipelines that deploy changes to Kubernetes. Across my ASU projects, I work with PostgreSQL, graph databases, and AI applications.

Part of my role is forward-deployed engineering. I work directly with community partners to understand their day-to-day processes, build a first version, and review it with the people who will use it. One example is a Google Workspace add-on for contact logging. I built and locally tested an initial version with a Node.js backend. The design lets a staff member choose the family associated with a contact and record the interaction from their existing workspace. Getting that right involves sitting down with the partner to verify how staff, families, and contact records relate in their database.

## Featured projects

### Deploying a multi-service AI chat application

`React` · `NGINX` · `Helm` · `Kubernetes` · Team proof of concept

I built the customer chat UI and connected it to the backend through an NGINX proxy. I also contributed Helm deployment and ingress configuration, plus Make targets for rolling out PostgreSQL and inspecting logs. One change shows the work across layers, from the browser request to the service address inside Minikube. [Review my implementation](https://github.com/performance-ai-poc/poc/commit/97daff2024a433304cdb4916f516a316277cce44) · [Explore the repository](https://github.com/performance-ai-poc/poc)

### Documenting an unfamiliar SQL Server database

`.NET 8` · `SQL Server` · `Docker`

When a database has no declared foreign key between two related tables, a schema export can miss an important part of how an application works. This read-only .NET tool extracts the schema, infers candidate relationships, and generates an entity-relationship diagram and per-table data dictionaries. The repository includes a Dockerized SQL Server demo with 24 seeded tables so you can inspect the output yourself. [Explore the SQL Server discovery tool](https://github.com/ananthsekar007/db-discovery-mssql)

### Implementing a GPU graph executor

`CUDA` · `cuBLAS` · `Python` · ASU coursework

Working from a course-provided runtime and test suite, I implemented GPU operators including ReLU, broadcasting, and reduction, integrated matrix multiplication through cuBLAS, and worked on executor memory planning. My commit history includes fixes for transposed matrix shapes and allocation for computed graph nodes. [Inspect the CUDA implementation](https://github.com/ananthsekar007/GPU-Graph-Executor/blob/main/src/gpu_op.cu) · [Explore the repository](https://github.com/ananthsekar007/GPU-Graph-Executor)

### Measuring LLM serving performance

`PyTorch` · `vLLM` · `NVIDIA A100`

For an ASU systems course, I benchmarked GPT-2 inference on an NVIDIA A100. I compared KV caching, batch sizes, and serving engines while controlling prompt and output lengths. On the same 50-request workload, vLLM averaged **11,642 output tokens/s**, compared with **769 output tokens/s** for Hugging Face static batching at batch size 16. The repository includes the workload, timing scripts, and per-run results. [Explore the LLM serving benchmarks](https://github.com/ananthsekar007/LLM-Inference-Performance-Engine)

## Experience

**Full-Stack Developer · ASU Social Embeddedness · Current**  
I work on Collaboratory by Avviato Inc. and build software with nonprofits and community partners.

**Cloud Engineer · Presidio**  
I helped migrate **2,000+ workloads** from on-premises VMware to AWS, automating provisioning with Terraform, Jenkins, and Python. I built serverless automation that reduced AWS and Azure costs by **$20,000 per month** and deployed an Amazon AppStream 2.0 environment for **10,000+ users**. I also worked on retrieval-augmented generation with Nasuni Edge Storage and Amazon Bedrock, using React and Node.js to bring document search into a web application.

**Full-Stack Developer · GogoSoon**  
I led a four-person team that built an accounting module for HOA Messenger, a platform serving **10,000+ users**. We integrated ACH and Stripe payments using React, Node.js, and Spring Boot. On Mileage2Go, I developed a React interface that lets notaries calculate mileage from calendar imports. Alongside delivery, I mentored developers in test-driven development, CI/CD, and Git workflows.

## Tools I work with

### Languages and scripting

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/go/go-original.svg" alt="" width="22" height="22" />&nbsp;Go &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/typescript/typescript-original.svg" alt="" width="22" height="22" />&nbsp;TypeScript &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/javascript/javascript-original.svg" alt="" width="22" height="22" />&nbsp;JavaScript &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/python/python-original.svg" alt="" width="22" height="22" />&nbsp;Python &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/java/java-original.svg" alt="" width="22" height="22" />&nbsp;Java &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/csharp/csharp-original.svg" alt="" width="22" height="22" />&nbsp;C# &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/c/c-original.svg" alt="" width="22" height="22" />&nbsp;C &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/sqldeveloper/sqldeveloper-original.svg" alt="" width="22" height="22" />&nbsp;SQL &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/bash/bash-original.svg" alt="" width="22" height="22" />&nbsp;Bash &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/powershell/powershell-original.svg" alt="" width="22" height="22" />&nbsp;PowerShell

### Web and application development

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/react/react-original.svg" alt="" width="22" height="22" />&nbsp;React &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/reactnative/reactnative-original.svg" alt="" width="22" height="22" />&nbsp;React&nbsp;Native &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/nextjs/nextjs-original.svg" alt="" width="22" height="22" />&nbsp;Next.js &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/nodejs/nodejs-original.svg" alt="" width="22" height="22" />&nbsp;Node.js &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/spring/spring-original.svg" alt="" width="22" height="22" />&nbsp;Spring&nbsp;Boot &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/dotnetcore/dotnetcore-original.svg" alt="" width="22" height="22" />&nbsp;.NET &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/graphql/graphql-plain.svg" alt="" width="22" height="22" />&nbsp;GraphQL &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/tailwindcss/tailwindcss-original.svg" alt="" width="22" height="22" />&nbsp;Tailwind&nbsp;CSS &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/vite/vite-original.svg" alt="" width="22" height="22" />&nbsp;Vite &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/googleappscript/googleappscript-original.svg" alt="" width="22" height="22" />&nbsp;Google&nbsp;Apps&nbsp;Script &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/stripe.svg" alt="" width="22" height="22" />&nbsp;Stripe

### Databases and search

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/postgresql/postgresql-original.svg" alt="" width="22" height="22" />&nbsp;PostgreSQL &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/neo4j/neo4j-original.svg" alt="" width="22" height="22" />&nbsp;Neo4j &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/microsoftsqlserver/microsoftsqlserver-original.svg" alt="" width="22" height="22" />&nbsp;SQL&nbsp;Server &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/mysql/mysql-original.svg" alt="" width="22" height="22" />&nbsp;MySQL &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/mongodb/mongodb-original.svg" alt="" width="22" height="22" />&nbsp;MongoDB &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/opensearch-icon.svg" alt="" width="22" height="22" />&nbsp;OpenSearch

### Containers, infrastructure and delivery

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/docker/docker-original.svg" alt="" width="22" height="22" />&nbsp;Docker &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/kubernetes/kubernetes-original.svg" alt="" width="22" height="22" />&nbsp;Kubernetes &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/openshift.svg" alt="" width="22" height="22" />&nbsp;Red&nbsp;Hat&nbsp;OpenShift &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/terraform/terraform-original.svg" alt="" width="22" height="22" />&nbsp;Terraform &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/amazonwebservices/amazonwebservices-original.svg" alt="" width="22" height="22" />&nbsp;AWS&nbsp;CDK &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-cloudformation.svg" alt="" width="22" height="22" />&nbsp;CloudFormation &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;Bicep &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/circleci/circleci-plain.svg" alt="" width="22" height="22" />&nbsp;CircleCI &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/jenkins/jenkins-original.svg" alt="" width="22" height="22" />&nbsp;Jenkins &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azuredevops/azuredevops-original.svg" alt="" width="22" height="22" />&nbsp;Azure&nbsp;Pipelines &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/gitlab/gitlab-original.svg" alt="" width="22" height="22" />&nbsp;GitLab&nbsp;CI/CD &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/git/git-original.svg" alt="" width="22" height="22" />&nbsp;Git &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/github/github-original.svg" alt="" width="22" height="22" />&nbsp;GitHub &nbsp;·&nbsp; <img src="https://img.shields.io/badge/GNU-Make-77448A?logo=gnu" alt="GNU Make" height="20" /> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/linux/linux-original.svg" alt="" width="22" height="22" />&nbsp;Linux &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/vsphere/vsphere-original.svg" alt="" width="22" height="22" />&nbsp;VMware&nbsp;vSphere

### AWS services

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/amazonwebservices/amazonwebservices-original.svg" alt="" width="22" height="22" />&nbsp;AWS &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-ec2.svg" alt="" width="22" height="22" />&nbsp;EC2 &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-eks.svg" alt="" width="22" height="22" />&nbsp;EKS &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-s3.svg" alt="" width="22" height="22" />&nbsp;S3 &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-cloudfront.svg" alt="" width="22" height="22" />&nbsp;CloudFront &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-lambda.svg" alt="" width="22" height="22" />&nbsp;Lambda &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-api-gateway.svg" alt="" width="22" height="22" />&nbsp;API&nbsp;Gateway &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-iam.svg" alt="" width="22" height="22" />&nbsp;IAM &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-sqs.svg" alt="" width="22" height="22" />&nbsp;SQS &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-route53.svg" alt="" width="22" height="22" />&nbsp;Route&nbsp;53 &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-cognito.svg" alt="" width="22" height="22" />&nbsp;Cognito &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/amazonwebservices/amazonwebservices-original.svg" alt="" width="22" height="22" />&nbsp;AppStream&nbsp;2.0 &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/amazonwebservices/amazonwebservices-original.svg" alt="" width="22" height="22" />&nbsp;DataSync &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/amazonwebservices/amazonwebservices-original.svg" alt="" width="22" height="22" />&nbsp;AWS&nbsp;MGN &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/amazonwebservices/amazonwebservices-original.svg" alt="" width="22" height="22" />&nbsp;Direct&nbsp;Connect &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/amazonwebservices/amazonwebservices-original.svg" alt="" width="22" height="22" />&nbsp;Amazon&nbsp;FSx

### Azure services

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;Microsoft&nbsp;Azure &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;Virtual&nbsp;Machines &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;Azure&nbsp;Functions &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;Azure&nbsp;Automation &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;API&nbsp;Management &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;Virtual&nbsp;Networks &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;Private&nbsp;Endpoints &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/azure/azure-original.svg" alt="" width="22" height="22" />&nbsp;Azure&nbsp;Policy

### AI, ML and data tools

<img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/aws-bedrock.svg" alt="" width="22" height="22" />&nbsp;Amazon&nbsp;Bedrock &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/claude/claude-original.svg" alt="" width="22" height="22" />&nbsp;Claude &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/gilbarbara/logos@main/logos/langchain-icon.svg" alt="" width="22" height="22" />&nbsp;LangChain &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/pytorch/pytorch-original.svg" alt="" width="22" height="22" />&nbsp;PyTorch &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/huggingface/huggingface-original.svg" alt="" width="22" height="22" />&nbsp;Hugging&nbsp;Face &nbsp;·&nbsp; <img src="https://img.shields.io/badge/vLLM-237A85" alt="vLLM" height="20" /> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/pandas/pandas-original.svg" alt="" width="22" height="22" />&nbsp;pandas &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/jupyter/jupyter-original.svg" alt="" width="22" height="22" />&nbsp;Jupyter &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/googlecloud/googlecloud-original.svg" alt="" width="22" height="22" />&nbsp;Vertex&nbsp;AI &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/kubeflow/kubeflow-original.svg" alt="" width="22" height="22" />&nbsp;Kubeflow

### Testing and operations

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/cypressio/cypressio-original.svg" alt="" width="22" height="22" />&nbsp;Cypress &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/selenium/selenium-original.svg" alt="" width="22" height="22" />&nbsp;Selenium &nbsp;·&nbsp; <img src="https://img.shields.io/badge/Trivy-1647BB?logo=trivy" alt="Trivy" height="20" /> &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/okta/okta-original.svg" alt="" width="22" height="22" />&nbsp;Okta &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@master/icons/cloudflare/cloudflare-original.svg" alt="" width="22" height="22" />&nbsp;Cloudflare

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
