# Lab 2: Azure Identity, RBAC & Governance ($0 Cost)

## Overview
This hands-on lab demonstrates enterprise cloud governance in Microsoft Azure using **Microsoft Entra ID**, **Role-Based Access Control (RBAC)**, **Resource Locks**, and **Azure Policy**. All controls are scoped to an isolated Resource Group (`rg-governance-lab` in `Central India`) on a Pay-As-You-Go subscription, validated end-to-end with a least-privilege test user, and torn down cleanly at **$0 cost**.

## Architecture & Governance Layers
* **Identity Layer (Microsoft Entra ID):** Group-based user management (`junior-admin` → `IT-Helpdesk-Readers`).
* **Access Layer (Azure RBAC):** Least-privilege `Reader` role scoped strictly to `rg-governance-lab`.
* **Protection Layer (Resource Locks):** `Delete` lock (`prevent-prod-deletion`) overriding even Subscription `Owner` permissions.
* **Compliance Layer (Azure Policy):** Built-in `Allowed locations` policy restricting deployments to `Central India` with a custom non-compliance message.

---

## Phase 1: Microsoft Entra ID (Identity & Group-Based Access)
Created a standard member account (`junior-admin`) and assigned it to a dedicated security group (`IT-Helpdesk-Readers`).

![Entra ID Users List](screenshots/01-entraID-userlist.png)

![Entra ID Security Group Members](screenshots/02-entraID-group-members.png)
> **RBAC Best Practice:** Permissions are assigned to the `IT-Helpdesk-Readers` security group rather than directly to `junior-admin`. In production, this enables instant onboarding and offboarding simply by updating group membership without modifying Azure RBAC assignments.

---

## Phase 2: Resource Group & Least-Privilege RBAC
Provisioned `rg-governance-lab` in **Central India** and assigned the built-in `Reader` role to `IT-Helpdesk-Readers` with an audit description.

![RBAC Role Assignment Review](screenshots/03-rg-iam-role-assignments.png)

![Resource Group IAM Role Assignments](screenshots/04-rg-iam-role-assignments.png)
> **Least-Privilege Scope:** While the primary admin account inherits `Owner` at the `Subscription` level, `IT-Helpdesk-Readers` is strictly scoped to `This resource` (`rg-governance-lab`), isolating helpdesk visibility from the rest of the subscription.

---

## Phase 3: Resource Lock Enforcement
Applied a `Delete` lock (`prevent-prod-deletion`) to `rg-governance-lab` and tested deleting the Resource Group using the Subscription `Owner` account.

![Active Delete Resource Lock](screenshots/05-rg-delete-lock.png)

![Owner Deletion Blocked by Resource Lock](screenshots/06-rg-delete-blocked-error.png)
> **Locks Override RBAC:** Even with full `Owner` permissions, Azure blocks deletion (`ScopeLocked`) until the lock is explicitly removed—protecting critical workloads from accidental human error.

---

## Phase 4: Regional Compliance with Azure Policy
Assigned the built-in `Allowed locations` policy (`Allow Central India Only - Governance Lab`) scoped to `rg-governance-lab`, restricting deployments to `Central India` with a custom data-residency non-compliance message. Tested compliance by attempting to deploy a Storage Account in `(US) East US`.

![Azure Policy Assignment](screenshots/07-policy-assignment.png)

![Azure Policy Blocking East US Deployment](screenshots/08-policy-disallowed-error.png)
> **Pre-Deployment Enforcement:** Azure Policy evaluates and denies non-compliant regions *before* any resource is provisioned, enforcing data residency while keeping lab costs at $0.

<details>
<summary>View Built-in Azure Policy Rule (JSON)</summary>

```json
{
  "if": {
    "not": {
      "field": "location",
      "in": "[parameters('listOfAllowedLocations')]"
    }
  },
  "then": {
    "effect": "deny"
  }
}
```

</details>

---

## Phase 5: End-to-End Least-Privilege Validation
Signed in as `junior-admin` in an Incognito browser session to validate that `Reader` permissions inherited from `IT-Helpdesk-Readers` work as intended.

### 1. Read Access Confirmed
![Junior Admin Read Access](screenshots/09-junior-admin-read-access.png)

### 2. Write Access Denied (Tagging Test)
![Junior Admin Write Denied](screenshots/10-junior-admin-write-denied.png)

### 3. Delete Access Denied
![Junior Admin Delete Denied](screenshots/11-junior-admin-action-denied.png)
> **RBAC vs. Resource Lock Evaluation Order:** Notice the difference between Phase 3 (`06`) and Phase 5 (`11`). In Phase 3, the `Owner` account passed RBAC and was stopped by the **Resource Lock** (`ScopeLocked`). In Phase 5, `junior-admin` was blocked immediately by **RBAC** (`AuthorizationFailed`) before Azure even evaluated the Resource Lock.

---

## Phase 6: Ordered Cleanup & Cost Control
To maintain a clean directory and $0 billing footprint, all lab resources were removed in dependency order:
1. Removed the `prevent-prod-deletion` Delete lock.
2. Deleted the `Allow Central India Only - Governance Lab` Azure Policy assignment.
3. Deleted `rg-governance-lab` (automatically removing the scoped `Reader` RBAC assignment).
4. Deleted the `IT-Helpdesk-Readers` security group.
5. Deleted and permanently purged `junior-admin` from Microsoft Entra ID (`Deleted users`).
