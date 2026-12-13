# How to Architect an Enterprise System That Satisfies Multiple Compliance Frameworks Without Implementing Each One Separately


## 1. The problem: Compliance becomes an engineering burden

Imagine building an enterprise AI platform that needs to operate across multiple countries and industries.

Depending on its customers, data, and business activities, it may need to address requirements from:

- GDPR — data protection and privacy.
- SOC 2 — security, availability, confidentiality, processing integrity, and privacy.
- ISO/IEC 27001 — information security management.
- ISO/IEC 27701 — privacy information management.
- HIPAA — protection of applicable US healthcare information.
- India's Digital Personal Data Protection Act — applicable personal data obligations.
- EU AI Act — applicable AI system obligations.
- NIST AI Risk Management Framework — AI risk management guidance.
- Other sector-specific, contractual, and jurisdictional requirements.

A common engineering mistake is to approach every framework as a separate implementation project.

For example:

1. Implement access control for SOC 2.
2. Implement another access-control mechanism for ISO 27001.
3. Build another audit-logging mechanism for HIPAA.
4. Add separate encryption mechanisms for GDPR.
5. Create separate evidence collection for every audit.

This creates duplicated engineering, inconsistent policies, operational complexity, and a larger attack surface.

But most frameworks are not asking us to build completely unrelated technical capabilities.

They often address overlapping objectives:

- Who can access sensitive information?
- How is access granted and revoked?
- Is sensitive information encrypted?
- Are security events recorded?
- Can incidents be detected and investigated?
- Is data retained only as long as permitted?
- Can an organization demonstrate that its controls work?

The architectural opportunity is to build these capabilities as shared, reusable controls.

**Instead of implementing every framework independently, build one control architecture that can satisfy multiple applicable requirements.**

---

## 2. The fundamental architectural principle: One control, multiple mappings

The first design decision is to separate three concepts:

1. **Regulatory requirements:** What a regulation, standard, contract, or framework expects.
2. **Security and operational controls:** What the organization actually implements.
3. **Evidence:** How the organization demonstrates that the control is implemented and operating effectively.

These are different layers.

Consider an access-control requirement.

Several frameworks may expect an organization to restrict access to sensitive information. The technical implementation might be one centralized identity and access-management system.

That implementation can provide:

- Single sign-on.
- Multi-factor authentication.
- Role-based access control.
- Attribute-based access control.
- Privileged access management.
- Session expiration.
- Access reviews.
- Centralized audit events.

Rather than building separate implementations, we build one capability and map it to all applicable requirements.

### The relationship

```text
                 REGULATORY FRAMEWORKS
       ┌──────────┬──────────┬──────────┬──────────┐
       │  GDPR    │  SOC 2   │ ISO 27001│  HIPAA   │
       └────┬─────┴────┬─────┴────┬─────┴────┬─────┘
            │          │          │          │
            └──────────┴────┬─────┴──────────┘
                            │
                  REQUIREMENT MAPPING
                            │
                  COMMON CONTROL CATALOG
                            │
          ┌─────────────────┼──────────────────┐
          │                 │                  │
       Identity          Encryption        Audit Logging
       & Access           Controls           Controls
          │                 │                  │
          └─────────────────┼──────────────────┘
                            │
                  SHARED IMPLEMENTATION
                            │
                  CONTINUOUS EVIDENCE
                            │
                   AUDIT & VERIFICATION
```

This is the foundation of a compliance-by-design architecture.

NIST SP 800-53 explicitly describes common, hybrid, and system-specific control implementation approaches. It also explains how shared controls can be inherited by multiple systems. Its crosswalks are useful for mapping controls, but NIST warns that mapped controls should not automatically be treated as equivalent.

Reference: https://csrc.nist.gov/Pubs/sp/800/53/r5/upd1/Final

---

## 3. The architecture: Build a centralized compliance control plane

The system should not contain separate compliance implementations scattered throughout every application.

Instead, introduce a shared governance and compliance control plane.

This control plane defines:

