
<div class="portfolio-hero" markdown="1">

<p class="hero-eyebrow">AWS · LINUX · DEVOPS</p>

# AWS & Infrastructure – Practical Work

<p class="hero-lead">I’ve been learning AWS and working through different infrastructure tasks to get more hands-on experience. This is where I’ve documented what I tried, how I configured things, and what I learned along the way.</p>

<p><a class="md-button md-button--primary hero-button" href="#my-practical-work">View my work</a></p>

</div>

## My practical work

I’ve grouped the tasks below by topic to make them easier to find. Each link opens the notes I prepared for that task.

<div class="category-grid" markdown="1">

<div class="category-card" markdown="1">

### Compute and access

Some of the EC2 and container work I practised, including instance setup, scaling and access management.

- [EC2 and IAM role-based S3 access](projects/01-ec2-iam-s3-access.md)
- [EC2 Auto Scaling](projects/04-ec2-auto-scaling.md)
- [Flask deployment on ECS Fargate](projects/07-ecs-fargate-flask.md)
- [EC2 access with Systems Manager](projects/12-ssm-session-manager.md)
- [EC2 SSH key recovery](projects/13-ec2-ssh-key-recovery.md)

</div>

<div class="category-card" markdown="1">

### Networking and delivery

My work with VPC networking, load balancing, HTTPS, private DNS and content delivery.

- [VPC public and private networking](projects/02-vpc-public-private-networking.md)
- [ALB with HTTPS and host-based routing](projects/03-alb-https-host-routing.md)
- [CloudFront with a private S3 origin](projects/06-cloudfront-private-s3-origin.md)
- [Route 53 private DNS](projects/17-route53-private-dns.md)

</div>

<div class="category-card" markdown="1">

### Storage, database and serverless

Tasks covering S3, RDS, Lambda and DynamoDB, including connecting services and working with events.

- [S3 static website and event automation](projects/05-s3-static-website-eventbridge.md)
- [Private RDS MySQL connectivity](projects/08-ec2-private-rds-mysql.md)
- [API using Lambda and DynamoDB](projects/09-lambda-api-dynamodb.md)

</div>

<div class="category-card" markdown="1">

### Infrastructure, monitoring and security

I also worked on infrastructure templates, monitoring, server security and AWS cost alerts.

- [VPC deployment with CloudFormation](projects/10-cloudformation-vpc.md)
- [EC2 monitoring with CloudWatch](projects/11-cloudwatch-ec2-monitoring.md)
- [IAM, Organizations and SCP](projects/14-iam-organizations-scp.md)
- [Fail2ban on EC2](projects/15-fail2ban-ec2-protection.md)
- [Centralized EC2 monitoring with Nagios](projects/16-nagios-core-nrpe-monitoring.md)
- [AWS billing alerts and budgets](projects/18-aws-cost-alerts.md)

</div>

</div>

## Weekly Progress Report (16–21 November 2026)

This week, I worked on understanding the existing EVE backend infrastructure, recreating a similar setup in my AWS account, and deploying an application using ECS.

- **Documentation:** Prepared documentation covering the infrastructure setup, deployment steps, configurations and related tasks.

- **Manual ECS Deployment:** Deployed a Node.js application on ECS using an Application Load Balancer. Configured VPC, public and private subnets, route tables, Internet Gateway, NAT Gateway, security groups, ECR, target groups, ECS task definition and service.

- **Understanding Existing EVE Infrastructure:** Reviewed the existing AWS infrastructure, including VPC networking, ECS services, IAM roles, security groups, private DNS and AWS Service Connect. Created read-only IAM policies to inspect AWS resources.

- **CloudFormation Deployment:** Created multiple CloudFormation YAML templates and deployed stacks to recreate infrastructure similar to EVE in my AWS account. Provisioned VPC, public and private subnets across AZs, route tables, Internet Gateway, NAT Gateway, security groups, IAM roles and policies, Application Load Balancer (listeners and target groups), ECS cluster, task definitions and services.

- **Progress Discussion:** Connected with Avdhut Sir on Saturday to demonstrate the completed work and discussed current infrastructure.

  ## Weekly Progress (21–26 November 2026)

- **EAI-API Infrastructure Review:** Reviewed the existing EAI-API infrastructure, including ECS services, task definitions, Application Load Balancer, target groups, security groups, IAM roles and networking configurations. Checked for configuration issues, required updates and potential faults.

