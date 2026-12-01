# MediaFlow Code Review Checklist

## General
- [ ] Changes follow project standards.
- [ ] Commit messages are meaningful.
- [ ] No unnecessary files included.

## Terraform
- [ ] Terraform formatting checked.
- [ ] Terraform validation successful.
- [ ] Infrastructure changes reviewed.
- [ ] No secrets committed.

## Kubernetes
- [ ] Resource requests and limits reviewed.
- [ ] Security contexts reviewed.
- [ ] Health checks configured.
- [ ] Deployment strategy reviewed.

## Security
- [ ] Least privilege followed.
- [ ] Container vulnerabilities checked.
- [ ] Secrets handled securely.

## Documentation
- [ ] README updated if required.
- [ ] Operational documentation updated.
- [ ] Rollback procedure documented.

## Approval
- [ ] Reviewer approval received.
- [ ] Required CI checks passed.