- What requirements apply.
- Which controls satisfy those requirements.
- Where those controls are implemented.
- How controls are verified.
- What evidence must be collected.
- What happens when a control fails.
- Who owns the control and approves exceptions.

The applications consume shared security and governance capabilities.

### Proposed architecture

```text
                        ENTERPRISE APPLICATIONS
             ┌──────────────┬──────────────┬──────────────┐
             │ AI Platform  │ SaaS Product │ Data Platform│
             └──────┬───────┴──────┬───────┴──────┬───────┘
                    │              │              │
                    └──────────────┼──────────────┘
                                   │
                      SHARED GOVERNANCE SDK
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
   Identity & Access          Data Protection            AI Governance
        │                          │                          │
   RBAC / ABAC              Encryption / DLP          Model Registry
   MFA / SSO                Classification            Model Risk
   Privileged Access        Retention                  Human Approval
        │                          │                          │
        └──────────────────────────┼──────────────────────────┘
                                   │
                       COMPLIANCE CONTROL PLANE
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
    Framework Mapper         Policy Engine            Risk Engine
          │                        │                        │
    Requirement Catalog       Policy-as-Code           Risk Register
    Control Crosswalks        CI/CD Enforcement         Exceptions
    Applicability Rules       Runtime Decisions        Remediation
          │                        │                        │
          └────────────────────────┼────────────────────────┘
                                   │
                         EVIDENCE MANAGEMENT
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
     Evidence Collector      Evidence Store          Audit Reports
          │                        │                        │
     Cloud Configurations    Immutable Records      Control Status
     CI/CD Results           Versioned Evidence      Framework Views
     Access Reviews          Integrity Metadata     Audit Exports
     Runtime Telemetry
```

The control plane should centralize governance logic without becoming a single point of failure for every application request.

For critical runtime security decisions, use local policy enforcement points, cached policy bundles, and fail-safe behavior appropriate to the risk. The central control plane can distribute policies, manage mappings, and collect evidence asynchronously.

---

## 4. Layer one: Build a unified control catalog

This is arguably the most important part of the architecture.

Do not begin by creating a separate implementation for each compliance framework.

Begin by identifying the actual security, privacy, and governance capabilities your organization needs.

Create a unified control catalog.

### Example control catalog

| Control ID | Control capability | Technical implementation |
|---|---|---|
| IAM-001 | Identity verification | Central identity provider |
| IAM-002 | Role-based access | RBAC / ABAC |
| IAM-003 | Multi-factor authentication | Identity provider MFA |
| DAT-001 | Data encryption at rest | Database and storage encryption |
| DAT-002 | Encryption in transit | TLS |
| DAT-003 | Data classification | Classification metadata |
| DAT-004 | Data retention | Retention policy engine |
| AUD-001 | Centralized audit logging | Audit event pipeline |
| AUD-002 | Log integrity | Append-only or tamper-evident storage |
| SEC-001 | Vulnerability management | Dependency and image scanning |
| SEC-002 | Secret management | Central secrets manager |
| IR-001 | Incident management | Incident response workflow |
| BCP-001 | Backup and recovery | Automated backup and restore tests |
| AI-001 | AI model governance | Model registry and approval |
| AI-002 | AI output evaluation | Evaluation and monitoring pipeline |
| AI-003 | Human oversight | Approval and escalation workflow |

Each control should have a stable identifier and a complete definition.

For example:

**IAM-002 — Role-Based Access Control**

- Objective: Ensure users can access only the resources and operations authorized for their role.
- Implementation: Central authorization service.
- Enforcement: API middleware and service-level authorization.
- Owner: Security Engineering.
- Verification: Automated authorization tests and periodic access reviews.
- Evidence: Policy version, test results, access-review records, and relevant audit events.
- Status: Implemented / Partially Implemented / Not Implemented / Not Applicable.

The control catalog becomes the single source of truth for technical control implementation.

---

## 5. Layer two: Build a framework mapping engine

Once the control catalog exists, introduce a framework mapping layer.

