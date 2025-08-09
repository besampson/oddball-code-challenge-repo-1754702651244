# oddball-code-challenge-repo-1754702651244

# DevOps Engineer Challenge

## Problem Description
Your challenge is to create a simple CI/CD pipeline using Github Actions which will deploy a simple application on a Kubernetes cluster. The application is a basic Python Flask application with a single endpoint that returns a "Hello, World" message.

The pipeline should include the following steps:
1. Checkout code
2. Build a Docker image
3. Push the Docker image to AWS ECR
4. Deploy the Docker image to a Kubernetes cluster
5. Perform a basic health check to ensure the application is running correctly

For the Kubernetes cluster, you should define it using Terraform. 

## Requirements
- Use Github Actions for the CI/CD pipeline.
- Use Docker for application containerization.
- Use AWS ECR for Docker image storage.
- Use AWS EKS for Kubernetes cluster.
- Use Terraform to define the Kubernetes infrastructure.
- The application should be a simple Flask application with a single endpoint.

## Technical Specifications
- Python for the Flask application
- Dockerfile for the Docker image
- Github Actions YAML for the CI/CD pipeline
- Terraform files for the AWS EKS infrastructure

## Evaluation Criteria
- Correct implementation of the CI/CD pipeline with all the required steps
- Correct usage of Docker, AWS ECR, AWS EKS, and Terraform
- Correct implementation of the Flask application
- Code readability and organization
- Documentation of the solution

## Submission Instructions
Please submit a zip file with the following structure:
- A `src` directory containing the Flask application
- A `Dockerfile` for building the Docker image
- A `github-actions.yml` file for the CI/CD pipeline
- A `terraform` directory containing the Terraform files for the AWS EKS infrastructure

The zip file should be named `<yourname>-devops-challenge.zip`. Please also include a `README.md` file explaining your solution and the steps to run it.