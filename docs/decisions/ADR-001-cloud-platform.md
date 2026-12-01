# ADR-001: Cloud Platform Selection

## Status
Accepted

## Context

MediaFlow requires a scalable and secure cloud platform
for its media management application.

The platform must support container orchestration,
automated deployments, persistent storage and monitoring.

## Decision

Amazon Web Services will be used as the cloud provider.

Amazon EKS will provide Kubernetes orchestration.

Terraform will manage infrastructure provisioning.

GitHub Actions will implement CI workflows.

ArgoCD will implement GitOps-based deployments.

## Consequences

- Infrastructure will be managed as code.
- Kubernetes will manage application workloads.
- Deployment configuration will be version controlled.
- AWS costs must be monitored.
- Access will follow least-privilege principles.