This layer connects external requirements to internal controls.

For example:

```text
Requirement: Restrict access to sensitive information
                    │
                    ▼
              IAM-002
          Role-Based Access
                    │
          ┌─────────┼──────────┐
          │         │          │
        SOC 2    ISO 27001   HIPAA
          │         │          │
          └─────────┼──────────┘
                    │
            Shared Implementation
                    │
              Shared Evidence
```

The mapping should be many-to-many.

One internal control can support several framework requirements. One framework requirement may also need several internal controls.

A practical data model might look like this:

```text
Framework
    └── Requirement
            └── RequirementControlMapping
                    └── InternalControl
                            ├── Implementation
                            ├── Verification
                            ├── Evidence
                            ├── Owner
                            └── Exceptions
```

### Example mapping record

```json
{
  "framework": "SOC 2",
  "requirement_id": "ACCESS-REQUIREMENT",
  "internal_control_id": "IAM-002",
  "mapping_type": "partial",
  "applicability": "applicable",
  "implementation_status": "implemented",
  "evidence_required": [
    "authorization-test-results",
    "access-review-records",
    "policy-version"
  ],
  "review_required": true
}
```

The mapping type matters.

A control may provide:

- Full coverage.
- Partial coverage.
- Supporting coverage.
- No coverage.

Never assume that because two frameworks discuss access control, one implementation automatically satisfies every detail of both.

The framework mapper must preserve the original requirement, scope, assessment criteria, and any additional obligations.

---

## 6. Layer three: Policy-as-Code

Documentation alone does not make an architecture compliant.

The organization needs to turn technical requirements into executable policies wherever possible.

This is where Policy-as-Code becomes important.

Instead of relying exclusively on manual reviews, define machine-verifiable rules.

Examples:

- Production databases must use encryption.
- Public storage buckets are prohibited unless an approved exception exists.
- Every production service must have an owner.
- Privileged accounts must use MFA.
- Sensitive data must not appear in application logs.
- Production deployments must pass vulnerability checks.
- Services handling regulated data must implement approved retention policies.

### Example policy

```yaml
policy:
  id: DAT-001
  name: Encryption At Rest
  description: >
    Production data stores must use approved
    encryption at rest.

  scope:
    environments:
      - production

    resources:
      - database
      - object_storage
      - persistent_volume

  enforcement:
    mode: deny

  conditions:
    encryption_enabled: true
    approved_key_management: true

  failure:
    action: block_deployment

  evidence:
    collect:
      - resource_configuration
      - policy_evaluation
      - timestamp
      - deployment_id
```

This policy can be evaluated during infrastructure provisioning and deployment.

### Where to enforce policies

| Stage | Enforcement |
|---|---|
| Architecture design | Architecture fitness functions |
| Development | Secure coding checks |
| Pull requests | Static analysis and policy checks |
| CI/CD | Dependency, image, and configuration scanning |
| Infrastructure deployment | Infrastructure policy validation |
| Runtime | Authorization and data-access policies |
| Operations | Continuous configuration monitoring |
| Audit | Evidence completeness and control verification |

Useful technologies include:

- Open Policy Agent (OPA).
- HashiCorp Sentinel.
- AWS Config.
- AWS Security Hub.
- Terraform policy checks.
- Kubernetes admission policies.
- CI/CD security scanners.

The exact technology is less important than having a consistent policy lifecycle: define, version, test, approve, distribute, enforce, and monitor.

---

## 7. Layer four: Evidence automation

This is where the architecture becomes significantly more valuable.

A control is not sufficiently demonstrated merely because someone says it exists.

An organization needs evidence that the control was implemented and operated effectively during the relevant period.

Consider the encryption control.

A manual compliance process might require an engineer to:

1. Open the cloud console.
2. Find the database.
3. Check its encryption configuration.
4. Take a screenshot.
5. Upload the screenshot.
6. Repeat this for other environments.
7. Repeat the process during the next audit.

This does not scale.