- **EAI-Infra ECR Repository:** Updated the ECR repository configuration using the existing CloudFormation template. Changed the repository name to `developercio-eai-api` and Image Tag Mutability to `MUTABLE`. Uploaded the updated YAML template to the `viggnesh-templates/ecr/` folder and pushed the corresponding code changes to the required branch.

- **ECR IAM Permissions:** Provided Yash with the required IAM permissions to authenticate and push container images to the EAI-Infra ECR repository.

- **EAI-API Service Template:** Created a service YAML template for EAI-API and added it to the `viggnesh-templates/services/` folder for reuse during service deployment and configuration updates.

- **EAI-API Force Deployment:** Performed a force deployment of the EAI-API ECS service to trigger a fresh deployment of the application tasks.

## Weekly Progress (8–12 December 2026)

Last week, I worked on CloudFormation-based infrastructure deployment and service setup for the EAI applications.

- **EAI-API Infrastructure Changes:** Worked on updating the EAI-API deployment infrastructure using reusable CloudFormation templates. Configured the required network resources, including private subnets, NAT Gateway routes, security groups, VPC endpoint access and service discovery. Worked on ALB configuration with HTTP/HTTPS listeners, ACM certificate integration, target groups and application routing.

- **EAI-RAG Service Setup:** Created the EAI-RAG service infrastructure and supporting AWS resources. Created its ECR repository and ECS security group using reusable CloudFormation templates. Configured security group ingress rules to allow communication from EAI-API to EAI-RAG on port 8000 and enabled access to the required VPC endpoints. Also worked on network connectivity between EAI-RAG, the PostgreSQL database and the self-hosted Milvus instance by updating the respective security group rules. Reviewed and configured the required application parameters for database and Milvus connectivity.

- **EAI-Analytics Setup (In Progress):** Started working on the EAI-Analytics deployment. Created its ECR repository using the existing reusable CloudFormation template. Currently working on the remaining service configuration and deployment requirements.

- **Deployment Configuration:** Reviewed the deployment dependencies, required IAM permissions, existing VPC resources, ACM certificate, external DNS configuration, Secrets Manager integration and ECR image requirements to ensure the services can be deployed in the correct sequence.

## What I learned

Working on these AWS tasks helped me understand how different infrastructure components work together, especially when deploying and maintaining containerised applications.

- **AWS Networking:** Understanding VPCs, public and private subnets, route tables, Internet Gateway, NAT Gateway, VPC endpoints and private network connectivity.
- **ECS and Fargate:** Understanding ECS clusters, task definitions, services, desired task count, container deployment, force deployments and application health checks.
- **Load Balancing:** Configuring Application Load Balancers, listeners, target groups, security groups and health checks to route traffic to ECS services.
- **CloudFormation:** Creating reusable YAML templates, managing stack dependencies, parameters, outputs and cross-stack references to provision AWS resources.
- **IAM and Security:** Understanding the difference between ECS task roles and execution roles, IAM permissions, PassRole and security group rules for service-to-service communication.
- **ECR and Docker:** Working with ECR repositories, pushing container images, repository configuration, image tag mutability and permissions required for image access.
- **Service Discovery and Connectivity:** Understanding private DNS using AWS Cloud Map, ECS Service Connect and communication between application services, PostgreSQL and Milvus.
- **Infrastructure Troubleshooting:** Reviewing existing AWS resources, identifying configuration issues, checking service dependencies and understanding the deployment requirements before making changes.

These tasks have helped me build a better understanding of how AWS infrastructure is organised, deployed and maintained across multiple application services.

## What I'd like to work on next

I'd like to use my available time to contribute to the team's work and build on the AWS practice I've done so far.

- **Pick up tasks:** Please let me know where I can help or whether there are pending tasks I could take on.
- **Work on real project tasks:** I'd like to apply what I've learned to the team's environment and gradually take on production-related work with guidance.
- **Understand the AWS setup:** Appropriate access to the AWS account would help me review the existing infrastructure, understand how the services are connected, and assist with troubleshooting or debugging when needed. I'm happy to start with read-only access and use whichever permissions are suitable.

- **Note** - I had also spoken to Yatin Sir and Kartik Sir about getting more involved in the actual work. I wanted to mention it here as well and check where I could start contributing.

---
