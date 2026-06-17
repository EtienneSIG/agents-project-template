# Security Baseline Checklist

## Identity and Access
- [ ] Least privilege enforced
- [ ] MFA enabled for privileged accounts
- [ ] Service account scoping reviewed

## Application Security
- [ ] Input validation in all trust boundaries
- [ ] Output encoding where needed
- [ ] AuthZ checks for sensitive actions
- [ ] Sensitive data masked in logs

## Supply Chain and Secrets
- [ ] Dependency scan enabled in CI
- [ ] SBOM generated (if required)
- [ ] Secret scanning enabled
- [ ] Secrets stored in vault, not code

## Infrastructure and Operations
- [ ] TLS enforced in transit
- [ ] Encryption at rest configured
- [ ] Backups tested and recoverable
- [ ] Security monitoring and alerting active

## Release Gate
- [ ] Critical and High findings triaged
- [ ] Risk acceptance approved for unresolved issues
