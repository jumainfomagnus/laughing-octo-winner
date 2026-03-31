# DSX — GitHub Enterprise Migration Discovery Questionnaire

**Prepared for:** DSX  
**Migration scenario:** GHES + GitHub Enterprise Cloud → New GitHub Enterprise Cloud (EMU)  
**Date:** March 30, 2026  
**Document version:** 1.0  
**Status:** Draft — Pending client responses  

---

## How to use this questionnaire

This questionnaire is organized into sections that follow the migration lifecycle from assessment through post-migration. Each section includes a short explanation of why the questions matter. Please answer as completely as possible. Where you are unsure, mark the answer as **TBD** and we will follow up.

**Answer format key:**

| Symbol | Meaning |
|--------|---------|
| Yes / No | Yes / No |
| [List] | Provide a list or table |
| [Number] | Provide a number |
| [Free text] | Free text / explanation |
| [Config] | Provide config detail or export |

---

## Table of Contents

1. [Executive Summary and Migration Goals](#1-executive-summary-and-migration-goals)
2. [Current Source Environment Inventory](#2-current-source-environment-inventory)
3. [GHES Technical Details](#3-ghes-technical-details)
4. [GitHub Enterprise Cloud Source Details](#4-github-enterprise-cloud-source-details)
5. [Destination EMU Enterprise Design](#5-destination-emu-enterprise-design)
6. [Identity and Access Management](#6-identity-and-access-management)
7. [Organization and Team Mapping](#7-organization-and-team-mapping)
8. [Repository Inventory and Classification](#8-repository-inventory-and-classification)
9. [Data Migration Scope](#9-data-migration-scope)
10. [Unsupported Items, Gaps, and Manual Remediation](#10-unsupported-items-gaps-and-manual-remediation)
11. [Authentication, Provisioning, and SCIM/OIDC/SAML Dependencies](#11-authentication-provisioning-and-scimoidcsaml-dependencies)
12. [Permissions and Role Mapping](#12-permissions-and-role-mapping)
13. [Forks, Visibility, and Collaboration Model Changes Under EMU](#13-forks-visibility-and-collaboration-model-changes-under-emu)
14. [Actions, Runners, Secrets, Variables, and CI/CD Dependencies](#14-actions-runners-secrets-variables-and-cicd-dependencies)
15. [Integrations and GitHub Apps](#15-integrations-and-github-apps)
16. [Developer Workflows and Local Authentication Impacts](#16-developer-workflows-and-local-authentication-impacts)
17. [Security, Compliance, and Audit Requirements](#17-security-compliance-and-audit-requirements)
18. [Large Files, LFS, Archives, and Repository Health](#18-large-files-lfs-archives-and-repository-health)
19. [Cutover Strategy and Downtime Tolerance](#19-cutover-strategy-and-downtime-tolerance)
20. [Testing, Validation, and Rollback/Contingency Planning](#20-testing-validation-and-rollbackcontingency-planning)
21. [Post-Migration Tasks](#21-post-migration-tasks)
22. [Training, Communications, and Support Readiness](#22-training-communications-and-support-readiness)
23. [Risks, Assumptions, and Open Questions](#23-risks-assumptions-and-open-questions)
24. [Artifacts to Request from the Client](#24-artifacts-to-request-from-the-client)
25. [Top 10 Risks to Validate Early](#25-top-10-risks-to-validate-early)
26. [Minimum Data Needed Before Creating the Migration Plan](#26-minimum-data-needed-before-creating-the-migration-plan)

---

## 1. Executive Summary and Migration Goals

> **Why this matters:** Understanding the business drivers, success criteria, and constraints upfront shapes every downstream decision — sequencing, risk tolerance, resourcing, and timeline.

1. What are the primary business drivers for this migration? ([Free text])  
   _Examples: consolidation, compliance, cost reduction, standardization, improved security posture, license optimization._

2. What does a successful migration look like for DSX? List 3–5 measurable outcomes. ([Free text])

3. Is there a hard deadline or compliance-driven date by which this migration must be complete? (Yes/No + date if yes)

4. Are there any business events (audits, renewals, product launches) that constrain the migration window? ([Free text])

5. Who is the executive sponsor for this migration? ([Free text])

6. Who are the key decision-makers and stakeholders? ([List] — Name, Role, Responsibility)

   | Name | Title / Role | Responsibility (e.g., approval, technical lead, comms) |
   |------|-------------|--------------------------------------------------------|
   |      |             |                                                        |

7. Has DSX attempted a GitHub migration before? If yes, what was the outcome? ([Free text])

8. What is DSX's risk appetite for this migration? (Multiple choice)
   - [ ] Conservative — zero tolerance for data loss, extended parallel-run period
   - [ ] Moderate — brief cutover window acceptable, rollback plan required
   - [ ] Aggressive — fast migration prioritized, accept minor manual remediation

---

## 2. Current Source Environment Inventory

> **Why this matters:** The migration involves two distinct source platforms. We need a clear picture of what exists in each so we can plan tooling, sequencing, and effort accurately.

9. How many source environments does DSX operate today? ([Number])

10. Confirm the source platforms: (Yes/No for each)
    - [ ] GitHub Enterprise Server (GHES)
    - [ ] GitHub Enterprise Cloud (GHEC — non-EMU)
    - [ ] Other (specify): _______________

11. Summarize the footprint across all sources: ([List])

    | Metric | GHES | Existing GHEC | Total |
    |--------|------|---------------|-------|
    | Number of organizations | | | |
    | Number of repositories | | | |
    | Number of users (active in last 90 days) | | | |
    | Number of users (total/licensed) | | | |
    | Number of teams | | | |
    | Total repository storage (GB) | | | |
    | Number of GitHub Actions workflows | | | |
    | Number of GitHub Apps installed | | | |
    | Number of OAuth apps | | | |
    | Number of self-hosted runners | | | |
    | Number of packages (Container/npm/Maven/etc.) | | | |

12. Are there repositories in any other platforms (GitLab, Bitbucket, Azure DevOps, SVN) that should also migrate to the new EMU enterprise? (Yes/No + details)

---

## 3. GHES Technical Details

> **Why this matters:** GHES version, topology, and configuration directly affect GitHub Enterprise Importer (GEI) compatibility, API access, and which data can be exported.

13. What GHES version is currently running? ([Free text])  
    _GEI requires GHES 3.4.1+ for most migration features. Some features require 3.8+._

14. Is DSX planning to upgrade GHES before the migration begins? (Yes/No + target version)

15. What is the GHES deployment topology? (Multiple choice)
    - [ ] Single node
    - [ ] High availability (primary + replica)
    - [ ] Cluster
    - [ ] GitHub Connect enabled

16. What is the GHES hosting infrastructure? (Multiple choice)
    - [ ] On-premises (VMware, bare metal, etc.)
    - [ ] AWS
    - [ ] Azure
    - [ ] GCP
    - [ ] Other: _______________

17. What authentication method does GHES use today? (Multiple choice)
    - [ ] Built-in authentication
    - [ ] LDAP
    - [ ] SAML SSO (IdP: _______________ )
    - [ ] CAS

18. Does GHES have any pre-receive hooks configured? (Yes/No)  
    _NOTE: Pre-receive hooks do not exist in GitHub Enterprise Cloud. These will need to be replaced with rulesets, branch protection rules, or GitHub Actions workflows._
    - If yes, list hook names and their purpose: ([List])

19. Does GHES use custom SSL certificates or a private CA? (Yes/No)

20. Is the GHES instance accessible from the internet, or only from the internal network? ([Free text])  
    _This affects whether GEI can reach the GHES API or whether a self-hosted runner is needed as a relay._

21. Is GitHub Connect currently enabled between GHES and any GHEC account? (Yes/No)

22. Are there any custom modifications to the GHES appliance (e.g., custom SMTP, monitoring agents, backup scripts)? ([Free text])

23. What is the current GHES backup strategy? ([Free text] — tool, frequency, retention)

24. Does GHES use GitHub Packages? If yes, which registries? (Yes/No + list)
    - [ ] Container (Docker)
    - [ ] npm
    - [ ] Maven
    - [ ] NuGet
    - [ ] RubyGems

---

## 4. GitHub Enterprise Cloud Source Details

> **Why this matters:** Migrating from one GHEC environment to a new EMU GHEC enterprise requires understanding the existing cloud org structure, SSO configuration, billing, and any enterprise-level policies already in place.

25. What is the current GHEC enterprise account name (slug)? ([Free text])

26. How many organizations exist under this enterprise? ([Number] + list of org slugs)

27. Is SAML SSO currently configured at the enterprise level or at the organization level? (Multiple choice)
    - [ ] Enterprise-level SAML
    - [ ] Organization-level SAML (per org)
    - [ ] Mixed
    - [ ] None

28. Which IdP is used for the existing GHEC SSO? ([Free text])

29. Is SCIM provisioning enabled for the existing GHEC orgs? (Yes/No)

30. Are there outside collaborators in the existing GHEC orgs? (Yes/No + approximate count)  
    _NOTE: EMU does not support outside collaborators in the same way. This needs specific planning._

31. Are there any public repositories in the existing GHEC orgs? (Yes/No + count)  
    _NOTE: EMU enterprises cannot have public repositories. Public repos must be handled separately._

32. Does the existing GHEC enterprise have IP allow lists configured? (Yes/No)

33. Are there any enterprise-level or org-level audit log streaming configurations? (Yes/No + destination)

34. Are there enterprise-level policies set (e.g., repository creation, forking, visibility defaults)? ([List])

35. Does the existing GHEC use GitHub Advanced Security (GHAS)? (Yes/No)
    - If yes, which features: code scanning, secret scanning, Dependabot, secret scanning push protection?

---

## 5. Destination EMU Enterprise Design

> **Why this matters:** The target EMU enterprise structure must be designed before migration begins. Decisions about org layout, naming conventions, and enterprise policies affect every subsequent step.

36. Has the new EMU enterprise account already been created? (Yes/No)
    - If yes, what is the enterprise slug? ([Free text])
    - If no, what is the desired enterprise name/slug? ([Free text])

37. What is the planned organization structure in the new EMU enterprise? ([List])

    | New EMU Org Name | Purpose / Business Unit | Source (GHES org, GHEC org, or new) |
    |------------------|------------------------|-------------------------------------|
    |                  |                        |                                     |

38. Will DSX consolidate multiple source organizations into fewer destination organizations, or maintain a 1:1 mapping? ([Free text])

39. Are there any naming conventions or standards that must be followed for orgs, teams, or repos in the new environment? ([Free text])

40. What enterprise-level policies should be configured on the new EMU enterprise? ([List])
    - Repository creation: Members / Admins only / Disabled
    - Repository visibility: Private / Internal / No public
    - Forking policy: Allowed within enterprise / Disabled
    - Default repository permission: None / Read / Write / Admin
    - Other: _______________

41. Will DSX use a single IdP tenant for the EMU enterprise, or multiple? ([Free text])

42. Will GitHub Advanced Security (GHAS) be enabled on the new EMU enterprise? (Yes/No)

43. Will GitHub Copilot be enabled on the new EMU enterprise? (Yes/No + licensing model)

---

## 6. Identity and Access Management

> **Why this matters:** EMU fundamentally changes how user accounts work. Accounts are created and owned by the enterprise via IdP/SCIM — not by individual users. This has major implications for developer experience, outside collaboration, and existing GitHub.com accounts.

44. What Identity Provider (IdP) will be used for the EMU enterprise? ([Free text])
    - [ ] Microsoft Entra ID (Azure AD)
    - [ ] Okta
    - [ ] PingFederate
    - [ ] Other: _______________

45. Will DSX use OIDC or SAML for EMU authentication? (Multiple choice)
    - [ ] OIDC (recommended for Entra ID — enables CAP enforcement)
    - [ ] SAML
    - [ ] Undecided  
    _Note: OIDC is only supported with Entra ID. SAML is required for Okta and PingFederate._

46. Is SCIM provisioning already configured and tested in the IdP for the new EMU enterprise? (Yes/No)  
    _SCIM is mandatory for EMU. Accounts cannot be created without it._

47. How many users will be provisioned to the EMU enterprise via SCIM? ([Number])

48. Are the users who need EMU access already in a single IdP directory, or spread across multiple directories/tenants? ([Free text])

49. Does DSX have users with existing personal GitHub.com accounts? (Yes/No)  
    _NOTE: EMU creates separate managed accounts (e.g., `shortcode_username`). Users will have a separate identity from their personal GitHub account. They cannot merge the two._

50. How will DSX handle developers who need both a personal GitHub.com account (for open-source work, personal projects) and an EMU-managed account? ([Free text])
    - [ ] Users will switch between accounts manually
    - [ ] Users will use different browsers / profiles
    - [ ] DSX will provide guidance or tooling
    - [ ] Not applicable — developers do not contribute to open source

51. What is the EMU short code for the enterprise? ([Free text])  
    _This prefix will be appended to all managed usernames (e.g., `dsx_jsmith`)._

52. What attribute from the IdP will be used as the GitHub username? ([Free text])  
    _Example: `mailNickname`, `sAMAccountName`, `userPrincipalName`._

53. Does DSX need to provision service accounts or bot accounts via SCIM? (Yes/No + count)

---

## 7. Organization and Team Mapping

> **Why this matters:** Teams drive repository permissions in GitHub. Under EMU, team membership can be managed via IdP group sync. A clear mapping plan prevents access gaps or overly broad permissions on day one.

54. Provide a mapping of source teams to destination teams: ([List])

    | Source Platform | Source Org | Source Team | Destination Org | Destination Team | IdP Group (if using group sync) |
    |----------------|-----------|-------------|-----------------|------------------|---------------------------------|
    |                |           |             |                 |                  |                                 |

55. Will team membership in the EMU enterprise be managed through IdP group sync? (Yes/No)
    - If yes, are the IdP groups already created and populated? (Yes/No)
    - If no, how will team membership be managed? ([Free text])

56. Are there nested teams in use today? (Yes/No)  
    _Nested teams are supported in GHEC but IdP group sync applies only to top-level teams mapped to IdP groups._

57. Are there teams that span multiple organizations today? (Yes/No)  
    _In EMU, teams are scoped to a single org. Cross-org access requires separate team configurations._

58. How many total teams exist across all source environments? ([Number])

---

## 8. Repository Inventory and Classification

> **Why this matters:** Not all repositories are equal. Classification by criticality, size, activity, and dependencies drives wave planning, testing priority, and cutover sequencing.

59. Has DSX already produced a repository inventory? (Yes/No)  
    _If yes, please share. If no, we will help generate one using the GitHub API or GEI._

60. For each repository, can DSX provide the following attributes? ([List] — see [Appendix: Recommended Repository Inventory Columns](#appendix-recommended-repository-inventory-columns))

61. How does DSX classify repositories by business criticality? (Multiple choice)
    - [ ] Tier 1 — Production / revenue-generating
    - [ ] Tier 2 — Internal tooling / shared libraries
    - [ ] Tier 3 — Experimental / low activity
    - [ ] Tier 4 — Archived / no longer maintained
    - [ ] DSX does not have a classification system

62. Are there monorepos (single repository containing multiple projects/services)? (Yes/No + list)  
    _Monorepos often have complex CI/CD, larger size, and more dependencies — they need special attention during migration._

63. Are there repositories with submodules or cross-repository dependencies? (Yes/No)

64. How many archived repositories exist and should they be migrated? ([Number] + yes/no on migration)

65. Are there repositories that should NOT be migrated? ([List] — repo name + reason)

66. Are there any empty repositories or forks-only repositories that can be excluded? (Yes/No)

---

## 9. Data Migration Scope

> **Why this matters:** GitHub Enterprise Importer (GEI) migrates specific data types. Setting expectations on what transfers automatically vs. what requires manual work avoids surprises.

67. For each data type below, confirm whether it is in scope for migration: ([List])

    | Data Type | In Scope? | Notes |
    |-----------|-----------|-------|
    | Git source code (all branches, tags) | | |
    | Pull requests (open and closed) | | |
    | Issues | | |
    | Comments (PR and issue) | | |
    | Labels | | |
    | Milestones | | |
    | Releases | | |
    | Branch protection rules | | |
    | Repository rulesets | | |
    | GitHub Actions workflows (YAML files) | | |
    | Actions secrets (org and repo level) | | |
    | Actions variables | | |
    | Environments and environment secrets | | |
    | Webhooks | | |
    | Deploy keys | | |
    | GitHub Pages settings | | |
    | Wiki content | | |
    | Projects (classic) | | |
    | Projects (new — ProjectsV2) | | |
    | Discussions | | |
    | Packages | | |
    | Git LFS objects | | |
    | Commit comments | | |
    | Stars / watchers | | |

68. Is preserving full commit history (all branches, all tags) a hard requirement, or can history be truncated? ([Free text])

69. Is preserving the exact author attribution (name, email, timestamp) on commits critical? (Yes/No)  
    _NOTE: GEI preserves git history. However, the GitHub user associations (avatars, profile links) on issues and PRs will initially show as mannequins until reclaimed._

70. Does DSX need to migrate GitHub Projects (classic or V2) data? (Yes/No)  
    _NOTE: GEI does not migrate Projects. This requires manual recreation or scripting._

---

## 10. Unsupported Items, Gaps, and Manual Remediation

> **Why this matters:** Certain items cannot be migrated by GEI and require manual recreation or scripting. Identifying these early prevents scope surprises.

The following items are **not migrated by GEI** and will require manual action. Confirm whether each applies to DSX:

71. Review the items below and mark which ones exist in DSX's current environment: ([List])

    | Item | Exists in DSX env? | Remediation plan |
    |------|--------------------|------------------|
    | Pre-receive hooks (GHES only) | | Replace with rulesets / Actions |
    | Repository-level webhooks | | Manually recreate or script |
    | Deploy keys | | Regenerate and configure |
    | GitHub Apps installations | | Reinstall on destination |
    | OAuth app authorizations | | Reauthorize |
    | GitHub Pages custom domains | | Reconfigure |
    | Repository stars / watch subscriptions | | Not recoverable |
    | Notification settings | | User reconfigures |
    | Org-level secrets and variables | | Manually recreate |
    | Org-level Actions runner groups | | Manually recreate |
    | Codespaces configurations | | Verify `.devcontainer` files |
    | Dependabot configuration | | Verify `dependabot.yml` files |
    | Code scanning / secret scanning alerts | | Rescan after migration |
    | Commit status checks | | Re-trigger via CI |
    | Protected branch status check contexts | | Reconfigure |
    | Repository topics / descriptions | | Script or manual |
    | Wiki content | | **Needs confirmation** — partial support |
    | Discussions | | **Needs confirmation** — may require separate migration |
    | Projects (classic and V2) | | Manually recreate or script |
    | Pinned issues | | Manual |
    | Auto-merge settings | | Manual |
    | Saved replies | | Manual per user |

---

## 11. Authentication, Provisioning, and SCIM/OIDC/SAML Dependencies

> **Why this matters:** EMU mandates IdP-managed account lifecycle. If SCIM provisioning or SSO configuration is incomplete, no users can access the new enterprise.

72. Has the IdP application for EMU been configured? (Yes/No)
    - [ ] SSO application (OIDC or SAML) created
    - [ ] SCIM provisioning application created
    - [ ] Test user provisioned and verified

73. Does DSX's IdP support the required SCIM schema for GitHub EMU? (Yes/No)  
    _Confirm the IdP can provision: `userName`, `displayName`, `emails`, and `externalId`._

74. Are there Conditional Access Policies (CAPs) that will apply to GitHub access? (Yes/No + details)  
    _Note: CAP enforcement is only available with OIDC (Entra ID). SAML does not support CAP enforcement._

75. What is the IdP group structure that will map to GitHub EMU? ([List])

    | IdP Group Name | Maps to GitHub Org | Maps to GitHub Team | Role |
    |----------------|-------------------|---------------------|------|
    |                |                   |                     |      |

76. How will the enterprise owner(s) and org owner(s) be provisioned? ([Free text])  
    _EMU enterprise owners must be designated via the IdP. The setup user is separate._

77. Does DSX require just-in-time (JIT) provisioning, or will all users be pre-provisioned before cutover? ([Free text])

78. What is DSX's process for offboarding users? ([Free text])  
    _In EMU, deprovisioning a user via SCIM suspends the managed account and removes org/team membership._

---

## 12. Permissions and Role Mapping

> **Why this matters:** Repository and organization-level roles must be mapped from source to destination. EMU supports the same role hierarchy, but access is controlled through IdP-synced team membership.

79. Complete the role mapping table: ([List])

    | Source Platform | Source Role | Source Scope | Destination Role | Destination Scope |
    |----------------|-----------|--------------|-----------------|-------------------|
    | GHES | Site admin | Instance | Enterprise owner | Enterprise |
    | GHES | Org owner | Org: ___ | Org owner | EMU Org: ___ |
    | GHEC | Enterprise owner | Enterprise | Enterprise owner | EMU Enterprise |
    | etc. | | | | |

80. Are there any custom roles defined in the current GHEC enterprise? (Yes/No + list)  
    _Custom repository roles are available in GHEC and will need to be recreated in the EMU enterprise._

81. Are there repositories with direct user permissions (not managed through teams)? (Yes/No)  
    _NOTE: In EMU, best practice is to manage all access through IdP-synced teams. Direct user permissions should be converted._

82. Does DSX use the "base permission" setting at the org level (e.g., all members get Read on all repos)? (Yes/No + current setting per org)

---

## 13. Forks, Visibility, and Collaboration Model Changes Under EMU

> **Why this matters:** EMU imposes specific constraints on forking, repository visibility, and external collaboration that differ from standard GitHub Enterprise Cloud. Misunderstanding these leads to broken workflows.

83. Does DSX use forking as part of its development workflow (inner source / fork-and-PR model)? (Yes/No)
    - If yes, are forks within the same organization, or across organizations? ([Free text])  
    _NOTE: In EMU, users can only fork repositories to other organizations within the same enterprise. Forking to personal namespaces or outside the enterprise is not allowed._

84. How many forked repositories exist in the current environment? ([Number])  
    _NOTE: GEI does not migrate fork relationships. Forks are migrated as standalone repositories. Fork networks must be manually reestablished._

85. Are there any public repositories in scope? (Yes/No + count)  
    _NOTE: EMU enterprises cannot host public repositories. Public repos must either:_
    - _Remain in a non-EMU org_
    - _Be converted to private/internal_
    - _Be moved to a separate non-EMU enterprise_

86. Does DSX have open-source projects hosted on GitHub? (Yes/No)  
    _If yes, these cannot be hosted under the EMU enterprise. A strategy is needed._

87. Does DSX use outside collaborators today? (Yes/No + approximate count)  
    _NOTE: EMU does not support traditional outside collaborators. Options to evaluate:_
    - _Provision external users via the IdP (if feasible)_
    - _Use a separate non-EMU org for external collaboration_
    - _**Needs confirmation:** Check if the newer "outside collaborators for EMU" feature is available_

88. Does DSX currently have any internal-visibility repositories? (Yes/No)  
    _Internal visibility is supported in EMU and makes repos visible to all enterprise members._

---

## 14. Actions, Runners, Secrets, Variables, and CI/CD Dependencies

> **Why this matters:** CI/CD is the most common source of post-migration issues. Workflows may reference hardcoded URLs, old org names, or infrastructure that changes during migration. This section determines whether CI/CD migration should be treated as a separate workstream.

### CI/CD Migration Timing Decision

89. Will CI/CD migration happen at the same time as repository migration, or as a separate follow-on workstream? (Multiple choice)
    - [ ] Same time — workflows must work immediately after repo migration
    - [ ] Separate workstream — repos migrate first, CI/CD follows
    - [ ] Phased — critical pipelines migrate with repos, others follow
    - [ ] Undecided  

    _NOTE: **Recommendation:** Workflow/pipeline migration often needs to be treated as a separate workstream due to secrets rotation, runner re-registration, environment reconfiguration, and testing requirements. Plan accordingly._

90. Does DSX use GitHub Actions as its primary CI/CD? (Yes/No)
    - If no, what CI/CD systems are in use? ([List])
      - [ ] Jenkins
      - [ ] Azure DevOps Pipelines
      - [ ] CircleCI
      - [ ] GitLab CI
      - [ ] TeamCity
      - [ ] Other: _______________

91. If using non-GitHub CI/CD, do those systems authenticate to GitHub via OAuth, PATs, GitHub Apps, or SSH keys? ([Free text])  
    _All credentials pointing to old orgs/instances must be updated._

### GitHub Actions Specifics

92. How many repositories have GitHub Actions workflows? ([Number])

93. Do workflows reference actions from: (Yes/No for each)
    - [ ] `actions/*` (official GitHub actions)
    - [ ] GitHub Marketplace actions
    - [ ] Internal/private actions (in the same org or enterprise)
    - [ ] Actions pinned to SHA vs. tag vs. branch
    - [ ] Actions hosted on GHES (for GHES-source repos)

94. Do any workflows reference the GHES instance URL or old GHEC org names in hardcoded values? (Yes/No)  
    _These references must be updated post-migration._

95. Are there reusable workflows (called workflows) in use? (Yes/No)  
    _Reusable workflows reference the source org/repo — these references break after migration._

96. Are there composite actions hosted in internal repositories? (Yes/No)

### Runners

97. Does DSX use GitHub-hosted runners, self-hosted runners, or both? ([Free text])

98. Provide a self-hosted runner inventory: ([List])

    | Runner Name / Label | Runner Group | Org or Repo Level | OS / Architecture | Hosted On (VM, K8s, EC2, etc.) | Used By (repo/workflow) |
    |--------------------|--------------|--------------------|-------------------|-------------------------------|------------------------|
    |                    |              |                    |                   |                               |                        |

99. Are self-hosted runners registered at the enterprise, org, or repo level? ([Free text])

100. Are there runner groups with restricted access to specific repos or workflows? (Yes/No)

101. Do self-hosted runners need network access to internal systems (artifact stores, databases, deployment targets)? (Yes/No + details)

### Secrets and Variables

102. Provide a secrets and variables inventory (do NOT include secret values): ([List])

     | Secret/Variable Name | Level (Org / Repo / Environment) | Source Platform | Type (Secret / Variable) | Needs rotation? |
     |---------------------|----------------------------------|-----------------|--------------------------|-----------------|
     |                     |                                  |                 |                          |                 |

103. Are any secrets shared across multiple repositories via org-level secrets? (Yes/No)

104. Are there Actions environments configured with protection rules (required reviewers, wait timers, deployment branches)? (Yes/No + list)
     _NOTE: GEI does not migrate environment protection rules. These must be recreated._

---

## 15. Integrations and GitHub Apps

> **Why this matters:** GitHub Apps, OAuth apps, and webhooks that integrate with external systems will break if not re-registered and re-authorized in the new EMU enterprise. This is a common cause of post-migration incidents.

105. List all GitHub Apps installed across DSX's orgs: ([List])

     | App Name | Installed On (Org/Repo) | Source (GHES/GHEC) | Publisher | Purpose | Critical? |
     |----------|------------------------|--------------------|-----------|---------|-----------|
     |          |                        |                    |           |         |           |

106. List all OAuth apps authorized in DSX's environments: ([List])

107. Are there any custom-built GitHub Apps owned by DSX? (Yes/No + list)  
     _Custom apps must be re-created and re-registered in the EMU enterprise with new credentials._

108. Are there webhooks configured at the org or repo level that send events to external systems? (Yes/No + list destinations)

109. Does DSX use the GitHub API (REST or GraphQL) in custom tooling or scripts? (Yes/No)  
     _API URLs change from `ghes-instance.example.com/api/v3` to `api.github.com`. Org/repo references also change._

110. Does DSX use any third-party integrations that connect to GitHub? ([List])
     _Examples: Jira, Slack, PagerDuty, Datadog, SonarQube, Artifactory, Snyk, Terraform Cloud, ArgoCD._

     | Integration | Connects to GHES / GHEC / Both | Auth method (PAT, App, OAuth, webhook) | Owner |
     |-------------|-------------------------------|----------------------------------------|-------|
     |             |                               |                                        |       |

---

## 16. Developer Workflows and Local Authentication Impacts

> **Why this matters:** Developers interact with GitHub daily via Git CLI, IDE extensions, GitHub CLI, and PATs. EMU changes how authentication works locally — failing to prepare developers causes immediate productivity loss.

111. How do developers currently authenticate to Git for push/pull operations? (Multiple choice)
     - [ ] SSH keys
     - [ ] HTTPS with PAT
     - [ ] HTTPS with credential manager (GCM)
     - [ ] HTTPS with SAML-authorized PAT/SSH key
     - [ ] GitHub CLI (`gh auth login`)

112. Under EMU, developers will authenticate with their managed account. Has DSX communicated this change to developers? (Yes/No)

113. Do developers use the GitHub CLI (`gh`)? (Yes/No)  
     _`gh` must be re-authenticated against the new EMU account._

114. Do developers use GitHub Desktop? (Yes/No)

115. Are there shared service accounts or bot accounts that interact with Git? (Yes/No + list)  
     _Service accounts must be provisioned via SCIM as managed users, or replaced with GitHub App-based auth._

116. Do developers use `.gitconfig` settings that reference the GHES hostname? (Yes/No)  
     _Example: `insteadOf` URL rewrites, credential helpers scoped to the old hostname._

117. Do any developer tools or IDE plugins reference the GHES URL or old GHEC orgs? (Yes/No)

---

## 17. Security, Compliance, and Audit Requirements

> **Why this matters:** Regulatory, compliance, and security requirements can impose hard constraints on migration sequencing, data handling, access controls, and audit trail preservation.

118. What compliance frameworks apply to DSX? ([List])
     - [ ] SOC 2
     - [ ] ISO 27001
     - [ ] FedRAMP
     - [ ] HIPAA
     - [ ] PCI DSS
     - [ ] GDPR
     - [ ] Other: _______________

119. Are there data residency requirements that affect where GitHub data is stored? (Yes/No + details)  
     _GitHub Enterprise Cloud stores data in the US by default. Data residency for EU is available as a separate offering._

120. Is there a requirement to preserve audit logs from the source environments? (Yes/No)  
     _NOTE: Audit logs are not migrated by GEI. Export before decommissioning._

121. Does DSX currently stream audit logs to a SIEM or log management system? (Yes/No + destination)  
     _Audit log streaming must be reconfigured on the new EMU enterprise._

122. Are there IP allow list requirements for the new EMU enterprise? (Yes/No + IP ranges)

123. Does DSX require that secret scanning and/or code scanning be enabled from day one in the new environment? (Yes/No)

124. Are there specific repositories or orgs that require additional security controls (e.g., CODEOWNERS approval, signed commits, stricter branch protection)? ([List])

125. Does DSX have a vulnerability management SLA that requires Dependabot alerts to be active immediately post-migration? (Yes/No)

---

## 18. Large Files, LFS, Archives, and Repository Health

> **Why this matters:** Large repositories, LFS usage, and binary files can slow migration, exceed size limits, and cause failures. Identifying these early allows us to plan remediation.

126. Are there repositories exceeding 5 GB in total size (including history)? (Yes/No + list)  
     _GitHub recommends repositories stay under 5 GB. Repos over 10 GB may need history rewriting._

127. Does DSX use Git LFS? (Yes/No)
     - If yes, how many repositories use LFS? ([Number])
     - What is the total LFS storage used? (GB)
     - What LFS server is in use (GHES built-in, external)? ([Free text])

128. Are there repositories with large binary files committed directly (not via LFS)? (Yes/No)  
     _These repos may fail migration or cause performance issues. Consider BFG Repo-Cleaner or `git filter-repo` before migration._

129. Are there repositories where individual files exceed 100 MB? (Yes/No + list)  
     _GitHub has a hard 100 MB file size limit. Files over this must be moved to LFS or removed from history._

130. How many archived repositories exist? ([Number])
     - Should archived repos be migrated and re-archived in the destination? (Yes/No)
     - Or excluded entirely? (Yes/No)

131. Are there any repositories with corrupted history, force-pushed refs, or known integrity issues? (Yes/No)

---

## 19. Cutover Strategy and Downtime Tolerance

> **Why this matters:** The cutover approach (big bang vs. phased) directly affects risk, developer downtime, and the complexity of maintaining dual environments during transition.

132. What cutover strategy does DSX prefer? (Multiple choice)
     - [ ] Big bang — all repos migrate in a single window
     - [ ] Phased by org — one org at a time
     - [ ] Phased by team / business unit
     - [ ] Phased by criticality tier
     - [ ] Pilot first, then waves

133. What is the maximum acceptable downtime per repository during cutover? ([Free text])
     - [ ] Zero — must be seamless
     - [ ] 1–2 hours
     - [ ] 4–8 hours (overnight window)
     - [ ] 24 hours (weekend window)
     - [ ] Flexible

134. Will DSX implement a code freeze during cutover? (Yes/No + duration)

135. What days/times are preferred for cutover windows? ([Free text])  
     _Consider time zones for globally distributed teams._

136. Are there teams or repositories that must NOT be migrated during certain periods (e.g., release cycles, on-call rotations)? ([List])

137. Will DSX run both source and destination environments in parallel during transition? (Yes/No + expected duration)

138. How will DSX prevent pushes to the source repo after migration is initiated? ([Free text])
     - [ ] Archive the source repo
     - [ ] Remove write access
     - [ ] Disable the source repo
     - [ ] Other: _______________

---

## 20. Testing, Validation, and Rollback/Contingency Planning

> **Why this matters:** A dry run uncovers issues that would otherwise block production cutover. A rollback plan ensures DSX can recover if migration fails.

### GitHub Enterprise Importer (GEI) — Tooling Questions

139. Who will run GEI? ([Free text])
     - [ ] DSX internal team
     - [ ] GitHub Professional Services
     - [ ] DSX + GitHub jointly

140. Has DSX installed and tested the GEI CLI (`gh gei`)? (Yes/No)

141. What GEI roles and access are available? ([List])
     - [ ] GHES: Site admin or org owner on source
     - [ ] GHEC source: Org owner or migration roles
     - [ ] EMU destination: Org owner on target org(s)
     - [ ] PATs with required scopes created for source and destination

142. Will DSX use repo-by-repo migration or org-level migration? ([Free text])  
     _Org-level migration (GHEC source only) migrates all repos in an org at once. GHES sources require repo-by-repo migration._

143. Has DSX identified a blob storage location for migration archives (if using GHES source)? ([Free text])
     - [ ] AWS S3
     - [ ] Azure Blob Storage
     - [ ] Not yet decided  
     _GHES migrations use GEI to generate a migration archive that is uploaded to blob storage._

### Pilot and Waves

144. How many pilot repositories does DSX want to migrate first? ([Number])

145. What criteria define a good pilot repository? ([Free text])  
     _Recommendation: small, active, non-critical, with Actions workflows and branch protections — representative but low-risk._

146. Provide the proposed wave plan (or confirm if DSX wants GitHub to propose one): ([List])

     | Wave | Repos (count) | Source | Target Org | Planned Date | Notes |
     |------|---------------|--------|------------|--------------|-------|
     | Pilot |              |        |            |              |       |
     | Wave 1 |             |        |            |              |       |
     | Wave 2 |             |        |            |              |       |

### Validation

147. What does DSX consider a successful migration for a single repository? ([List])
     - [ ] All branches and tags present
     - [ ] All PRs (open and merged) present with comments
     - [ ] All issues present
     - [ ] Actions workflows execute successfully
     - [ ] Branch protections / rulesets in place
     - [ ] Team access verified
     - [ ] Integrations functional
     - [ ] Other: _______________

148. Will DSX perform automated validation (e.g., scripted checks), manual validation, or both? ([Free text])

### Mannequin Reclamation

149. Does DSX understand the mannequin reclamation process? (Yes/No)  
     _After GEI migration, contributions (issues, PRs, comments) are attributed to placeholder "mannequin" accounts. These must be reclaimed (mapped to real managed users) to restore attribution._

150. Who will be responsible for approving mannequin reclamation mappings? ([Free text])

151. Does DSX have a mapping of old GHES/GHEC usernames to new EMU usernames? (Yes/No)  
     _This mapping is needed for mannequin reclamation. Provide as a CSV._

### Rollback / Contingency

152. If a migration wave fails, what is DSX's rollback plan? ([Free text])
     - [ ] Developers revert to the source environment (source remains read-write)
     - [ ] Re-run migration after fixing issues
     - [ ] Accept partial migration and remediate in place
     - [ ] Other: _______________

153. What is the maximum time DSX is willing to spend troubleshooting a failed migration before invoking rollback? ([Free text])

154. Is there a "no-go" criterion that would cancel the entire migration? ([Free text])

---

## 21. Post-Migration Tasks

> **Why this matters:** Migration day is not the finish line. Post-migration tasks ensure the new environment is fully operational, secure, and adopted.

155. Post-migration checklist — confirm who will own each task: ([List])

     | Task | Owner | Target Completion |
     |------|-------|-------------------|
     | Mannequin reclamation | | |
     | Recreate org-level secrets and variables | | |
     | Recreate webhooks | | |
     | Reinstall GitHub Apps | | |
     | Reauthorize OAuth apps | | |
     | Re-register self-hosted runners | | |
     | Reconfigure audit log streaming | | |
     | Re-enable branch protections / rulesets | | |
     | Reconfigure IP allow lists | | |
     | Verify GitHub Advanced Security scans | | |
     | Update CI/CD integrations (Jenkins, etc.) | | |
     | Update developer local Git configs | | |
     | Update documentation and bookmarks | | |
     | Decommission GHES (when ready) | | |
     | Archive source GHEC orgs (when ready) | | |

156. What is DSX's plan for decommissioning the GHES instance after migration? ([Free text])
     - Planned decommission date: _______________
     - GHES will remain read-only for how long? _______________
     - Backup of GHES data will be retained for how long? _______________

157. What is DSX's plan for the existing GHEC enterprise/orgs after migration? ([Free text])

---

## 22. Training, Communications, and Support Readiness

> **Why this matters:** Developer adoption is the true measure of migration success. Without clear communication and training, support tickets spike and productivity drops.

158. Does DSX have a communication plan for the migration? (Yes/No)  
     _Should include: announcement, timeline, what changes for developers, FAQs._

159. What training does DSX plan to provide? ([List])
     - [ ] Written migration guide / FAQ
     - [ ] Live training sessions / office hours
     - [ ] Recorded video walkthroughs
     - [ ] Slack/Teams channel for migration support
     - [ ] None planned

160. Will DSX designate "migration champions" or "super users" per team to help with adoption? (Yes/No)

161. What is the support escalation path for migration issues? ([Free text])
     - Tier 1 (self-service / FAQ): _______________
     - Tier 2 (internal support team): _______________
     - Tier 3 (GitHub Support / Professional Services): _______________

162. Has DSX opened a GitHub Support ticket or engaged GitHub Professional Services for this migration? (Yes/No)

---

## 23. Risks, Assumptions, and Open Questions

> **Why this matters:** Explicitly documenting risks and assumptions early prevents misalignment and delayed discovery of blockers.

163. List any known risks or concerns about this migration: ([Free text])

164. List any assumptions DSX is making about the migration: ([Free text])

165. List any open questions DSX has for GitHub or the migration team: ([Free text])

166. Are there any organizational changes (mergers, acquisitions, reorganizations) expected during the migration timeline that could affect scope? (Yes/No + details)

---

## 24. Artifacts to Request from the Client

> **Action required:** DSX should provide the following documents and data exports to enable migration planning.

| # | Artifact | Format | Priority | Status |
|---|----------|--------|----------|--------|
| 1 | Repository inventory (all repos, all sources) | Spreadsheet (CSV/Excel) — see [column structure below](#appendix-recommended-repository-inventory-columns) | **Critical** | [ ] |
| 2 | Organization and team mapping (source → destination) | Spreadsheet | **Critical** | [ ] |
| 3 | IdP group mappings (IdP group → GitHub org/team) | Spreadsheet | **Critical** | [ ] |
| 4 | User mapping (old username → new EMU username) | CSV | **Critical** | [ ] |
| 5 | GHES version and topology details | Document or screenshot | **High** | [ ] |
| 6 | GHES site admin settings export | Screenshot or API export | **High** | [ ] |
| 7 | List of GitHub Apps installed (all orgs) | Spreadsheet | **High** | [ ] |
| 8 | List of OAuth apps authorized | Spreadsheet | **High** | [ ] |
| 9 | Self-hosted runner inventory | Spreadsheet | **High** | [ ] |
| 10 | Secrets and variables inventory (names only, no values) | Spreadsheet | **High** | [ ] |
| 11 | Webhook inventory (org and repo level) | Spreadsheet or API export | **Medium** | [ ] |
| 12 | List of critical third-party integrations | Spreadsheet | **High** | [ ] |
| 13 | Compliance requirements summary | Document | **High** | [ ] |
| 14 | Cutover constraints (blackout dates, freeze windows) | Calendar / document | **High** | [ ] |
| 15 | Current GHES audit log export | JSON / CSV | **Medium** | [ ] |
| 16 | Current GHEC audit log export | JSON / CSV | **Medium** | [ ] |
| 17 | Network diagram (if GHES is behind VPN/firewall) | Diagram | **Medium** | [ ] |
| 18 | Pre-receive hooks list and logic (GHES) | Document / scripts | **Medium** | [ ] |
| 19 | List of repositories using Git LFS | Spreadsheet | **Medium** | [ ] |
| 20 | Existing GitHub Enterprise Cloud enterprise policies | Screenshot or API export | **Medium** | [ ] |

---

## 25. Top 10 Risks to Validate Early

1. **SCIM provisioning not ready** — If SCIM is not configured and tested, no users can access the EMU enterprise. This is the #1 blocker.

2. **Outside collaborators have no EMU equivalent** — Every outside collaborator must be re-evaluated. If DSX relies on external contributors, a non-EMU org strategy is needed.

3. **Public repositories cannot exist in EMU** — Any public repo or open-source project needs a separate home. Migrating these into EMU will force them to private/internal.

4. **Mannequin reclamation backlog** — Without a username mapping file prepared in advance, post-migration attribution cleanup will be slow and painful.

5. **CI/CD breakage after migration** — Workflows referencing old org names, GHES URLs, or org-level secrets will fail. This is the most common post-migration incident.

6. **Pre-receive hooks have no GHEC equivalent** — All custom server-side enforcement logic must be rebuilt using rulesets or Actions-based checks.

7. **Git LFS storage and large repos** — Repos with large binaries or LFS objects can fail migration or exceed quotas. Must be inventoried and sized in advance.

8. **Existing personal GitHub accounts cause confusion** — Developers with personal GitHub.com accounts will now have a second, managed account. Without clear communication, developers will try to log in with the wrong account.

9. **Third-party integrations not reconfigured** — GitHub Apps, OAuth apps, and webhook endpoints authenticated against old orgs will stop working unless re-installed and re-authorized.

10. **GHES version too old for GEI** — If GHES is below version 3.4.1, GEI cannot run. Upgrading GHES first adds time and risk to the overall timeline.

---

## 26. Minimum Data Needed Before Creating the Migration Plan

Before the migration plan can be drafted, the following **must** be confirmed:

- [ ] GHES version confirmed (3.4.1+ minimum for GEI)
- [ ] Total repository count (GHES + GHEC)
- [ ] Total user count and IdP readiness
- [ ] EMU enterprise created and setup user configured
- [ ] IdP application (SSO + SCIM) configured and tested with at least one user
- [ ] OIDC vs. SAML decision finalized
- [ ] Organization structure for the destination EMU enterprise defined
- [ ] Repository inventory spreadsheet with criticality tiers provided
- [ ] Outside collaborator list and strategy decided
- [ ] Public repository list and strategy decided
- [ ] CI/CD migration timing decision made (same time vs. separate workstream)
- [ ] Username mapping file (old → new EMU username) prepared
- [ ] Cutover window preferences and blackout dates identified
- [ ] Pilot repository candidates nominated
- [ ] Blob storage for migration archives provisioned (for GHES sources)
- [ ] GEI PATs with required scopes generated for source and destination
- [ ] Compliance/regulatory constraints documented

---

## Appendix: Recommended Repository Inventory Columns

Use the following column structure when building the repository inventory spreadsheet:

| Column | Description | Example Values |
|--------|-------------|---------------|
| `source_platform` | Where the repo lives today | `GHES`, `GHEC` |
| `source_org` | Source organization slug | `dsx-platform` |
| `repo_name` | Repository name | `checkout-service` |
| `destination_org` | Target EMU organization | `dsx-emu-platform` |
| `visibility` | Current visibility | `public`, `private`, `internal` |
| `target_visibility` | Desired visibility in EMU | `private`, `internal` |
| `criticality_tier` | Business criticality | `Tier 1`, `Tier 2`, `Tier 3`, `Tier 4` |
| `repo_size_mb` | Total repo size in MB | `450` |
| `lfs_size_mb` | LFS storage size in MB | `1200` |
| `uses_lfs` | Does this repo use Git LFS? | `Yes`, `No` |
| `default_branch` | Default branch name | `main`, `master`, `develop` |
| `branch_count` | Number of branches | `15` |
| `open_prs` | Number of open pull requests | `3` |
| `total_prs` | Total pull requests (all states) | `892` |
| `open_issues` | Number of open issues | `12` |
| `has_actions` | Has GitHub Actions workflows? | `Yes`, `No` |
| `has_self_hosted_runners` | Uses self-hosted runners? | `Yes`, `No` |
| `has_environments` | Has deployment environments? | `Yes`, `No` |
| `has_branch_protections` | Has branch protection rules? | `Yes`, `No` |
| `has_rulesets` | Has repository rulesets? | `Yes`, `No` |
| `has_webhooks` | Has configured webhooks? | `Yes`, `No` |
| `has_github_apps` | Has GitHub Apps installed? | `Yes`, `No` |
| `has_packages` | Uses GitHub Packages? | `Yes`, `No` |
| `has_releases` | Has releases? | `Yes`, `No` |
| `has_wiki` | Has wiki content? | `Yes`, `No` |
| `has_pages` | Uses GitHub Pages? | `Yes`, `No` |
| `has_discussions` | Uses Discussions? | `Yes`, `No` |
| `has_projects` | Has linked Projects? | `Yes`, `No` |
| `is_archived` | Is the repo archived? | `Yes`, `No` |
| `is_fork` | Is the repo a fork? | `Yes`, `No` |
| `is_monorepo` | Is this a monorepo? | `Yes`, `No` |
| `has_submodules` | Uses Git submodules? | `Yes`, `No` |
| `last_push_date` | Date of last push | `2026-03-15` |
| `primary_language` | Primary programming language | `Java`, `Python`, `TypeScript` |
| `repo_owner_team` | Team or individual who owns this repo | `platform-team` |
| `repo_owner_contact` | Contact email for the repo owner | `team-lead@dsx.com` |
| `external_dependencies` | Key external system dependencies | `Artifactory, Jira DSX-123` |
| `migration_wave` | Assigned migration wave | `Pilot`, `Wave 1`, `Wave 2` |
| `migration_notes` | Any special considerations | `Large LFS, needs cleanup first` |
| `migrate` | Should this repo be migrated? | `Yes`, `No`, `Deferred` |

---

# DSX — First-Call Discovery Version (Abbreviated)

> **Purpose:** Use this condensed version during the initial discovery call. It captures the most critical information needed to scope the engagement and identify blockers early. The full questionnaire should be completed before detailed planning begins.

---

## A. Migration Overview

1. What are the primary business drivers for this migration? ([Free text])

2. Is there a hard deadline? (Yes/No + date)

3. Who is the executive sponsor and who are the key technical leads? ([Free text])

---

## B. Source Environment Summary

4. Confirm the source platforms: (Yes/No)
   - [ ] GitHub Enterprise Server (GHES)
   - [ ] GitHub Enterprise Cloud (GHEC)

5. What GHES version is currently running? ([Free text])

6. How many total organizations across both sources? ([Number])

7. How many total repositories across both sources? ([Number])

8. How many total users? ([Number])

---

## C. Destination — EMU Enterprise

9. Has the EMU enterprise been created? (Yes/No + slug)

10. What IdP will be used? ([Free text])

11. OIDC or SAML? ([Free text])

12. Is SCIM provisioning configured and tested? (Yes/No)

13. What is the planned org structure in the new enterprise? ([Free text])

---

## D. EMU-Specific Blockers

14. Are there any public repositories? (Yes/No + count)  
    _NOTE: EMU cannot host public repos._

15. Are there outside collaborators? (Yes/No + count)  
    _NOTE: EMU does not support traditional outside collaborators._

16. Does DSX use forking outside the enterprise? (Yes/No)  
    _NOTE: EMU restricts forks to within the enterprise._

17. Do developers have existing personal GitHub.com accounts? (Yes/No)  
    _NOTE: EMU creates separate managed accounts._

---

## E. CI/CD and Integrations

18. What is the primary CI/CD system? ([Free text])

19. Does DSX use self-hosted runners? (Yes/No + count)

20. Will CI/CD migration happen at the same time as repo migration or as a separate workstream? ([Free text])

21. List the top 5 most critical third-party integrations: ([List])

---

## F. Scale and Risk

22. Are there repositories exceeding 5 GB? (Yes/No + count)

23. Does DSX use Git LFS? (Yes/No)

24. Are there monorepos? (Yes/No + count)

25. Are there pre-receive hooks on GHES? (Yes/No)

---

## G. Migration Approach

26. Has DSX used GitHub Enterprise Importer (GEI) before? (Yes/No)

27. What cutover strategy does DSX prefer? (Big bang / Phased / Pilot first)

28. What is the downtime tolerance per repo? ([Free text])

29. Can DSX provide a repository inventory spreadsheet? (Yes/No + timeline)

30. Are there compliance or regulatory constraints that affect the migration? ([Free text])

---

## H. Immediate Next Steps (to fill in during/after the call)

| # | Action Item | Owner | Due Date |
|---|-------------|-------|----------|
| 1 | Provide repo inventory spreadsheet | DSX | |
| 2 | Confirm GHES version | DSX | |
| 3 | Confirm IdP and SCIM readiness | DSX | |
| 4 | Share org/team mapping | DSX | |
| 5 | Identify pilot repo candidates | DSX | |
| 6 | Share critical integration list | DSX | |
| 7 | Confirm public repo / outside collab counts | DSX | |

---

*End of document.*
