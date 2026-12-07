# Day 68 – Use Azure Policy to Enforce Tagging Standards Across Resources

### Azure 100 Days of Cloud Challenge — Ali Aden

## Project Overview

For Day 68, I worked with Azure Policy to understand how I can enforce tagging rules across Azure resources.

I created two custom Azure Policy definitions using different effects:

- **Deny:** Blocks a resource from being created or updated if it is missing the required `Environment` tag.
- **Modify:** Automatically adds a default `Environment` tag with the value `Untagged` when the tag is missing.

I assigned the Modify policy to an existing resource group and used another resource group to test the Deny policy.

The aim was to understand how Azure Policy can help keep resource tags consistent and make it easier to organise and manage Azure resources.

## Architecture

The diagram below shows how I set up and tested both policies.

```text
                  AZURE SUBSCRIPTION
                  Azure subscription 1
                           |
          +----------------+----------------+
          |                                 |
          v                                 v
+---------------------------+   +---------------------------+
| rg-day65-policy-lab       |   | rg-day68-deny-test         |
|                           |   |                           |
| MODIFY POLICY             |   | DENY POLICY               |
|                           |   |                           |
| Add Default Environment   |   | Require Environment Tag   |
| Tag - Modify              |   | - Deny                    |
|          |                |   |          |                |
|          v                |   |          v                |
| Policy Assignment         |   | Policy Assignment         |
|          |                |   |          |                |
|          v                |   |          v                |
| Managed Identity          |   | Attempt to create         |
|          |                |   | Storage Account           |
|          v                |   | without Environment tag   |
| Tag Contributor (RBAC)    |   |          |                |
|          |                |   |          v                |
|          v                |   |  DEPLOYMENT BLOCKED       |
| Remediation Task          |   |  RequestDisallowedByPolicy|
|          |                |   |                           |
|          v                |   +---------------------------+
| Existing Resources        |
|                           |
| Storage Account           |
| stday65diagnostics        |
|                           |
| Log Analytics Workspace   |
| law-day65-monitoring      |
|                           |
| Environment: Untagged     |
| Both resources Compliant  |
+---------------------------+
```

## Azure Environment

| Setting | Value |
|---|---|
| Subscription | Azure subscription 1 |
| Region | Sweden Central |
| Modify resource group | rg-day65-policy-lab |
| Deny test resource group | rg-day68-deny-test |
| Policy category | Tags |
| Operating system | Windows |
| Command-line tool | Azure CLI using PowerShell |

## Implementation

### 1. Created the Deny policy definition

First, I created a custom policy definition called `Require Environment Tag - Deny`.

The policy checks whether a resource has an `Environment` tag.

If the tag is missing, the Deny effect blocks the resource creation or update request.

**Policy details:**

- Name: `pol-day68-require-environment-deny`
- Display name: `Require Environment Tag - Deny`
- Effect: `Deny`
- Mode: `Indexed`
- Category: Tags

### 2. Created the Modify policy definition

Next, I created another custom policy definition called `Add Default Environment Tag - Modify`.

This policy checks whether the `Environment` tag is missing.

If it is missing, the policy uses the `addOrReplace` operation to add the following tag:

`Environment: Untagged`

**Policy details:**

- Name: `pol-day68-add-default-environment`
- Display name: `Add Default Environment Tag - Modify`
- Effect: `Modify`
- Mode: `Indexed`
- Category: Tags

### 3. Assigned the Modify policy

I assigned the Modify policy to my existing resource group:

`rg-day65-policy-lab`

During the assignment, I enabled a system-assigned managed identity.

I also assigned the **Tag Contributor** role to the managed identity at the resource group scope. This gives the identity the required permission to manage resource tags.

**Managed identity:** `pa-day68-modify-environment`

**Role:** Tag Contributor

### 4. Created a remediation task

I created a remediation task called:

`rem-day68-environment-tagging`

I selected `ExistingNonCompliant` as the resource discovery mode so Azure could check existing resources that were non-compliant with the policy.

The Azure Portal showed the task status as **Complete**.

However, the remediation summary reported `0 out of 0` resources and zero deployments.

I did not assume that the task had updated both resources just because its status showed Complete. I checked the resource tags and policy compliance separately.

### 5. Checked the resource tags

I checked the resources inside `rg-day65-policy-lab` using Azure CLI.