Instead, create an automated evidence pipeline.

### Evidence collection flow

```text
Cloud Infrastructure
       │
       ▼
Configuration Collector
       │
       ▼
Control Verification Engine
       │
       ├── PASS
       │     │
       │     ▼
       │  Evidence Generator
       │     │
       │     ▼
       │  Evidence Repository
       │
       └── FAIL
             │
             ▼
       Risk / Remediation
             │
             ▼
       Engineering Owner
```

For every verification event, record:

- Control ID.
- Resource ID.
- Environment.
- Verification result.
- Timestamp.
- Policy version.
- Evidence source.
- Evidence hash or integrity metadata.
- Responsible service or owner.
- Remediation status.

### Example evidence record

```json
{
  "evidence_id": "EV-10021",
  "control_id": "DAT-001",
  "resource": "production-postgres",
  "environment": "production",
  "result": "pass",
  "verified_at": "2026-12-13T10:30:00Z",
  "policy_version": "1.4.0",
  "source": "cloud-config-collector",
  "evidence_uri": "s3://compliance-evidence/EV-10021",
  "integrity_hash": "sha256:..."
}
```

Evidence should be versioned, access-controlled, retained according to the applicable requirements, and protected against unauthorized modification.

A screenshot is not always sufficient evidence. Prefer machine-readable configuration, signed verification results, system logs, access-review records, test outputs, and independently validated records where appropriate.

The evidence repository should support different audit views without requiring teams to collect the same evidence repeatedly.

---

## 8. Layer five: Continuous compliance monitoring

Compliance should not be a project completed once a year.

A system can pass an audit and become non-compliant the next day because someone changes a cloud configuration, adds a new integration, modifies permissions, or deploys an insecure service.

Therefore, compliance controls need continuous monitoring.

### Example

Suppose an engineer accidentally makes a production object-storage bucket publicly accessible.

The system should:

1. Detect the configuration change.
2. Identify the affected resource.
3. Identify the internal control associated with the resource.
4. Find all mapped framework requirements.
5. Generate a security event.
6. Notify the responsible owner.
7. Trigger remediation or containment according to policy.
8. Record the failure and its resolution as evidence.

The same control failure should not need to be independently rediscovered and documented for every framework.

It should be recorded once, then reflected in every relevant framework view.

### Compliance status model

Each control should have a continuously updated state:

- Compliant: Evidence supports the required control outcome.
- Non-compliant: A required control is failing.
- Partially compliant: Some required conditions are met.
- Not applicable: A documented applicability decision excludes the requirement.
- Awaiting evidence: Implementation may exist, but evidence is missing.
- Under review: Human assessment is required.

Do not equate missing evidence with a successful control.

---

## 9. Layer six: Make the architecture AI-aware

An enterprise AI platform introduces additional risks that traditional infrastructure controls do not completely cover.

The control catalog should include AI-specific governance capabilities.

Examples:

| AI control | Technical capability |
|---|---|
| Model governance | Model registry and approved model inventory |
| Model risk | Risk classification and assessment |
| Prompt security | Prompt-injection testing and input controls |
| Data protection | PII detection and sensitive-data handling |
| Output safety | Output validation and policy enforcement |
| Human oversight | Human approval for high-impact actions |
| Model evaluation | Versioned evaluation datasets and test results |
| Provider governance | Vendor and subprocessor inventory |
| AI observability | Model, prompt, tool, and workflow traces |
| AI incident management | AI-specific incident and escalation workflow |

For an AI agent system, compliance should not depend on the model following a system prompt.

A model is probabilistic. It can produce unexpected outputs.

Critical security and compliance decisions should be enforced by deterministic components outside the model.

For example:

```text
User Request
     │
     ▼
AI Agent / LLM
     │
     ▼
Proposed Tool Action
     │
     ▼
Deterministic Policy Engine
     │
     ├── Allowed ───────► Execute
     │
     ├── Denied ────────► Reject
     │
     └── Requires Review ► Human Approval
                                  │
                                  ▼
                              Execute
```

