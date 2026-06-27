Terraform Portfolio Project

A cloud engineering portfolio project built during Cloud Engineer Academy to practise deploying a static web application using AWS and Terraform.

This project uses a Next.js portfolio application and Terraform configuration to provision AWS infrastructure for static website hosting and content delivery.

Project Overview

The goal of this project was to practise Infrastructure as Code by deploying a web portfolio using AWS services. Instead of manually creating resources in the AWS Console, the infrastructure was defined and managed with Terraform.

This helped me understand how cloud engineers use repeatable infrastructure definitions to build, update and destroy cloud resources safely.

What This Project Demonstrates

* Provisioning AWS infrastructure with Terraform
* Hosting a static website using Amazon S3
* Using Amazon CloudFront for content delivery
* Understanding secure access between CloudFront and S3
* Structuring a project that includes both application code and infrastructure code
* Using Terraform commands such as init, fmt, validate, plan, apply and destroy
* Practising Git and GitHub version control during cloud infrastructure development

Technologies Used

* AWS
* Terraform
* Amazon S3
* Amazon CloudFront
* JavaScript / Next.js
* Git and GitHub
* VS Code
* Command Line / Terminal

Repository Structure

terraform-portfolio-project/
├── pages/              # Next.js application pages
├── public/             # Static website assets
├── styles/             # CSS styling
├── terraform-js/       # Terraform infrastructure configuration
├── package.json        # Node.js project dependencies
└── README.md

Key Learning Outcomes

Through this project, I practised how to:

* Define cloud infrastructure using code rather than manual console steps
* Understand the relationship between S3, CloudFront and static website hosting
* Review planned infrastructure changes before deployment using terraform plan
* Apply infrastructure changes using terraform apply
* Clean up cloud resources using terraform destroy
* Troubleshoot deployment and configuration issues during the build process

Why This Project Matters

This project represents my first hands-on experience combining application code with AWS infrastructure. It helped me build confidence in Terraform, AWS resource provisioning and the cloud engineering workflow used in real DevOps and platform engineering teams.

Future Improvements

* Add a clearer architecture diagram
* Add screenshots of the deployed website
* Add GitHub Actions workflow for automated validation
* Add stronger documentation for Terraform variables and outputs
* Expand the project with remote state management and environment separation