Both resources had the default Environment tag:

| Resource name | Resource type | Environment tag |
|---|---|---|
| stday65diagnostics | Storage Account | Untagged |
| law-day65-monitoring | Log Analytics Workspace | Untagged |

After checking the tags, I triggered another policy compliance scan.

Both resources were reported as **Compliant** under the Day 68 Modify policy.

The Azure Portal showed:

- Overall compliance: 100%
- Compliant resources: 2 out of 2
- Non-compliant resources: 0

### 6. Assigned the Deny policy

I created a separate resource group for testing:

`rg-day68-deny-test`

I assigned the Deny policy to this resource group.

I kept it separate from my existing resource group so I could test the policy without affecting the resources I was already using.

### 7. Tested the Deny policy

I first attempted to create a Storage Account without adding an `Environment` tag.

Azure blocked the request and returned this error:

`RequestDisallowedByPolicy`

The error identified my Day 68 Deny policy assignment and confirmed that the missing Environment tag caused the request to be rejected.

I then tried creating another Storage Account with this tag:

`Environment=Development`

This time, Azure allowed the deployment and the Storage Account was created successfully.

After completing the test, I deleted the temporary Storage Account to avoid unnecessary ongoing costs.

## Validation Results

| Test | Result |
|---|---|
| Deny policy definition | Created |
| Modify policy definition | Created |
| Modify policy assignment | Verified |
| Deny policy assignment | Verified |
| Managed identity | Configured |
| Tag Contributor role | Assigned |
| Remediation task | Complete – 0 out of 0 resources |
| Storage Account tag | Environment: Untagged |
| Log Analytics Workspace tag | Environment: Untagged |
| Modify policy compliance | 100% – 2 out of 2 |
| Untagged Storage Account creation | Blocked |
| Tagged Storage Account creation | Successful |
| Temporary Storage Account | Deleted |

## Screenshots

The following screenshots show the work I completed during this exercise.

| No. | Screenshot | What it shows |
|---|---|---|
| 01 | [01-Custom-Tagging-Policy-Definitions.png](screenshots/01-Custom-Tagging-Policy-Definitions.png) | Both custom policy definitions |
| 02 | [02-Modify-Policy-Assignment.png](screenshots/02-Modify-Policy-Assignment.png) | Modify policy assignment and scope |
| 03 | [03-Tag-Contributor-Permissions.png](screenshots/03-Tag-Contributor-Permissions.png) | Managed identity and Tag Contributor role |
| 04 | [04-Remediation-Task.png](screenshots/04-Remediation-Task.png) | Remediation task details |
| 05 | [05-Modify-Policy-Compliance.png](screenshots/05-Modify-Policy-Compliance.png) | Both resources showing Compliant |
| 06 | [06-Deny-Policy-Validation.png](screenshots/06-Deny-Policy-Validation.png) | Deny policy blocking an untagged resource |

## What I Learned

During this exercise, I learned:

- How to create custom Azure Policy definitions.
- How the Deny effect can block resource creation when a required tag is missing.
- How the Modify effect can add a default tag to resources.
- Why a managed identity is needed when using the Modify effect.
- How to assign the Tag Contributor role using RBAC.
- How to create a remediation task.
- How to check policy compliance using Azure Portal and Azure CLI.
- Why it is useful to test a Deny policy in a separate resource group.
- Why I should check the actual results instead of relying only on a task status.

I also learned that a resource can be Compliant under one policy assignment while having a different compliance result under another assignment.

## Skills Practised

- Microsoft Azure
- Azure Policy
- Custom Policy Definitions
- Policy Assignments
- Deny and Modify Effects
- Azure Resource Tagging
- Managed Identities
- Role-Based Access Control (RBAC)
- Tag Contributor
- Policy Remediation
- Azure Policy Compliance
- Azure CLI
- Windows PowerShell

## Project Outcome

I created two custom Azure Policy definitions and tested both the Modify and Deny effects.

The Modify policy was assigned to my existing resource group. Both target resources had the default Environment tag and were reported as Compliant.

I also tested the Deny policy in a separate resource group. Azure blocked the Storage Account creation when the Environment tag was missing and allowed it when I supplied the tag.

This exercise helped me understand how Azure Policy can be used to apply tagging rules and control how resources are created in Azure.