The AI model can propose an action, but the policy engine decides whether that action is permitted.

This is particularly important when agents can access personal data, update business records, issue refunds, approve transactions, or trigger external workflows.

---

## 10. The most important design decision: Shared, hybrid, and system-specific controls

Not every compliance requirement can be solved by a single shared technical implementation.

A mature architecture should classify controls into three categories.

### A. Common controls

Implemented centrally and inherited by multiple applications.

Examples:

- Central identity provider.
- Central secrets management.
- Centralized security monitoring.
- Organization-wide vulnerability management.
- Shared encryption standards.

### B. Hybrid controls

Partially implemented centrally and partially implemented by individual applications.

Example: Data retention.

The organization can provide a central retention policy engine, but each application must correctly classify its records, identify applicable retention periods, and execute deletion or preservation workflows.

### C. System-specific controls

Must be implemented for a particular product, business process, or regulatory context.

Examples:

- Healthcare-specific patient consent workflows.
- Financial transaction approval controls.
- Specific data-residency requirements.
- Sector-specific recordkeeping obligations.
- AI system transparency or human oversight obligations.

This distinction prevents a dangerous architectural assumption: that a centralized compliance platform automatically makes every application compliant.

The central platform should provide reusable capabilities. Individual systems remain responsible for their applicable obligations.

---

## 11. Data model: How to represent the entire compliance architecture

A practical implementation needs a traceability model.

The core entities could be:

```text
Framework
Requirement
ApplicabilityAssessment
Control
ControlMapping
ControlImplementation
Policy
PolicyVersion
Verification
Evidence
Risk
Exception
Remediation
System
Resource
Owner
Audit
```

The relationships should support this chain:

```text
Business Requirement
        │
        ▼
Regulatory Requirement
        │
        ▼
Applicability Assessment
        │
        ▼
Internal Control
        │
        ▼
Technical Implementation
        │
        ▼
Policy Enforcement
        │
        ▼
Verification
        │
        ▼
Evidence
        │
        ▼
Audit / Compliance Report
```

Every link should be traceable.

For example, if an auditor asks:

"How do you demonstrate that access to sensitive customer information is restricted?"

The system should be able to navigate from the relevant framework requirement to:

- The internal control.
- The authorization implementation.
- The active policy version.
- The relevant test results.
- The access-review evidence.
- Any exceptions.
- The responsible control owner.

This is the real value of architecture-level traceability.

---

## 12. CI/CD integration: Make compliance part of the engineering lifecycle

Compliance checks should run as part of normal software delivery.

A production deployment should not depend on an engineer remembering to manually check every security requirement.

A simplified pipeline:

```text
Developer Opens Pull Request
             │
             ▼
      Code Quality Checks
             │
             ▼
       Security Scanning
             │
             ▼
       Dependency Scanning
             │
             ▼
      Infrastructure Policy
             │
             ▼
       Architecture Tests
             │
             ▼
      Compliance Policy Gates
             │
       ┌─────┴─────┐
       │           │
      PASS        FAIL
       │           │
       ▼           ▼
    Deploy      Block / Review
       │
       ▼
  Runtime Monitoring
       │
       ▼
  Evidence Collection
```

Not every control belongs in a deployment gate.

For example:

- An exposed secret should block deployment.
- A missing mandatory authorization check should block deployment.
- A missing periodic access review may trigger an operational escalation.
- A policy exception may require documented approval.
- A requirement involving organizational training may require a human process rather than a code-level test.

The goal is to automate what can be objectively verified and assign explicit ownership for everything else.

---

## 13. What happens when a new compliance framework is introduced?

This is the real test of the architecture.

Suppose an enterprise already has an operational control catalog and evidence pipeline.

A new customer now requires an additional framework.

In a traditional implementation, the team might begin a separate compliance project.

In the proposed architecture:

1. Import the new framework's authoritative requirements.
2. Determine which requirements apply to the organization and product.
3. Map each requirement to existing internal controls.
4. Identify full, partial, and missing coverage.
5. Create new controls only where necessary.
6. Reuse existing implementations wherever they genuinely satisfy the requirements.
7. Add any framework-specific verification or evidence.
8. Generate a new framework-specific compliance view.

The existing identity, encryption, logging, monitoring, and vulnerability-management capabilities do not need to be rebuilt.

The work is primarily requirement analysis, mapping, gap remediation, and validation.

**Adding a framework should primarily expand the mapping and verification layer, not duplicate the infrastructure layer.**

---

## 14. What should never be automated blindly?

This architecture is not a compliance guarantee.

Some requirements cannot be established by infrastructure configuration or automated tests alone.

Examples include:

- Whether a regulation applies to a particular business.
- Whether a specific processing activity has a valid legal basis.
- Whether contractual obligations have been satisfied.
- Whether a data transfer is legally permitted.
- Whether a risk assessment is adequate.
- Whether a human oversight process is effective.
- Whether an auditor accepts the evidence.
- Whether an organization has fulfilled its management responsibilities.

These require legal interpretation, organizational decisions, documented procedures, and sometimes independent assessment.

The architecture should therefore distinguish between:

**Automated verification:** Machine-verifiable technical conditions.

**Human verification:** Decisions requiring accountable review.

**External assurance:** Independent audits, certifications, or regulatory assessments.

A good compliance system makes these responsibilities visible instead of pretending they can all be reduced to software checks.

---

## 15. Implementation roadmap

A practical engineering team should implement this architecture incrementally.

| Phase | What to build | Outcome |
|---|---|---|
| 1 | Requirement and applicability registry | Know what applies |
| 2 | Unified control catalog | One source of control definitions |
| 3 | Framework mapping engine | Reuse controls across frameworks |
| 4 | Policy-as-Code engine | Enforce technical requirements |
| 5 | Evidence collection pipeline | Generate reusable evidence |
| 6 | Continuous monitoring | Detect control failures |
| 7 | Audit and reporting layer | Framework-specific reporting |
| 8 | AI governance controls | Govern models, agents, and AI workflows |

Start with a limited set of high-value controls: identity, access, encryption, logging, secrets, vulnerability management, backups, and incident response.

Validate the architecture against one real framework and one actual product boundary before expanding it.

---

## 16. The final architecture principle

The objective is not to build a separate compliance system for every regulation.

The objective is to build an engineering platform where:

- Requirements are registered once.
- Applicability is assessed explicitly.
- Common controls are implemented centrally.
- System-specific controls remain with the product.
- Frameworks map to reusable controls.
- Policies are versioned and enforced.
- Evidence is generated continuously.
- Failures are tracked and remediated.
- Auditors can trace requirements to implementation and evidence.

The architecture can be summarized in one sentence:

**Implement the control once, enforce it consistently, verify it continuously, and reuse its evidence wherever the underlying requirement genuinely permits it.**

This is how compliance becomes an inherent property of the engineering lifecycle rather than a collection of separate projects.

The real achievement of a Principal Architect is not simply knowing every compliance framework. It is designing systems where governance, security, reliability, and compliance are built into the architecture from the beginning.

---

## References and further reading

1. NIST SP 800-53 — Security and Privacy Controls: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
2. NIST SP 800-53 control catalog and supporting resources: https://csrc.nist.gov/projects/risk-management/sp800-53-controls
3. NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
4. Google SRE Book: https://sre.google/sre-book/table-of-contents/
5. Open Policy Agent: https://www.openpolicyagent.org/docs/
6. Open Security Controls Assessment Language (OSCAL): https://pages.nist.gov/OSCAL/

## My learning notes

This article is part of my learning journey toward understanding enterprise AI systems architecture and technical governance.

I have been documenting my architecture learning, notes, and research here:

https://github.com/abhinavsharma-me/ai-architect

**Day 105 takeaway:** Architecture governance becomes scalable when requirements, controls, implementation, verification, and evidence are connected through one traceable engineering system.