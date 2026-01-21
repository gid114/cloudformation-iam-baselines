# IAM Design Notes

## Why least privilege
Overly permissive IAM roles are one of the most common causes of cloud security incidents.
This repository focuses on granting only the permissions required for a specific workload.

## Why not AdministratorAccess
Using AdministratorAccess hides understanding and increases risk.
In real environments, broad permissions make auditing, troubleshooting, and incident response harder.

## Trust policy vs permission policy
- Trust policy defines *who* can assume the role
- Permission policy defines *what* the role can do

Separating these concerns makes IAM easier to reason about and safer to operate.

## Common mistakes this avoids
- Wildcard actions (`*`)
- Wildcard resources when not required
- Reusing the same role for multiple services

## Next steps
- Add S3 read-only access policy
- Add DynamoDB write policy
- Parameterize resource ARNs
