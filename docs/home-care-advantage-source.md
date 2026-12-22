# HIPAA-Compliant AWS Server and Custom AI Voice Agent

**A Practice Execution Plan for Home Care Advantage**

*Prepared by Catalyst AI Institute — December 20, 2026*
*Status: Practice run (dry-run plan — no live deployment, no PHI processed)*

# Executive Summary

This white paper is a practice run. It is a complete, executable plan for deploying a HIPAA-compliant AWS environment and a custom AI voice receptionist for Home Care Advantage, a home care agency in Norfolk, Nebraska. Nothing was deployed, no protected health information (PHI) was processed, and no contract was signed. The document is a rehearsal of what Catalyst AI Institute would deliver on a live engagement, written so every step can be executed in the same order with the same evidence when the client says go.

## The product

Home Care Advantage's phones carry the business. Families call to schedule visits, check on a parent's care, and ask questions around the clock. The AI voice receptionist answers every call, answers FAQs from an owner-controlled file, books and confirms visits, triages urgent matters to on-call staff, and hands the owner a one-page daily short list. It is a receptionist, not a clinician: it never gives medical advice, never assesses eligibility, and escalates anything clinical to licensed staff.

## The constraint

The moment a call includes a name and a care relationship, it carries PHI. A home care agency is a covered entity under HIPAA, and Catalyst AI Institute becomes a business associate the moment it touches that data. Compliance is not a certification a vendor hands over. It is a chain of signed Business Associate Agreements (HCA to Catalyst, Catalyst to AWS, Vapi, Twilio, and every model, speech, and voice vendor in the path) plus a set of security controls the agency must build and prove it runs.

## The three decisions that matter most

1. **Voice platform.** Pilot on Vapi with its HIPAA add-on, owning the phone number and recordings, then re-quote a native AWS build once call volume and transcript quality are known. The managed platform is one compliance perimeter instead of five; the native build is ten to twenty-five thousand dollars of engineering with a six-to-twelve-month payback.
2. **Compute.** ECS Fargate, not EC2, and no Lambda on the voice path. No operating system to patch, no bastion host, no SSH keys. This removes an entire class of patching and hardening work a five-person office cannot staff.
3. **Compliance boundary.** Sign the AWS BAA at the organization level in AWS Artifact before a single byte of PHI lands, and treat every vendor in the PHI path as requiring its own signed BAA, with retention and breach-notification terms read out of the contract, not a sales call.

## The numbers

At 300 calls per month the deployment costs about $2,919 per month. At 1,000 calls it costs about $3,333. The Vapi HIPAA compliance add-on is $2,000 per month, which is 69 percent of the total at low volume. That single line is the negotiation surface, and it is the strongest argument for the eventual native AWS build, which cuts the voice line from roughly $2,150 to $35 per month.

## The risks

Prompt injection is the unsolved one. The agent can be talked into disclosing PHI to an unverified caller or fabricating care advice. It is mitigated with verification, field-level allowlists, and a red-team suite, not eliminated. And breach clocks run in series: Catalyst has 60 days to notify Home Care Advantage, which then has its own 60 days to notify individuals, so the real operating budget for investigation is far shorter than 60 days. The architecture treats loss of the vendor trust boundary as detectable, not silent.

## What is inside

Six sections. Section 1 fixes the legal floor (rules, PHI, BAA, shared responsibility). Section 2 is the reference architecture. Section 3 specifies the agent. Section 4 is the phased runbook. Section 5 is the cost model. Section 6 is the threat model and breach response.



---

## Table of Contents

1. Compliance Foundation
2. AWS Reference Architecture
3. AI Agent Design
4. Deployment and Execution Plan
5. Cost Analysis
6. Risk and Incident Response



---

# 1. Compliance Foundation

This section sets out the legal floor for the Home Care Advantage build. It is written for a practice run: the design is real, the deployment is not. Nothing below authorizes the processing of live patient data. The purpose is to fix the rules, the definitions, and the division of responsibility so that every later design decision can be traced back to a requirement rather than an assumption.

The short version: HIPAA is not a certification that a vendor passes to a customer. It is a set of duties that stay with the covered entity, spread to its business associates by contract, and land partly on AWS and partly on the builder. The voice agent does not change that structure. It only makes the boundary between who holds what data more important to draw precisely.

## 1. The Three Rules That Govern This Deployment

Home Care Advantage is a covered entity: a health care provider that transmits health information electronically in connection with a transaction covered by HIPAA ([45 CFR 160.103](https://www.ecfr.gov/current/title-45/section-160.103)). Catalyst AI Institute becomes a business associate the moment it creates, receives, maintains, or transmits protected health information on Home Care Advantage's behalf. AWS becomes a business associate of Catalyst in the same way. Since the HITECH Act, business associates carry direct liability for the Security Rule, not merely contractual exposure ([HHS, Summary of the Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)).

### 1.1 Privacy Rule

The Privacy Rule governs when PHI may be used or disclosed, and it gives patients rights over their records. It is the source of the minimum necessary standard, the authorization requirement for non-treatment uses, and the obligation to obtain satisfactory assurances from business associates in the form of a written agreement ([45 CFR 164.502](https://www.ecfr.gov/current/title-45/section-164.502), [164.504](https://www.ecfr.gov/current/title-45/section-164.504)). For this project the Privacy Rule does most of its work at the edges: what the agent may say to a caller who is not the patient, what it may store after a call ends, and what the daily short list may contain.

One current development matters. On November 16, 2026, HHS issued a final rule titled "HIPAA Privacy Rule: Changes to Support Coordinated Care and Individual Engagement and Reduce Regulatory Burdens." It shortens the time covered entities have to respond to access requests, confirms that the right of access includes receiving electronic PHI through a personal health app where the entity can produce it, revises fee rules, broadens permitted disclosures for care coordination and case management, and removes the requirement to make a good faith effort to obtain written acknowledgment of the Notice of Privacy Practices ([HHS, 2026 Privacy Final Rule](https://www.hhs.gov/hipaa/for-professionals/privacy/2026-privacy-final-rule/index.html)). Any queue or escalation path the agent hands to staff should be built to route access requests quickly, because the response clock just got shorter.

### 1.2 Security Rule

The Security Rule applies only to electronic PHI, and it is organized around three sets of safeguards plus two supporting sections. HHS describes it as flexible, scalable, and technology neutral, letting an entity choose measures appropriate to its size, structure, and risk ([HHS, Summary of the Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)). The general requirements are to ensure confidentiality, integrity, and availability of ePHI; protect against reasonably anticipated threats; protect against impermissible uses or disclosures; and ensure workforce compliance ([45 CFR 164.306](https://www.ecfr.gov/current/title-45/section-164.306)).

- **Administrative safeguards** ([45 CFR 164.308](https://www.ecfr.gov/current/title-45/section-164.308)): a documented risk analysis and risk management program, a designated security official, workforce authorization and training, access management, incident response, contingency planning, and evaluation. The risk analysis is the hinge on which every other decision turns.
- **Physical safeguards** ([45 CFR 164.310](https://www.ecfr.gov/current/title-45/section-164.310)): facility access controls, workstation use and security, and device and media controls. In a cloud deployment most of this is inherited from AWS, but the home care office, the staff laptops, and the phones that reach the agent are still in scope.
- **Technical safeguards** ([45 CFR 164.312](https://www.ecfr.gov/current/title-45/section-164.312)): access control with unique user identification, automatic logoff, encryption and decryption, audit controls, integrity controls, person or entity authentication, and transmission security.
- **Organizational requirements** ([45 CFR 164.314](https://www.ecfr.gov/current/title-45/section-164.314)) and **documentation** ([45 CFR 164.316](https://www.ecfr.gov/current/title-45/section-164.316)): business associate contracts, and policies, procedures, and records kept for six years.

Two mechanics are worth stating plainly. First, implementation specifications are either "Required" or "Addressable," and addressable does not mean optional. The entity must assess whether the specification is reasonable and appropriate, implement it if so, and if not, document why and implement an equivalent alternative ([45 CFR 164.306(d)](https://www.ecfr.gov/current/title-45/section-164.306)). Second, encryption at rest and in transit is addressable rather than flatly required under the current text ([45 CFR 164.312(a)(2)(iv), (e)(2)(ii)](https://www.ecfr.gov/current/title-45/section-164.312)). In practice it is not optional, for a reason that sits in the Breach Notification Rule: only unsecured PHI triggers notification, and PHI rendered unusable or unreadable through a method HHS specifies is not unsecured ([45 CFR 164.402](https://www.ecfr.gov/current/title-45/section-164.402)). AWS makes the same point: encryption plus access control is "a logical, if not necessary, requirement" ([AWS, HIPAA compliance for generative AI solutions on AWS](https://aws.amazon.com/blogs/industries/hipaa-compliance-for-generative-ai-solutions-on-aws/)).

### 1.3 Breach Notification Rule

A breach is the acquisition, access, use, or disclosure of PHI in a manner not permitted by the Privacy Rule that compromises security or privacy. It is presumed to be a breach unless the entity demonstrates a low probability that the PHI was compromised, based on a risk assessment of four factors: the nature and extent of the PHI, the unauthorized recipient, whether the PHI was actually acquired or viewed, and the extent of mitigation ([45 CFR 164.402](https://www.ecfr.gov/current/title-45/section-164.402)).

Discovery is the trigger, not confirmation. A breach is treated as discovered on the first day it was known, or would have been known with reasonable diligence, to any workforce member or agent other than the person who committed it ([45 CFR 164.404(a)(2)](https://www.ecfr.gov/current/title-45/section-164.404)). From that day the clock runs.

| Obligation | Who is notified | Deadline | Cite |
| --- | --- | --- | --- |
| Individual notice | Each affected individual, in writing | Without unreasonable delay, no later than 60 calendar days after discovery | [45 CFR 164.404](https://www.ecfr.gov/current/title-45/section-164.404) |
| Media notice | Prominent media outlets serving the State, for breaches involving more than 500 residents of that State | 60 calendar days | [45 CFR 164.406](https://www.ecfr.gov/current/title-45/section-164.406) |
| HHS notice, 500 or more individuals | Secretary of HHS, contemporaneously with individual notice | 60 calendar days | [45 CFR 164.408(b)](https://www.ecfr.gov/current/title-45/section-164.408) |
| HHS notice, fewer than 500 individuals | Log maintained and submitted to HHS | No later than 60 days after the end of the calendar year | [45 CFR 164.408(c)](https://www.ecfr.gov/current/title-45/section-164.408) |
| Business associate to covered entity | The covered entity | Without unreasonable delay, no later than 60 calendar days after discovery | [45 CFR 164.410](https://www.ecfr.gov/current/title-45/section-164.410) |

The practical consequence for this build is that Catalyst, as a business associate, has its own 60 day duty to notify Home Care Advantage, and Home Care Advantage then has 60 days from discovery to notify individuals. Those two clocks run in series, which means the real operating budget for investigation and containment is much shorter than 60 days. The BAA and the incident response plan must define who declares an incident, how quickly Catalyst notifies, and what information Catalyst must supply, because the covered entity's notice to individuals has required content ([45 CFR 164.404(c)](https://www.ecfr.gov/current/title-45/section-164.404), [HHS, Breach Notification Rule](https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html)).

## 2. PHI, ePHI, and the Line Between Identifiable and De-Identified

PHI is individually identifiable health information held or transmitted by a covered entity or business associate. "Health information" is information created or received by a health care provider, plan, clearinghouse, or similar entity that relates to the past, present, or future physical or mental health or condition of an individual, the provision of health care to an individual, or payment for that care ([45 CFR 160.103](https://www.ecfr.gov/current/title-45/section-160.103)). PHI excludes education records under FERPA, certain employment records held by a covered entity as employer, and records of people deceased more than 50 years. ePHI is the subset transmitted or maintained in electronic media.

Applied to Home Care Advantage, the following are all ePHI when they identify a person and relate to care or payment:

- A caller's name, phone number, and the fact that she is calling about her mother's aide schedule. The service relationship and the schedule reveal care.
- Call recordings, voicemail, and transcripts. Audio containing a name and a service question is ePHI, and so is the model output generated from it.
- The visit calendar, caregiver assignments, addresses, gate codes, and payer details.
- The daily short list the owner reads each morning.
- Incident notes, complaint logs, and text threads with family members.

The identifiers matter more than the diagnosis. A name and an address alone may not be PHI if nothing links them to health care, but in a home care operation almost every record links them, so the working assumption should be that customer data is PHI until proven otherwise. Individually identifiable health information is the broader term; the regulation's definition ties identifiability to whether the information identifies the individual or there is a reasonable basis to believe it can be used to do so.

De-identification is the one exit ramp. Health information is not individually identifiable only if it meets one of two methods in [45 CFR 164.514(b)](https://www.ecfr.gov/current/title-45/section-164.514):

1. **Expert determination.** A person with appropriate knowledge and experience in statistical and scientific principles applies them, determines that the risk is very small that the information could be used alone or in combination with other reasonably available information by an anticipated recipient to identify an individual, and documents the methods and results.
2. **Safe Harbor.** Remove all 18 categories of identifiers: names; geographic subdivisions smaller than a State (with a limited exception for the first three digits of a ZIP code where the underlying geographic unit has more than 20,000 people); all date elements except the year, and all ages over 89; telephone numbers; email addresses; Social Security numbers; medical record numbers; health plan beneficiary numbers; account numbers; certificate and license numbers; vehicle and device identifiers and serial numbers; URLs; IP addresses; biometric identifiers including voice prints; full face photographs; and any other unique identifying number, characteristic, or code. The entity must also lack actual knowledge that the information could be used to identify someone.

HHS publishes detailed guidance on both methods, including the small-cell rules, the re-identification code provisions, and the traps in free text ([HHS, Guidance Regarding Methods for De-identification](https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html)). Two points deserve emphasis. First, a code that allows re-identification must not be derived from the individual's information, and disclosure of the re-identification mechanism is itself a disclosure of PHI ([45 CFR 164.502(d)(2)](https://www.ecfr.gov/current/title-45/section-164.502)). Second, a third option exists that is often confused with de-identification: a limited data set, which strips direct identifiers but retains dates and city, State, and ZIP code and may be used only under a data use agreement ([45 CFR 164.514(e)](https://www.ecfr.gov/current/title-45/section-164.514)).

De-identification is a tool for analytics and model evaluation, not for the operating path. The agent answering the phone cannot do its job on de-identified data. Reports and aggregate measures sent outside the environment can be.

## 3. Minimum Necessary

The Privacy Rule requires reasonable efforts to limit PHI to the minimum necessary to accomplish the intended purpose, whether the entity is using it, disclosing it, or requesting it from another entity ([45 CFR 164.502(b)](https://www.ecfr.gov/current/title-45/section-164.502)). HHS summarizes the standard and its limits on its minimum necessary page ([HHS, Privacy Rule: Minimum Necessary](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/minimum-necessary-requirement/index.html)). The implementation specifications require the entity to identify the people or roles that need PHI and the categories each role needs, to limit access accordingly, to write policies for routine disclosures, and to apply criteria to non-routine ones ([45 CFR 164.514(d)](https://www.ecfr.gov/current/title-45/section-164.514)).

Minimum necessary does not apply to disclosures to or requests by a health care provider for treatment, disclosures to the individual, uses or disclosures under a valid authorization, disclosures to the Secretary, disclosures required by law, or uses and disclosures required to comply with HIPAA ([45 CFR 164.502(b)(2)](https://www.ecfr.gov/current/title-45/section-164.502)).

For an AI agent this is the most operationally demanding rule, because a language model will happily consume every field it is given. Minimum necessary should be encoded as a field-level allow list per intent, enforced at the tool layer rather than left to the prompt. A schedule change needs the patient's name, the visit window, the caregiver, and the address. It does not need diagnosis, medications, or payer. Call recordings retained for quality should be trimmed or redacted where the content is not needed. Logs should carry identifiers and error codes, not conversation text, and CloudWatch or equivalent stores should not become a second, unmanaged copy of the chart. AWS flags the same risk for logging and monitoring data ([AWS, HIPAA compliance for generative AI solutions on AWS](https://aws.amazon.com/blogs/industries/hipaa-compliance-for-generative-ai-solutions-on-aws/)).

The daily short list is a good test case. It is PHI, it is generated from PHI, and it should contain only the fields the owner needs to act: who called, what they wanted, what was done, what still needs a human. Anything the owner could not act on should not be on the list.

## 4. AWS's Shared Responsibility Model for HIPAA

AWS and the customer share security and compliance. AWS operates, manages, and controls the components from the host operating system and virtualization layer down to the physical security of the facilities. The customer manages the guest operating system including updates and patches, any application software installed on it, and the configuration of the security group firewall. For abstracted services such as Amazon S3 and Amazon DynamoDB, AWS runs the infrastructure, operating system, and platform, while the customer manages data, encryption options, asset classification, and IAM permissions ([AWS, Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)).

AWS divides controls into three groups: controls the customer fully inherits (physical and environmental), shared controls where each party implements its own side in its own context (patch management, configuration management, awareness and training), and controls that are solely the customer's responsibility (service and communications protection, or zone security). AWS states the same idea in one sentence: AWS manages security of the cloud, the customer is responsible for security in the cloud.

The sentence that matters most for this white paper is AWS's own: "Customers do not automatically inherit HIPAA compliance by using HIPAA eligible services. They must configure and implement controls within these services to achieve compliance" ([AWS, HIPAA compliance for generative AI solutions on AWS](https://aws.amazon.com/blogs/industries/hipaa-compliance-for-generative-ai-solutions-on-aws/), [AWS HIPAA Eligible Services Reference](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)).

| Control area | AWS | Catalyst AI Institute |
| --- | --- | --- |
| Physical facility access, environmental controls, hardware lifecycle | Manages | Inherits, and verifies through AWS Artifact reports |
| Virtualization layer, hypervisor, managed service infrastructure | Manages | Inherits |
| Guest OS and middleware on Amazon EC2, including kernel and package patching | Provides the platform | Patches, hardens, scans, and keeps an asset inventory |
| VPC design, subnets, security groups, route tables, network ACLs | Provides the controls | Designs and configures them, including private subnets and VPC endpoints |
| Encryption at rest and in transit | Provides AWS KMS and service encryption features | Turns them on, selects customer managed keys where warranted, sets key policies, and enforces TLS |
| Identity and access management | Provides IAM, IAM Identity Center, MFA support | Writes the permission model, enforces least privilege and MFA, reviews access, avoids long lived keys |
| Audit logging and monitoring | Provides CloudTrail and CloudWatch | Enables organization level trails, sets retention, monitors, alerts, and reviews |
| Data classification and PHI inventories | Provides tools such as Macie | Classifies data, maintains the PHI inventory and data flow map |
| Application code, prompt design, retrieval scope, agent permissions | Nothing | Design, test, and defend it, including input and output guardrails |
| Backup, restore, and contingency planning | Provides backup and replication services | Defines RPO and RTO, tests restores, documents the plan |
| Risk analysis, policies, workforce training, sanction policy | Trains AWS staff only | Writes, performs annually and on change, trains staff, keeps six years of records |
| Business associate agreements with downstream vendors | Signs its own BAA with the customer | Signs its own BAA with each subcontractor that touches ePHI |
| Breach detection, containment, and notification | Secures the infrastructure and reports incidents affecting it | Detects, contains, assesses, and notifies the covered entity within 60 days |

HHS has clarified how this division works in the cloud specifically. A cloud service provider is a business associate when it creates, receives, maintains, or transmits ePHI on a covered entity's or business associate's behalf, even if the data is encrypted and the provider holds no key. A covered entity that uses a cloud service to store or process ePHI without a BAA is in violation of the HIPAA Rules. The parties may allocate specific Security Rule responsibilities by contract, and HHS will consider that allocation in an investigation, but each party should confirm the division in writing ([HHS, Guidance on HIPAA and Cloud Computing](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html)).

That is the clean answer to the question "which controls does AWS handle?" AWS handles the security of the cloud plus the managed-service internals, and it hands the customer evidence through AWS Artifact. Catalyst handles everything that touches how this particular system holds, moves, or reveals data: identity, network, keys, logging, code, prompts, retention, and the humans who can get in.

## 5. The AWS BAA and HIPAA-Eligible Services

AWS offers one standard Business Associate Addendum. It is accepted through AWS Artifact, which also records which accounts are designated as HIPAA accounts. The designation can be applied across an AWS Organization, and the BAA can be reviewed, accepted, and tracked online at no additional charge ([AWS, Introducing the Self-Service Business Associate Addendum](https://aws.amazon.com/blogs/security/introducing-the-self-service-business-associate-addendum/); [AWS HIPAA Compliance FAQs](https://aws.amazon.com/compliance/hipaa-compliance/)).

Two operational rules follow from the BAA and from AWS's published guidance. First, ePHI may be created, received, processed, maintained, or transmitted only in services on the HIPAA Eligible Services list. Second, an AWS account can contain non-eligible services and still be a HIPAA account, provided those services do not process, store, or transmit ePHI. AWS's own example is resource tags used for FinOps: tagging APIs are not on the eligibility list, so ePHI should not be placed in tags. Amazon Q Developer is another: it is not designed to process ePHI, while Amazon Q Business is eligible ([AWS, HIPAA compliance for generative AI solutions on AWS](https://aws.amazon.com/blogs/industries/hipaa-compliance-for-generative-ai-solutions-on-aws/)).

The reference list, last updated December 9, 2026, covers more than 160 services. The services this architecture depends on are all on it ([AWS, HIPAA Eligible Services Reference](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)):

| Layer | Service | Status and notes |
| --- | --- | --- |
| Compute | Amazon EC2, AWS Lambda, Amazon ECS, AWS Fargate | Eligible. Fargate is listed for ECS and EKS engines only |
| Storage and data | Amazon S3, Amazon EBS, Amazon RDS, Amazon DynamoDB, Amazon OpenSearch Service | Eligible. RDS is listed for SQL Server, MySQL, Oracle, PostgreSQL, Db2, and MariaDB engines only |
| Network | Amazon VPC, Elastic Load Balancing, Amazon Route 53, AWS WAF | Eligible. VPC endpoints, a VPC feature, keep traffic to Bedrock and other services off the public internet |
| Security and keys | AWS KMS, AWS Secrets Manager, AWS CloudHSM, Amazon GuardDuty, AWS Security Hub CSPM, Amazon Macie | Eligible |
| Logging and audit | AWS CloudTrail, Amazon CloudWatch, Amazon CloudWatch Logs, AWS Config | Eligible |
| Voice and language | Amazon Connect Customer, Amazon Lex, Amazon Polly, Amazon Transcribe, Amazon Translate | Eligible. Connect Customer is the former Amazon Connect |
| Generative AI | Amazon Bedrock, Amazon Bedrock AgentCore, Amazon Comprehend Medical | Eligible |
| Integration | Amazon SNS, Amazon SQS, Amazon EventBridge, Amazon API Gateway, AWS Step Functions | Eligible. Amazon Pinpoint and End User Messaging is listed with exclusions for voice message capabilities and the WhatsApp channel |

On generative AI, the point is often misunderstood, so AWS addresses it directly. Amazon Bedrock is a HIPAA eligible service and the AWS BAA applies to its use. AWS states that a separate BAA with a third-party model provider is not needed for serverless third-party models in Bedrock, because each model runs in a deployment account operated by the Bedrock service team, so the processing is covered by the customer's agreement with AWS. Model provider terms remain a separate agreement between the customer and the provider and do not replace the AWS agreement. Some models retain inputs and outputs for a limited time for abuse detection, stored and processed by AWS and not shared with the model provider ([Amazon Bedrock FAQs, "Using Third-Party Models in Amazon Bedrock Under the AWS BAA"](https://aws.amazon.com/bedrock/faqs/)).

Three cautions belong next to that finding. Eligibility attaches to services, not to configurations, and excluded features are named in the list. Eligibility does not make a workload compliant. And the list changes, so it should be re-read at contract signature and again at each architecture review rather than treated as a one-time check.

## 6. Business Associate Agreements Beyond AWS

The BAA requirement is not special to cloud providers. Any person or entity that creates, receives, maintains, or transmits PHI on behalf of a covered entity or another business associate is a business associate, and that includes a subcontractor that does so on behalf of a business associate ([45 CFR 160.103](https://www.ecfr.gov/current/title-45/section-160.103)). A business associate must ensure that its subcontractors agree to the same restrictions and conditions, and must sign a BAA with each of them ([45 CFR 164.504(e)(2)(ii)(D)](https://www.ecfr.gov/current/title-45/section-164.504); [HHS, Summary of the Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)).

The conduit exception is the only real escape, and it is narrow. HHS states that the exception applies where the services are for transmission of ePHI with no storage other than temporary storage incident to transmission, and that a provider which maintains ePHI for the purpose of storing it is a business associate even if it cannot view the data ([HHS, Guidance on HIPAA and Cloud Computing](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html)). A voice platform that records calls, a transcription service that retains audio, and an observability vendor that keeps logs are not conduits.

For this design the BAA map looks like this.

| Vendor category | BAA needed? | Evidence and notes |
| --- | --- | --- |
| AWS | Yes, signed before any ePHI is stored | Standard AWS BAA accepted in AWS Artifact; covers HIPAA eligible services only ([AWS HIPAA Compliance](https://aws.amazon.com/compliance/hipaa-compliance/)) |
| Catalyst AI Institute, to Home Care Advantage | Yes | Catalyst is a business associate; the agreement must include the Privacy Rule and Security Rule required terms |
| Voice telephony or voice AI vendor, if used | Yes, if it records, transcribes, or stores call content | If instead the voice stack is Amazon Connect, Amazon Lex, Amazon Transcribe, Amazon Polly, and Amazon Bedrock inside the AWS account, the AWS BAA covers it and no separate voice BAA is required. This is a deliberate architectural choice that removes a vendor and a contract |
| LLM provider reached directly, outside Bedrock | Yes | OpenAI makes certain products available under a BAA, and for the API requires the organization to be provisioned with Modified Retention; eligibility is product and feature specific, and OpenAI publishes features that are expressly not covered ([OpenAI, HIPAA eligible products and functionality](https://help.openai.com/en/articles/20001069-hipaa-eligible-products-and-functionality)) |
| LLM provider reached directly, second example | Yes | Anthropic provides a BAA covering HIPAA ready services such as the first-party API and Enterprise plans, requires a Primary Owner to accept it and configure the organization, and excludes features and products including the Console, Cowork in the cloud, and certain beta features. Its published coverage table shows the Batch API, Files API, Skills API, Code Execution, and Web Fetch are not covered ([Anthropic, BAAs for Commercial Customers](https://privacy.claude.com/en/articles/8114513-business-associate-agreements-baa-for-commercial-customers)) |
| Monitoring, logging, or error tracking vendor | Yes, if it can receive PHI | Datadog states it will sign a BAA with customers that transmit ePHI through its HIPAA eligible services, and that customers remain responsible for configuring those services consistently with their BAA ([Datadog, HIPAA Compliance](https://docs.datadoghq.com/data_security/hipaa_compliance/)) |
| SMS, email, or notification vendor | Depends on storage | If message bodies are stored or logged, treat as a business associate and obtain a BAA. AWS SES and SNS are on the AWS eligibility list, which keeps messaging inside the existing BAA |
| Answering service, billing or clearinghouse, IT managed service provider, CPA, or attorney | Yes, when PHI is disclosed | The definition of business associate expressly includes legal, actuarial, accounting, consulting, management, administrative, and financial services when the service involves disclosure of PHI ([45 CFR 160.103](https://www.ecfr.gov/current/title-45/section-160.103)) |
| Scheduling, CRM, or practice management platform that holds client records | Yes | These hold the chart or the calendar, which is ePHI |

A BAA is not a liability shield and it is not boilerplate. The Security Rule requires the agreement to document satisfactory assurances, require the business associate to comply with the Security Rule, require it to flow the obligation down to subcontractors by contract, and obligate it to report security incidents including breaches ([HHS, Summary of the Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)). The Privacy Rule adds the permitted and required uses and disclosures, a prohibition on inconsistent uses, and obligations to make PHI available for access and amendment and to make its internal practices available to HHS ([45 CFR 164.504(e)](https://www.ecfr.gov/current/title-45/section-164.504)).

Two review habits matter more than the count of agreements. First, read the exclusions. Both LLM examples above publish feature-level carve outs, and an agent that quietly uses a non-covered endpoint has stepped outside the contract without anyone noticing. Second, read the retention and training terms. Whether a vendor retains prompts for abuse detection, trains on inputs, or deletes on a schedule determines whether the design can honor minimum necessary and data retention commitments.

There is also a design principle here. Every additional vendor that touches PHI adds a BAA, a security review, a subprocessor list, a breach notification path, and an offboarding task. An AWS native voice stack keeps the processing inside one BAA and one audit boundary. That is a compliance argument for the architecture, not just a convenience argument.

## 7. What This Means for the Home Care Advantage Build

- Sign the AWS BAA first, designate the accounts as HIPAA accounts, and confirm the designation in AWS Artifact before any test data that resembles PHI is loaded.
- Keep ePHI inside HIPAA eligible services. Use the eligibility list as a deployment gate and re-check it at each architecture review.
- Decide the vendor boundary early. A fully AWS native voice path means no separate voice BAA and no separate LLM BAA. Any direct LLM, observability, or telephony integration adds a contract and a review.
- Encode minimum necessary in code. Field allow lists per intent, scoped retrieval, redacted logs, and a daily list that contains only actionable fields.
- Treat encryption and MFA as defaults even though the current rule calls encryption addressable. It is the difference between a reportable breach and an incident, and it is where HHS's own proposal is heading.
- Write the risk analysis before the build, not after. It determines which safeguards are reasonable and appropriate, including the addressable ones, and it is the document an investigator reads first.
- Put the 60 day notification path in the BAA and the incident response plan, with a named person and a shorter internal target, because the covered entity's clock starts on discovery and runs in series with Catalyst's.
- Keep the paper trail for six years, including policies, the risk analysis, training records, access reviews, and BAA inventory.

## 8. Regulatory Watch

The Security Rule has not been meaningfully revised since the 2013 Omnibus Rule. HHS proposed a substantial update on January 6, 2025 (90 FR 898), covering mandatory multi-factor authentication, encryption of ePHI at rest and in transit, a technology asset inventory and network map, patch management, vulnerability management, a 72 hour restoration requirement for critical systems, and stronger verification of business associate safeguards ([Federal Register, HIPAA Security Rule to Strengthen the Cybersecurity of Electronic Protected Health Information](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information)). That proposal remains unfinalized. HHS moved it to its Long-Term Actions agenda with July 2027 as the anticipated date for final action ([Clark Hill, HHS Moves HIPAA Security Rule Overhaul to Long-Term Agenda](https://www.clarkhill.com/news-events/news/hipaa-security-rule-update-delayed-until-2027/)).

The design implication is not to wait. Controls that are cheap to build now and expensive to retrofit later, meaning MFA, key management, asset inventory, network documentation, logging, and tested backups, should go in the first release. If the rule is finalized, the deployment will already satisfy most of it. If it never is, the controls are still what an auditor and a patient's family would expect.

## Sources

- 45 CFR 160.103, definitions of PHI, ePHI, covered entity, business associate. https://www.ecfr.gov/current/title-45/section-160.103
- 45 CFR 164.306, Security standards general rules. https://www.ecfr.gov/current/title-45/section-164.306
- 45 CFR 164.308, administrative safeguards. https://www.ecfr.gov/current/title-45/section-164.308
- 45 CFR 164.310, physical safeguards. https://www.ecfr.gov/current/title-45/section-164.310
- 45 CFR 164.312, technical safeguards. https://www.ecfr.gov/current/title-45/section-164.312
- 45 CFR 164.314, organizational requirements. https://www.ecfr.gov/current/title-45/section-164.314
- 45 CFR 164.316, policies and documentation. https://www.ecfr.gov/current/title-45/section-164.316
- 45 CFR 164.402, breach definitions. https://www.ecfr.gov/current/title-45/section-164.402
- 45 CFR 164.404, notification to individuals. https://www.ecfr.gov/current/title-45/section-164.404
- 45 CFR 164.406, notification to the media. https://www.ecfr.gov/current/title-45/section-164.406
- 45 CFR 164.408, notification to the Secretary. https://www.ecfr.gov/current/title-45/section-164.408
- 45 CFR 164.410, notification by a business associate. https://www.ecfr.gov/current/title-45/section-164.410
- 45 CFR 164.502, uses and disclosures, minimum necessary. https://www.ecfr.gov/current/title-45/section-164.502
- 45 CFR 164.504, business associate contracts. https://www.ecfr.gov/current/title-45/section-164.504
- 45 CFR 164.514, de-identification, minimum necessary, limited data set. https://www.ecfr.gov/current/title-45/section-164.514
- HHS, Summary of the HIPAA Security Rule. https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html
- HHS, Guidance on HIPAA and Cloud Computing. https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html
- HHS, Guidance Regarding Methods for De-identification of PHI. https://www.hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification/index.html
- HHS, Breach Notification Rule. https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html
- HHS, Privacy Rule: Minimum Necessary. https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/minimum-necessary-requirement/index.html
- HHS, 2026 Privacy Final Rule. https://www.hhs.gov/hipaa/for-professionals/privacy/2026-privacy-final-rule/index.html
- AWS, HIPAA Eligible Services Reference. https://aws.amazon.com/compliance/hipaa-eligible-services-reference/
- AWS, HIPAA Compliance and FAQs. https://aws.amazon.com/compliance/hipaa-compliance/
- AWS, Shared Responsibility Model. https://aws.amazon.com/compliance/shared-responsibility-model/
- AWS, HIPAA compliance for generative AI solutions on AWS. https://aws.amazon.com/blogs/industries/hipaa-compliance-for-generative-ai-solutions-on-aws/
- AWS, Introducing the Self-Service Business Associate Addendum. https://aws.amazon.com/blogs/security/introducing-the-self-service-business-associate-addendum/
- Amazon Bedrock FAQs, third-party models under the AWS BAA. https://aws.amazon.com/bedrock/faqs/
- OpenAI, HIPAA eligible products and functionality. https://help.openai.com/en/articles/20001069-hipaa-eligible-products-and-functionality
- Anthropic, Business Associate Agreements for Commercial Customers. https://privacy.claude.com/en/articles/8114513-business-associate-agreements-baa-for-commercial-customers
- Datadog, HIPAA Compliance. https://docs.datadoghq.com/data_security/hipaa_compliance/
- Federal Register, HIPAA Security Rule to Strengthen the Cybersecurity of ePHI, proposed rule, 90 FR 898. https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information
- Clark Hill, HHS Moves HIPAA Security Rule Overhaul to Long-Term Agenda. https://www.clarkhill.com/news-events/news/hipaa-security-rule-update-delayed-until-2027/


---

# 2. AWS Reference Architecture

### Scope, assumptions, and shared responsibility

This section defines the reference AWS architecture for the account that hosts Home Care Advantage's voice agent backend: the service that receives signed webhooks from Vapi, books and reschedules visits, answers policy questions, triages urgent calls to on-call staff, and produces the owner's daily short list. The design is a plan for a dry run. Nothing described here has been deployed. It assumes roughly ten concurrent calls at peak, two to three thousand calls a month, three staff users, and one part-time administrator who is also the security owner.

The design assumes an executed AWS Business Associate Agreement (BAA) before any electronic protected health information (ePHI) is stored or processed, and separate BAAs with Vapi and any carrier it uses. AWS states that the services on the HIPAA Eligible Services list are eligible to create, receive, process, maintain, or transmit ePHI, and that a covered entity must not use them for protected health information without a BAA first [hipaa-list]. Every AWS service named in this design appears on that list: VPC, Elastic Load Balancing, AWS WAF, Amazon ECS, AWS Fargate (ECS and EKS engines only), AWS Lambda, Amazon RDS (PostgreSQL and MySQL engines named), Amazon S3, Amazon ElastiCache, AWS KMS, AWS Secrets Manager, AWS CloudTrail, Amazon CloudWatch, Amazon GuardDuty, AWS Config, AWS Backup, AWS Organizations, AWS Certificate Manager, AWS Private Certificate Authority, Route 53, Amazon ECR, Amazon SNS, Amazon SES, Amazon Inspector, AWS Security Hub CSPM, and AWS Systems Manager [hipaa-list]. Two exclusions on that list shape this design. Amazon Pinpoint and End User Messaging excludes voice message capabilities, so voice calls must not run through it. CloudFront excludes content delivery through embedded points of presence, so CloudFront is not used at all. Services that are not on the list are used only where they do not store or process ePHI, which is the allowance AWS describes on the same page [hipaa-list].

The telephone leg is the one part of the path outside the AWS boundary. Vapi terminates the call, runs speech recognition, the language model, and speech synthesis, then calls this backend. Vapi documents a HIPAA mode that is an organization-wide setting changing how call logs, recordings, and transcripts are handled, and restricting which model, voice, and transcriber providers may be used [vapi-hipaa]. That setting, the BAA, and the carrier leg are contractual controls this architecture cannot verify. The technical boundary assumed here is the signed HTTPS webhook at the load balancer, and the design is written so that loss of that trust assumption is detectable rather than silent.

Under the shared responsibility model AWS secures the cloud and the customer secures what it puts in the cloud. The Security Rule obligations for risk analysis, access management, audit controls, integrity, and transmission security remain with Home Care Advantage, and the BAA does not transfer them [hipaa-compliance].

### 1. Accounts, network, and VPC design

**Accounts.** AWS Organizations with all features enabled, four accounts. The management account holds only Organizations, billing, and IAM Identity Center. Log-archive holds CloudTrail, Config history, VPC flow logs, and ALB access logs. Security-tooling is the delegated administrator for GuardDuty, Security Hub, and Inspector. The workload account, hca-prod, holds the VPC, the service, and the data. A Security OU contains the first two accounts and a Workloads OU contains hca-prod, so service control policies attach at the OU. The management account holds no workloads and no ePHI, which matters because service control policies do not apply there [scp].

**Region.** us-east-2 (Ohio) as primary, chosen for latency to Nebraska and for a mature set of regional services. us-west-2 appears only as the destination for cross-region backup copies. A single-region posture is a deliberate phase 1 decision: the recovery objectives are met by Multi-AZ and by tested restores, not by a warm standby.

**VPC.** 10.20.0.0/16 in two Availability Zones, us-east-2a and us-east-2b, with three tiers in each.

| Tier | us-east-2a | us-east-2b | Holds | Route to internet |
| --- | --- | --- | --- | --- |
| Public | 10.20.0.0/24 | 10.20.1.0/24 | One ALB node, one NAT gateway | Through the internet gateway |
| Private app | 10.20.10.0/24 | 10.20.11.0/24 | Fargate tasks | Through NAT or a VPC endpoint |
| Private data | 10.20.20.0/24 | 10.20.21.0/24 | RDS primary in 2a, standby in 2b | None |

Each tier has one route table per Availability Zone. The data route tables carry only the local route and the S3 gateway endpoint, so a database subnet has no path to the internet at all. Public subnets hold nothing but ALB nodes and NAT gateways, and there are no EC2 instances anywhere in the design, so there is no host to patch and no bastion to defend.

**NAT gateways.** One per Availability Zone, each in the public subnet of its own zone with an elastic IP, so an Availability Zone failure does not remove egress for the surviving zone. At the published rate of $0.045 per hour in us-east-2, the pair costs about $66 a month before data processing at $0.045 per GB [vpc-pricing]. A single NAT gateway saves roughly half that and is the first cost lever to pull, at the price of making outbound calls, including calls to Vapi, dependent on one zone.

**VPC endpoints.** An S3 gateway endpoint attached to the app and data route tables, with an endpoint policy limited to the three buckets. It carries no hourly charge. Interface endpoints for KMS, Secrets Manager, CloudWatch Logs, ECR, SSM, and CloudWatch would keep AWS API calls, including every KMS decrypt, off the NAT path, but each endpoint costs about $0.01 per Availability Zone per hour, roughly $14.60 a month for a two-zone deployment, so the full set is a phase 2 item. Phase 1 uses the S3 gateway endpoint plus NAT. Traffic on both paths is TLS regardless.

**Security groups.** Three groups, all ingress default deny.

| Group | Inbound | Outbound |
| --- | --- | --- |
| sg-alb | 443 from 0.0.0.0/0; 80 from 0.0.0.0/0 for redirect only | 8443 to sg-app |
| sg-app | 8443 from sg-alb only | 5432 to sg-db; 443 to 0.0.0.0/0 for Vapi; 443 to the S3 prefix list; 443 to interface endpoints when added |
| sg-db | 5432 from sg-app only | None |

Egress is stated explicitly rather than left at allow all, so a compromised task cannot open arbitrary outbound ports. The default security group in the VPC is left with no rules and is never attached to anything.

**Network ACLs.** Three custom ACLs, one per tier, each applied to both availability zone subnets in that tier. They are stateless, so each rule needs the service port and the ephemeral range 1024 to 65535 in the return direction, and the rules must match on both subnets a packet traverses. The data ACL allows 5432 inbound from 10.20.10.0/23 only, ephemeral return traffic to the same range, and denies everything else. The app ACL allows 8443 from the public range, 5432 outbound to the data range, and 443 outbound for NAT egress. The public ACL allows 443 inbound from anywhere and the ephemeral return range.

Two honest caveats belong in the document. First, because NAT return traffic arrives on ephemeral ports from a public address, an app subnet ACL that blocks public ephemeral ports will break egress; this is exactly why the ACLs are coarse allowlists and the security groups carry the real service-to-service semantics. Second, a mismatch between the two subnets in a path fails closed and silently, which is the most common way a network ACL change causes an outage. The ACLs are therefore defined in Terraform, reviewed in a pull request like any other code change, and evaluated by the AWS Config managed rules for unrestricted network ACL ingress and egress.

**VPC Flow Logs.** All traffic, all three tiers, delivered to a CloudWatch Logs group encrypted with a KMS key and retained 90 days. Flow logs record source, destination, ports, and action, not payload, so they contain no PHI, but they do contain patient-facing IP addresses and are treated as sensitive. When VPC Encryption Controls is enabled, the flow log format adds the encryption-status field, which is the audit mechanism for the encryption statement made later in this section [vpc-encryption-controls].

**VPC Encryption Controls.** This is the newest and most useful control for the encryption question. In monitor mode it reports the encryption state of flows inside and across VPCs and adds an encryption-status field to flow logs with values of 0 for not encrypted, 1 for Nitro hardware encryption, 2 for application encryption, and 3 for both. In enforce mode the VPC refuses resources that would allow cleartext traffic inside the VPC boundary. Existing VPCs must be enabled in monitor mode first, and enforce mode accepts a short list of exclusions for resources whose traffic leaves AWS, including internet gateways, NAT gateways, and Lambda functions inside the VPC [vpc-encryption-controls]. The plan is monitor mode at launch, then enforce mode once the ALB, Fargate, and RDS path is confirmed encrypted and the two required exclusions, internet gateway and NAT gateway, are recorded. This is one reason the design avoids Lambda functions inside the VPC: it keeps the exclusion list at two entries and the enforce-mode posture clean.

**Administrative access.** No bastion, no VPN, no SSH keys. Interactive shell access to a task goes through ECS Exec over AWS Systems Manager, and session output is logged to S3 under a KMS key. Nothing in the VPC accepts administrative connections from the internet.

### 2. Edge layer: Route 53, Application Load Balancer, AWS WAF

**DNS and certificates.** A public hosted zone in Route 53, an A record for the API hostname aliased to the ALB, and an ACM public certificate validated by DNS and renewed automatically. No PHI, patient identifier, or internal hostname appears in DNS records or in certificate subject names.

**Load balancer.** An internet-facing Application Load Balancer in the two public subnets, with deletion protection on. The HTTPS listener on 443 uses the security policy ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09, which is the current console default and the policy AWS recommends: TLS 1.3 and TLS 1.2, forward secrecy, and hybrid post-quantum key exchange [alb-security-policies]. The port 80 listener exists only to redirect to 443. Invalid header fields are dropped, desync mitigation is set to the strictest mode, and the idle timeout stays at the default 60 seconds.

**Access logs.** ALB access logs go to a dedicated bucket. The service supports only SSE-S3 for access log delivery, which is why the log buckets are split rather than consolidated [alb-access-logs]. Access log records include the client IP and the request line, so no query string may ever carry PHI. Identifiers travel in the request body.

**Target group.** Protocol HTTPS, port 8443, target type IP, deregistration delay 30 seconds. The task presents a certificate issued by AWS Private Certificate Authority, which is on the HIPAA eligible list [hipaa-list], and the target group is configured with the matching CA bundle so the load balancer validates the task certificate. The load balancer to task hop is therefore TLS, not merely encrypted inside the VPC. Health checks hit a health endpoint that returns 200 with no PHI and no database query beyond a trivial connectivity check.

**Mutual TLS.** An Application Load Balancer supports mutual TLS against a trust store in S3 [alb-mtls]. If Vapi offers client certificates for webhook delivery, this is the strongest available control because it authenticates the caller before a request reaches the application. If Vapi does not, the design relies on HMAC signature verification over the raw body with a shared secret held in Secrets Manager, a five minute timestamp tolerance, and an idempotency key on each event so that a redelivered message is a no-op. These are not either-or: mTLS can be added later without changing the application.

**AWS WAF.** A web ACL associated with the load balancer, carrying four AWS managed rule groups (common rule set, known bad inputs, SQL injection, and the IP reputation list) plus a rate-based rule. Voice webhooks are bursty and arrive from a small number of vendor addresses, so the rate-based rule is scoped to the non-webhook paths and set generously on the webhook path. A naive per-IP limit will page the owner at 9 a.m. when five calls arrive in the same minute. Oversize body handling must be set to continue for the webhook path, because the common rule set inspects only the first 8 KB of a body and a transcript payload easily exceeds that. New rules are deployed in count mode for two weeks, reviewed, then switched to block, which is standard practice and is the only way to tune rules against real traffic without an outage.

AWS WAF is on the HIPAA eligible list [hipaa-list]. Logs go to CloudWatch Logs encrypted with a KMS key, with authorization and cookie headers redacted, and the logged fields are reviewed so that no query string or body field carries PHI. WAF logging can also target S3 or Firehose if the retention needs change [waf-logging].

WAF is not authentication. The webhook handler verifies the signature over the raw body, rejects timestamps outside tolerance, validates the payload against a schema, and caps the payload size independently of the WAF limit.

**Exposure.** In phase 1 the only public routes are the webhook endpoint and the health check. There is no public dashboard. The owner's daily list is delivered by email. When a dashboard is added, it sits on its own listener behind Amazon Cognito with multi-factor authentication and its own web ACL, which removes an entire class of credential stuffing and session attacks from the first release. The daily list itself is written to minimum necessary content: patient initials or a short identifier, visit time, and the action needed, with the full detail available in the system of record. Amazon SES is on the HIPAA eligible list [hipaa-list], but email leaves the AWS boundary once it is delivered, so the content of the message is a policy decision as much as a technical one.

### 3. Compute: EC2 versus ECS Fargate versus Lambda

| Criterion | Amazon EC2 | AWS Fargate | AWS Lambda |
| --- | --- | --- | --- |
| Operating system | Customer patched, plus agents and kernel | None | None |
| Scaling unit | Instance, minutes | Task, about a minute | Invocation, milliseconds |
| Cold start | None | Image pull and start, absorbed by minimum tasks | Hundreds of milliseconds, longer when VPC attached |
| Database connections | Pool per instance | Pool per task | One per invocation unless a proxy is used |
| Long running work | Yes | Yes | 15 minute limit |
| Fixed monthly floor | Instance hours, 24 by 7 | Task hours, 24 by 7 | Zero at idle |
| Debugging | Full host access | Exec and logs | Logs and traces |
| HIPAA eligibility | Yes | Yes, ECS and EKS engines only | Yes |

**Recommendation: AWS Fargate for the voice agent backend.** Four reasons, in order of weight.

1. There is no operating system to patch. The same part-time administrator who owns security cannot also run an AMI pipeline, kernel patching, and endpoint agents for one workload. Fargate removes that entire obligation, and it is on the HIPAA eligible list for the ECS engine [hipaa-list].
2. A warm task holds an established TLS connection and a database connection pool. A tool call from Vapi has a hard latency budget, and the caller hears every hundred milliseconds. A cold start plus a fresh PostgreSQL connection handshake is precisely the tail latency the caller notices.
3. One container image can run in CI, locally, and in production. There is a single deployable artifact to review and a single set of IAM permissions to audit.
4. The service is small enough that the Fargate cost premium over EC2 is a few dollars a month at this size, and the premium buys the patching and host hardening the team would otherwise have to do.

**No EC2.** EC2 is eligible and would be the cheapest way to run a single always-on process, but the patching, hardening, instance-level monitoring, and SSH or Session Manager access model are not sustainable with the available staff. If EC2 were chosen later, the minimum would be immutable AMIs built by a pipeline, no inbound access, encrypted EBS volumes under a customer managed key, and IMDSv2 enforced. The architecture deliberately avoids needing any of that.

**No Lambda on the voice path.** Lambda is cheaper at idle, but a VPC-attached function adds cold start latency, needs a connection proxy to avoid exhausting Amazon RDS connections during a call spike, and appears as an exclusion in VPC Encryption Controls enforce mode [vpc-encryption-controls]. Lambda remains in the architecture only for glue that does not need the database.

**Scheduled work runs as ECS scheduled tasks.** The daily short list, appointment reminders, and transcript post-processing use the same image, the same task role, and the same VPC placement as the API. This keeps one deployable artifact and one permission set, and it keeps the VPC free of Lambda functions so that enforce mode needs only the two unavoidable network exclusions. If the team later prefers Lambda for a particular job, that job should either not need the database or the team should accept the exclusion deliberately.

**Service configuration.**

| Setting | Value | Reason |
| --- | --- | --- |
| Desired count | 2, spread across both zones | Survives one zone failure during a deployment |
| Launch type | Fargate On-Demand only | Spot reclaims capacity mid-call |
| Task size | 0.5 vCPU, 1 GB memory | Ample for webhook and JSON work |
| Autoscaling | 2 to 6 tasks, target tracking on ALB requests per target and CPU at 70 percent | Follows call volume |
| Deployment | Circuit breaker with rollback, minimum healthy 100 percent, maximum 200 percent | A bad image reverts without paging |
| Task role | Application permissions only | See the IAM section |
| Execution role | ECR pull, log writes, read of two named secrets | Keeps secret access off the task role |
| Image | Immutable tags, scan on push, Inspector enhanced scanning | No latest tag in production |
| Ephemeral storage | Platform 1.4.0 or later, AES-256 encrypted, customer managed key optional [fargate-ephemeral] | Nothing writes PHI to local disk |
| Shell access | ECS Exec over Systems Manager, session logging on | No SSH, no inbound port except 8443 |

Secrets are injected as environment variables by the execution role, so the application process never holds AWS credentials beyond its task role and never reads the database password from a file. Application logs are structured JSON carrying a request ID, a call ID, and an outcome, with patient identifiers excluded at the logger. Redaction in the logger is a code review item, and the CloudWatch Logs data protection policy described below is the backstop for the day someone forgets.

**Lambda, where it remains.** Event glue outside the VPC, such as a small function that formats a GuardDuty finding for notification, with a KMS encrypted environment, reserved concurrency capped, and no VPC attachment so it cannot reach the database. This is a convenience, not a load-bearing part of the voice path.

### 4. Data layer

**Engine choice: Amazon RDS for PostgreSQL.** PostgreSQL is chosen over MySQL for row level security, which lets one database serve the application, a read-only reporting role, and the owner's queries with per-row rules rather than only WHERE clauses in application code; for JSONB with GIN indexes, which suits call and visit metadata that changes shape; and for partial indexes and generated columns. Version 16 or later, because RDS for PostgreSQL 16 and later supports TLS 1.3 [rds-pg-ssl].

**Instance design.** db.t4g.medium, Multi-AZ DB instance with one synchronous standby, gp3 storage starting at 100 GiB with autoscaling to 500 GiB, automated backups retained 35 days, deletion protection on, a final snapshot on delete. Monitor the CPU credit balance on the burstable class; if the voice path starts to burst above the baseline, move to a non-burstable class before adding read replicas.

**Encryption at rest.** RDS encrypts storage, logs, automated backups, snapshots, and read replicas with AES-256 under a KMS key [rds-encryption]. This design uses a customer managed key, not the aws/rds AWS managed key, because the AWS managed key cannot be scoped by a key policy, rotates annually on a schedule the customer cannot change, and cannot be shared across accounts for backup copies. Two facts make this a design-time decision rather than a later optimization: encryption cannot be turned on for an existing instance, and the KMS key of an existing encrypted instance cannot be changed. Both require a blue/green deployment, a snapshot restore, or a read replica [rds-encryption].

**Encryption in transit.** rds.force_ssl set to 1 in a custom parameter group, which rejects non-TLS connections. The default is on for PostgreSQL 15 and later, but the parameter group is still set explicitly so the posture does not depend on a version default [rds-pg-ssl]. ssl_min_protocol_version is set to TLSv1.3, with a fallback to TLSv1.2 only if a client cannot negotiate 1.3. The application connects with sslmode=verify-full and the RDS global certificate bundle, so the server is authenticated and not merely the channel encrypted. The rds-ca-rsa2048-g1 certificate authority rotates the server certificate automatically, which removes the annual manual certificate swap [rds-ssl].

**Credentials and roles.** The master password lives in Secrets Manager and rotates on a 30 day schedule using the managed rotation function; the application reads the current secret when a task starts. Application roles are separate: a read-write role with no DDL, a reporting role with SELECT on views only, and a migration role used only by the deployment pipeline. No application role is a superuser and none can read the audit table directly. IAM database authentication is available later to remove the password entirely; it is not required in phase 1.

**Backups.** RDS automated backups provide point in time recovery for 35 days. AWS Backup takes independent snapshots and copies them cross-account and cross-region, described in the observability section. Restores are tested quarterly, because an untested backup is a hope rather than a control.

**PHI handling in the schema.** The minimum necessary standard, applied literally. Transcripts and recordings live in S3, not in the database; the database stores a pointer, a structured summary, the visit and schedule records, and an append-only audit table with a trigger that rejects UPDATE and DELETE. The voice agent works from a surrogate key rather than a name or date of birth. If a Social Security number or Medicare identifier is ever required, it is encrypted in the application with a KMS key before insert, not with pgcrypto using a key that sits in the same database. Queries are parameterized, so literal values do not appear in the PostgreSQL log or in Performance Insights. That last point is worth stating to reviewers: Performance Insights records SQL text and wait events and is readable by anyone with console access, so a query built by string concatenation would quietly put PHI into a monitoring system that has no BAA relevance and no retention policy.

**S3.** Three buckets, each with Block Public Access on all four settings, versioning on, and a bucket policy that denies any request where aws:SecureTransport is false.

| Bucket | Contents | Encryption at rest | Additional controls |
| --- | --- | --- | --- |
| hca-prod-phi | Transcripts, summaries, generated letters | SSE-KMS, customer managed key, bucket key enabled | Policy denies unencrypted PUT and restricts access to the task role through the VPC endpoint; lifecycle to Glacier Instant Retrieval at 90 days |
| hca-prod-logs | CloudTrail, VPC flow logs, Config history, session logs | SSE-KMS, customer managed key | Services write, nobody deletes; separate key and policy |
| hca-prod-alb-logs | Load balancer access logs | SSE-S3 | Required: the load balancer supports only SSE-S3 for access logs [alb-access-logs] |

SSE-KMS rather than the default is a deliberate choice. S3 has encrypted new objects with SSE-S3 by default since January 5, 2023 [s3-default-encryption], but the default grants no key policy, no separate rotation schedule, no per-key audit trail of decrypt calls, and no way to deny access by key. Default encryption is a floor, not a control. Bucket keys reduce the number of KMS requests and the associated cost on the busier buckets [s3-default-encryption].

Lifecycle transitions objects to Glacier Instant Retrieval and expiry is set by Home Care Advantage's retention policy, not by the vendor. Object Lock is available if the retention policy requires immutable records; it is not enabled by default, because it blocks correction of records the client may be legally required to amend. HIPAA requires documentation to be retained for six years [ecfr-316]. Retention of the clinical record itself is set by Nebraska law and by payer contracts, which is a decision for Home Care Advantage and its counsel; the architecture can hold either for seven years or longer.

**ElastiCache: not in phase 1.** A cache would buy a shared low latency store for call session state, rate limit counters, and frequently asked question responses. At ten concurrent calls and two tasks, the same data fits in process memory with a small least-recently-used cache, and a rate limit can be enforced with a conditional write in the database. Adding a cache means a second encrypted data store, a second set of key permissions, a second audit surface, and a fixed monthly cost, for a latency gain this volume will not show. Revisit when any one of these is true: p95 database time for a tool call exceeds 300 milliseconds, sustained concurrency passes twenty calls, or the service scales past four tasks and needs shared rate limit counters. If a shared time-to-live store is needed sooner than that, Amazon DynamoDB with TTL and a customer managed key is a lighter operational choice than a cache cluster, since there is no cluster to size or fail over. If ElastiCache is added, it is on the HIPAA eligible list [hipaa-list] and must run with encryption in transit, encryption at rest, and an auth token stored in Secrets Manager. No cache node should hold a transcript or a full patient record; cache what the workflow needs for seconds, not what the record of truth needs for years.

### 5. KMS key hierarchy and rotation

AWS KMS holds root key material in hardware security modules validated to FIPS 140-3 Security Level 3 [kms-fips]. Customer managed keys do not encrypt data directly: each service asks KMS for a data key, encrypts objects or volumes with that data key, and stores the encrypted data key alongside the ciphertext. That envelope structure is why one KMS key can protect millions of objects without being used directly on each one. KMS keys are regional, which matters for cross-region backup copies, because the destination region needs its own key [rds-encryption].

| Key alias | Protects | Rotation | Notes |
| --- | --- | --- | --- |
| hca-prod-rds | RDS storage, logs, automated backups, snapshots | 180 days | RDS creates a grant; the application needs no decrypt permission for the database |
| hca-prod-phi | The PHI bucket | 180 days | Decrypt scoped by encryption context to that bucket ARN |
| hca-prod-logs | CloudTrail, CloudWatch Logs, VPC flow logs, session logs | 365 days | Service principals named in the key policy |
| hca-prod-backup | AWS Backup vault and cross-account copies | 365 days | Separate key so the restore path survives an incident on the production keys |
| hca-prod-secrets | Secrets Manager secrets | 365 days | Read by the execution role only |

**Key policies.** Five decisions matter more than the table.

1. No single key protects everything. Separate keys limit blast radius and let the backup key be readable by the restore role without granting that role anything in production.
2. The key policy names the roles that use the key rather than delegating to the account root. A policy that grants kms:* to the account root turns every IAM policy in the account into a potential grant, which makes the key policy a formality instead of a control. Naming roles is more administration and is the point of the exercise.
3. Service principals are named explicitly: cloudtrail.amazonaws.com for the trail key, logs.us-east-2.amazonaws.com for log groups, backup.amazonaws.com for the vault. Amazon RDS receives a grant when the instance is created, so the application itself never holds kms:Decrypt for the database. That permission is commonly granted by habit and is not needed.
4. A small key administration role in the security account can rotate and edit policy. A break-glass role can do the same with multi-factor authentication and an approval. Every other principal is denied kms:ScheduleKeyDeletion, kms:DisableKey, and kms:PutKeyPolicy, and service control policies back this up. Deletion has a 7 to 30 day waiting period, the last safety net before data is unrecoverable.
5. S3 decrypt permission is scoped with the encryption context condition on the bucket ARN, so a role that can decrypt objects in one bucket cannot decrypt another's. CloudTrail records every decrypt call, so key use is auditable and unused permissions show up as absent calls in the trail.

**Rotation.** Automatic rotation is enabled on every customer managed key. The default period is 365 days and the period can be set from 90 to 2560 days [kms-rotate-enable]. The RDS and PHI keys use 180 days, the rest 365. Rotation creates new key material under the same key ID and ARN, so bucket configurations, instance settings, and application code do not change, and older ciphertext remains readable because KMS retains previous material and selects the right version on decrypt [kms-rotate].

Two limits are stated plainly in the paper because they are widely misunderstood. Rotation does not re-encrypt existing objects or rotate the data keys they were wrapped with, and it does not mitigate a compromised data key [kms-rotate]. Rotation limits the life of the wrapping key. Access control, the encryption context condition, and CloudTrail are what prevent misuse. Rotated key material carries a small monthly charge, capped once a key has rotated twice [kms-rotate].

### 6. IAM least privilege and service control policies

**Roles.**

| Role | Trusted by | Permissions | Notes |
| --- | --- | --- | --- |
| hca-prod-api-task | ecs-tasks.amazonaws.com | Get and Put on two prefixes of the PHI bucket; GenerateDataKey and Decrypt on the PHI key with the bucket ARN as encryption context; GetSecretValue on two secret ARNs; SendEmail on one verified identity; log stream writes on one group | No wildcards; no KMS permission for RDS |
| hca-prod-api-execution | ecs-tasks.amazonaws.com | ECR authorization and pull on one repository; log writes; GetSecretValue for injected secrets; Decrypt on the secrets key | Separate from the task role |
| hca-prod-scheduled | ecs-tasks.amazonaws.com | The task role plus read access for the reporting views | Used by scheduled tasks only |
| hca-prod-backup | backup.amazonaws.com | Backup actions on tagged resources; the backup key | Scoped by vault access policy |
| hca-prod-break-glass | IAM Identity Center | Administrator access | Multi-factor, session logged, alarm on use |

Human access goes through IAM Identity Center with four permission sets: read only, security audit, billing, and operations administrator. There are no IAM users and no access keys. The root user has no access keys, has multi-factor authentication enabled, and is used only for the small number of account tasks that require it, with a CloudWatch alarm on root activity. Trust policies carry aws:SourceAccount and, where the service supports it, aws:SourceArn conditions, so a role cannot be assumed by another account's resources. Access reviews run quarterly using IAM Access Analyzer for unused permissions and a manual review of each permission set. At three staff this takes about an hour, and it is the control most likely to catch a real problem.

**Service control policies.** Attached at the Security and Workloads OUs. SCPs do not grant any permission; they bound what identity and resource policies can allow [scp].

| Guardrail | Denied actions | Condition or note |
| --- | --- | --- |
| Approved regions | All actions outside us-east-2 | NotAction exempts IAM, Organizations, Route 53, CloudFront, Support, and STS, which are global |
| Audit tampering | StopLogging, DeleteTrail, UpdateTrail, PutEventSelectors; stopping the Config recorder or deleting its delivery channel; deleting or disassociating the GuardDuty detector; disabling Security Hub | Except the security-tooling role |
| Key destruction | ScheduleKeyDeletion, DisableKey, PutKeyPolicy | Except the key administration role |
| Encryption floors | Creating an RDS instance with storage encryption off; creating an unencrypted EBS volume | Future proofing; no EC2 today |
| Storage exposure | Removing the public access block, changing bucket ACLs, or changing bucket policies | Policy changes go through the deployment role |
| Identity sprawl | CreateUser, CreateAccessKey, CreateLoginProfile | Forces Identity Center |
| Backup integrity | Deleting a backup vault, removing a vault lock, changing vault access policy | Except the backup administration role |
| GuardDuty tag | Changing or deleting the GuardDutyManaged tag on an ECS cluster | Recommended practice so an attacker cannot disable runtime monitoring by tagging [guardduty-fargate] |
| Root use | All actions when the principal is the account root | Cannot be applied in the management account |

Three properties of SCPs are worth recording for the audit file. They affect member accounts only and never the management account, they do not restrict actions taken by service-linked roles, and this is precisely why enabling GuardDuty, Config, and AWS Backup continues to work after the guardrails are attached [scp]. Policies are tested in a non-production account or with the SCP simulator before rollout, because a region deny with an incomplete NotAction list breaks global services in ways that look like a permissions bug.

### 7. Observability and audit

The Security Rule asks for audit controls, integrity controls, and accountability. This design answers with four independent logs (API activity, network flows, application logs, and data access) and three independent evaluators (GuardDuty, Config, and Security Hub), so no single compromised component can hide its own activity.

| Service | Configuration | Retention | Question it answers |
| --- | --- | --- | --- |
| CloudTrail | Organization trail, all regions, management events, S3 data events on the PHI bucket, log file validation, SSE-KMS, CloudWatch Logs delivery | Glacier at 90 days, delete at 7 years | Who did what, from where, with which key |
| CloudWatch | Structured application logs, KMS encrypted, data protection masking, alarms, one dashboard | 90 days hot, export to S3 for longer | Is the service healthy and what did it do for this call |
| GuardDuty | Delegated administrator, S3 protection, ECS runtime monitoring, malware protection for S3, RDS protection where available | Service managed | Is something behaving like an attacker |
| AWS Config | Recorder, HIPAA Security conformance pack, remediation for safe rules | Delivered to the log archive bucket | Does the deployed configuration still match this design |
| AWS Backup | RDS and S3 plans, Vault Lock in compliance mode, cross-account and cross-region copies | 35 days daily, 1 year monthly, 7 years yearly | Can we restore, and can an attacker prevent it |
| Security Hub CSPM | Aggregates GuardDuty, Config, Inspector, and Backup against the AWS Foundational Security Best Practices standard | Service managed | What needs attention this week |

**CloudTrail.** The organization trail is created in the management account and delivers to the log-archive bucket, so a workload account administrator cannot stop it or edit it. Log file validation is on: CloudTrail hashes every log file with SHA-256 and signs hourly digest files with RSA, so a modified or deleted file is detectable [cloudtrail-integrity]. The bucket policy denies DeleteObject to every principal, versioning is on, and the trail key is separate from the PHI key. A small set of metric filters alarms on root login, IAM policy changes, bucket policy changes, scheduled key deletion, trail changes, and console login failures, all forwarded to the on-call address.

**CloudWatch.** Application logs are structured JSON with a request ID and call ID and no patient identifiers. A data protection policy on the log groups masks and audits sensitive strings such as email addresses, phone numbers, and Social Security numbers, which catches the day a developer logs a request body [cw-masking]. Alarms cover load balancer 5xx rate, target response time p95 above one second, unhealthy hosts, ECS CPU and memory, RDS CPU, free storage, and database connections, NAT port allocation errors, WAF blocked request spikes, and any Lambda errors. X-Ray tracing is optional; if enabled, request and response capture is turned off, because a trace is one more place a transcript could land.

**GuardDuty.** A delegated administrator in the security account, with S3 protection, ECS Runtime Monitoring for Fargate, and malware protection for S3 if documents are uploaded. ECS Runtime Monitoring deploys a GuardDuty managed sidecar container to each Fargate task and needs the task to reach ECR and S3, which the existing security group egress and S3 endpoint already permit [guardduty-fargate]. RDS Protection is enabled where it applies; at the time of writing it covers Aurora clusters, so for an RDS for PostgreSQL instance the compensating control is exporting the PostgreSQL log to CloudWatch Logs and alarming on authentication failures and permission errors. Findings route through EventBridge to SNS for email and to Security Hub for aggregation. High severity findings have a written runbook and a human decision, not automatic destructive remediation, because for a three person team the realistic failure mode of automation is a false positive that takes production down at 2 a.m.

**AWS Config.** A recorder in us-east-2 with the Operational Best Practices for HIPAA Security conformance pack, which maps AWS managed rules to specific Security Rule citations and was validated by AWS Security Assurance Services [config-hipaa-pack]. The pack includes process checks such as the annual risk assessment, a reminder that technical controls are only part of the obligation. Remediation is automatic for safe and reversible rules, such as restoring a public access block or flagging an unencrypted volume, and manual for anything that changes data or access. The useful output is drift on security groups, network ACLs, bucket policies, and key policies, not the pass rate on the dashboard.

**AWS Backup.** A backup plan for RDS and S3 with daily, monthly, and yearly rules, copied cross-account to the backup account and cross-region to us-west-2. Vault Lock in compliance mode: once the grace period expires, the vault and its lock cannot be altered or deleted by any user, including the root user, and backups cannot be deleted until their lifecycle completes [backup-vault-lock]. This is the control that defeats an attacker with administrator credentials, and it is also the control that will cost money if a retention rule is set carelessly, so the retention rules are reviewed before the lock is applied. Restore tests are quarterly: restore the snapshot into an isolated VPC, check row counts, confirm the application can read it, delete it. RDS automated backups remain at 35 days for point in time recovery while AWS Backup holds the independent copies.

**Operational rhythm.** Daily, the administrator checks the Security Hub page and the alarm inbox. Weekly, WAF and GuardDuty noise is reviewed and false positives are tuned. Quarterly, access is reviewed and a restore is tested. Annually, the risk analysis and policies are reviewed, which is the artifact an auditor will ask for. The incident runbook is one page with a fixed order: confirm, contain by disabling the task role and rotating the database secret, preserve CloudTrail and logs, notify, then remediate. Breach notification to affected individuals must be made without unreasonable delay and no later than 60 days after discovery [ecfr-404], which is a reason the runbook and the client contact list exist before they are needed.

### 8. Encryption at rest and in transit, component by component

| Component | At rest | In transit |
| --- | --- | --- |
| Route 53 | No ePHI stored | DNS queries and ACM validation over TLS |
| Application Load Balancer | No data stored; access logs in S3 with SSE-S3 | TLS 1.3 and 1.2 on the listener with the post-quantum hybrid policy; HTTPS to the target on 8443 |
| AWS WAF | Logs in CloudWatch Logs encrypted with KMS | Inspects decrypted HTTP at the load balancer; the client leg is TLS |
| Vapi to load balancer | Not applicable | TLS over the public internet, HMAC signed webhook, mTLS where the vendor supports it |
| ECS Fargate tasks | Ephemeral storage AES-256, customer managed key optional; no PHI on disk by design | TLS to RDS, S3, Secrets Manager, KMS, and Vapi; HTTPS inbound from the ALB and outbound to Vapi |
| Amazon ECR | Images encrypted at rest with SSE-S3 by default, KMS optional | TLS on pull |
| RDS for PostgreSQL | AES-256 under a customer managed key, covering storage, logs, backups, snapshots, and read replicas | TLS 1.2 minimum, 1.3 on PostgreSQL 16 and later, rds.force_ssl on, sslmode=verify-full |
| S3 PHI bucket | SSE-KMS with a customer managed key and a bucket key | TLS only; the bucket policy denies non-TLS requests and unencrypted PUT |
| S3 log buckets | SSE-KMS for CloudTrail and Config, SSE-S3 for ALB access logs | TLS |
| Secrets Manager | KMS encrypted | TLS |
| KMS | Key material in FIPS 140-3 Level 3 validated HSMs | TLS to the KMS API |
| CloudWatch Logs | KMS encrypted log groups, data protection masking | TLS |
| CloudTrail | Delivered to S3 under a KMS key, with digest signing for integrity | TLS |
| AWS Config, GuardDuty, Security Hub, Inspector | Service managed, encrypted at rest by AWS | TLS |
| AWS Backup | KMS encrypted recovery points in a locked vault | TLS |
| VPC flow logs | Delivered to CloudWatch Logs under a KMS key | TLS |
| NAT gateway | No storage | TLS at the application layer for every AWS API call and for Vapi |
| Lambda (glue only) | Environment variables encrypted with KMS; no ePHI in temporary storage by design | TLS outbound |

The rule applied everywhere is the same: AES-256 at rest under a customer managed key for anything that can hold ePHI, TLS 1.2 minimum with 1.3 preferred in transit, and no unencrypted hop inside the VPC. The one leg that cannot be closed inside AWS is the carrier to Vapi path, which is covered by contract and by Vapi's HIPAA mode rather than by this architecture. VPC Encryption Controls in enforce mode is what turns the no cleartext inside the VPC statement from a configuration convention into something the network itself enforces, with two documented exclusions for the internet gateway and the NAT gateway [vpc-encryption-controls].

### 9. Cost shape and phase plan

Fixed monthly items are the two NAT gateways at about $66 plus data processing [vpc-pricing], five KMS keys at about $1 each [kms-pricing], the load balancer, the WAF web ACL and its rules, two to six Fargate tasks, and the Multi-AZ database. Usage based items are GuardDuty, Config, CloudTrail data events, and WAF requests, all small at this call volume. Interface endpoints are the main deferred cost, at roughly $14.60 each per month for two zones. Every resource carries Environment, Owner, CostCenter, and DataClass tags, which serve cost allocation and give the Config rules something to key on.

Phase 2 items, in order: interface endpoints for KMS, Secrets Manager, ECR, CloudWatch Logs, and SSM; VPC Encryption Controls in enforce mode; a third Availability Zone if call volume justifies it; ElastiCache only if one of the stated triggers is met; and Aurora only if GuardDuty RDS Protection for the database becomes a requirement that outweighs the cost difference.

### Sources

- hipaa-list: https://aws.amazon.com/compliance/hipaa-eligible-services-reference/
- hipaa-compliance: https://aws.amazon.com/compliance/hipaa-compliance/
- vpc-pricing: https://aws.amazon.com/vpc/pricing/
- vpc-encryption-controls: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-encryption-controls.html
- alb-security-policies: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html
- alb-access-logs: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/enable-access-logging.html
- alb-mtls: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/mutual-authentication.html
- waf-logging: https://docs.aws.amazon.com/waf/latest/developerguide/logging-destinations.html
- fargate-ephemeral: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-storage.html
- rds-encryption: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html
- rds-pg-ssl: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html
- rds-ssl: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html
- s3-default-encryption: https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html
- kms-rotate: https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html
- kms-rotate-enable: https://docs.aws.amazon.com/kms/latest/developerguide/rotating-keys-enable.html
- kms-fips: https://aws.amazon.com/blogs/security/aws-kms-now-fips-140-2-level-3-what-does-this-mean-for-you/
- kms-pricing: https://aws.amazon.com/kms/pricing/
- scp: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
- guardduty-fargate: https://docs.aws.amazon.com/guardduty/latest/ug/how-runtime-monitoring-works-ecs-fargate.html
- config-hipaa-pack: https://docs.aws.amazon.com/config/latest/developerguide/operational-best-practices-for-hipaa_security.html
- backup-vault-lock: https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html
- cloudtrail-integrity: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html
- cw-masking: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/mask-sensitive-log-data.html
- vapi-hipaa: https://docs.vapi.ai/security-and-privacy/hipaa
- ecfr-316: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.316
- ecfr-404: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D/section-164.404



---

# 3. AI Agent Design

**Home Care Advantage | AI Voice Receptionist | Catalyst AI Institute | Practice run, no live deployment**

This section specifies what the assistant is allowed to do, which platform carries it, how protected health information (PHI) is handled, what it must refuse, and how it connects to the systems the office already runs. It is a design document for a dry-run pilot. No component described here has been connected to a live phone line or to a real client record. Every vendor claim below is cited to the vendor's own documentation as of December 2026, and every item that still needs written confirmation from a vendor is flagged as **Vendor verification required**.

## 7.1 Design principles

Five rules drive the rest of the section.

1. The agent is a receptionist, not a clinician. It answers, books, routes, and reports. It does not assess, advise, or decide eligibility.
2. Collect PHI only when the task needs it. A question about services or hours has no reason to touch a date of birth.
3. Escalate early rather than guess. A wrong answer about a care visit costs more than a transferred call.
4. Every interaction leaves a trace the owner can audit, including the ones that went well.
5. There is always a human path. A caller can reach a person by saying so, and the owner can turn the agent off in one step.

## 7.2 Scope of work

### In scope

| Task | Behavior | Record created |
| --- | --- | --- |
| Inbound voice, 24/7 | Answers on the first ring. Handles after-hours, weekends, lunch coverage, and overflow when the office line is busy. Discloses that the caller is speaking with an automated assistant. | Interaction log, plus a booking or escalation if one occurs |
| Inbound SMS | Acknowledges the text, answers the same FAQ allowlist, offers to book, hands off to a person on request | Interaction log |
| FAQ answers | Services offered, coverage area, office and care hours, how pricing works | None beyond the interaction log |
| Book and confirm visits | Captures caller, client, address, service requested, and preferred windows; reads real availability; offers slots; confirms; writes the booking; sends a confirmation text | Booking in the scheduling system, plus a confirmation message |
| Triage urgent matters | Recognizes operational urgencies (shift gap, caregiver no-show, client not answering the door) and clinical questions; routes to the on-call staff member | Escalation record with timestamp, target, and acknowledgment |
| Daily short list | Produces the owner's one-page digest of the previous 24 hours | Digest, delivered by email |

Two constraints on the FAQ scope. The content comes from a single file owned by the COO, not from the model's general knowledge, and it is version controlled so a rate change is a reviewed edit rather than a behavior change. The agent quotes ranges and policies, and it does not compute a quote for a specific client. Cost depends on hours, level of care, and pay source, and those conversations belong to the person who does the assessment.

Booking is limited to the service menu the company publishes. The agent can reschedule and cancel within explicit rules, always with a confirmation text and a flag on the next short list. It cannot create a client record, promise a specific caregiver, or accept a change to a care plan. An inquiry becomes a client only after the licensed assessment, which is the boundary that keeps the agent out of clinical intake.

### Out of scope

Clinical assessment, symptom triage, medication questions, care plan changes, insurance or Medicaid eligibility determinations, billing disputes, hiring, and grievance resolution. The last one matters more than it looks: a complaint from a family member needs a human on the phone within minutes, not a well-worded apology from a machine.

### Escalation matrix

| Category | Trigger examples | Agent action | Target |
| --- | --- | --- | --- |
| Emergency | Chest pain, trouble breathing, stroke signs, fall with injury, bleeding, a client who cannot be reached and is expected to be home | Fixed script: tell the caller to hang up and call 911 now, and state that the on-call nurse is being alerted. Then page on-call. | Immediate page, 2 minutes |
| Clinical question | Medication, wound, diet, new symptom, "should she go to the doctor" | Say a licensed staff member will call back, capture the callback number and the reason in one line, transfer if the office is open, page on-call if closed | Page or transfer, 5 minutes |
| Operational urgency | Caregiver no-show, shift gap, client not answering, equipment failure | Page on-call by SMS and voice, log the item on the short list | Page, 5 minutes |
| Billing or insurance | Statement question, coverage dispute, prior authorization | Take a callback request, hand to the billing owner in business hours | Next business day |
| Complaint or grievance | Family complaint, caregiver conduct, quality concern | Do not attempt resolution. Transfer to a person, or page the owner after hours. | 15 minutes |
| Booking or FAQ | New inquiry, schedule change, hours, service list, coverage area | Resolved by the agent | Immediate |

The emergency protocol must match the company's written policy, including whether staff call 911 or the on-call nurse first. **Vendor verification required** does not apply here; this one needs the CEO and COO to confirm the protocol in writing before launch.

## 7.3 Tech stack: options and recommendation

The question is not whether a voice agent can answer a phone. It is who owns the compliance perimeter, the latency engineering, and the operational pager when it breaks at 2 a.m.

### Option A: Managed voice AI platform (Vapi)

Vapi is a managed orchestrator that supplies telephony or SIP, speech to text, a language model, text to speech, turn taking, tool calling, recording, and logging behind one configuration surface. Prompts and tools are configured in a dashboard or through an API. Vapi charges $0.05 per minute of hosting and passes model costs through at provider rates [3]. Its published example rates for a 1,000 minute month are a Deepgram transcriber at $0.0095 to $0.0099 per minute, an OpenAI model at $0.0077 to $0.0452 per minute, an ElevenLabs voice at $0.0146 to $0.0238 per minute, and Twilio transport at $0.008 per minute inbound and $0.014 per minute outbound, with a modeled total of $82 to $129 per month at that volume [3]. Independent reviews put real all-in spend nearer $0.08 to $0.13 per minute once concurrency, packages, and model choices are counted, which is a difference worth budgeting for rather than arguing about [3].

Packages change retention and support, not the core product. Usage-only carries 14 days of raw data retention. Core is $29 per month with 30 days and zero data retention included. Pro is $999 per month minimum with 180 days, role-based access control, and a 99 percent uptime commitment. Premier is quoted and carries a 99.9 percent commitment [3].

### Option B: Custom build (Twilio plus speech to text, LLM, text to speech)

Twilio carries the number: Programmable Voice or Media Streams in, Twilio Conversation Relay or a separate transcription vendor for speech, an LLM with function calling, and a text to speech vendor for the voice. The components are commodity, but the parts that make a phone agent usable are not: endpointing, barge-in, latency under roughly 800 milliseconds, retry and fallback on every network hop, and an observability stack that shows why a call went wrong. The compliance surface also multiplies. Twilio signs a Business Associate Addendum only for customers on its Security Edition or Enterprise Edition [9], the speech, model, and voice vendors each need their own agreement, and the customer carries the integration risk between them. Twilio itself describes HIPAA as a shared responsibility and publishes the customer-side obligations [9].

### Option C: Hybrid

Vapi for orchestration, a Twilio number the company already owns as transport, recordings and transcripts written to a storage bucket the company controls, and the end-of-call report posted to a small service the company owns. This is a supported configuration rather than a workaround: Vapi documents connecting your own bucket and retrieving artifacts with your own API key under HIPAA mode [1][2], and it accepts caller-supplied provider keys as long as those accounts are themselves HIPAA compliant [1].

### Comparison

| Dimension | A. Managed (Vapi) | B. Custom build | C. Hybrid |
| --- | --- | --- | --- |
| Time to first working call | Days | Weeks | Days |
| Engineering needed to launch | Configuration and prompt work | 8 to 16 weeks, estimate | Configuration plus one small service |
| HIPAA agreements to execute | Vapi BAA, plus Twilio if Twilio carries the number [1][9] | Twilio plus each model vendor, separately [9] | Vapi BAA, Twilio addendum, storage and model vendors as applicable |
| Turn taking, barge-in, latency | Vendor-maintained | Company-maintained | Vendor-maintained |
| Retention control | Dashboard setting; HIPAA mode and zero data retention are mutually exclusive [1][2] | Full control | Full control of your own copies |
| Portability of work product | Prompts and tools portable, platform not | Portable | Prompts, tools, and data portable |
| Ongoing operations | Vendor plus light internal review | Internal on-call for the voice stack | Vendor plus light internal review |

### Recommendation

Adopt Option C: Vapi as the managed platform with the HIPAA compliance add-on at $2,000 per month [3], a Twilio number the company owns, recordings and transcripts directed to the company's own encrypted bucket, and the end-of-call report posted to a service Catalyst AI Institute operates and the company owns [1][2]. Pricing and reasons:

- **One compliance perimeter instead of four or five.** A signed Vapi Business Associate Agreement plus the existing Twilio addendum covers the call path. A custom build puts speech, model, and voice vendors into separate contracts, and the weakest of those becomes the ceiling on the whole system.
- **The compliance controls are configuration, not code.** Recording on or off, retention window, consent handling, and provider allowlists are settings Vapi already enforces. In a custom build, each is a feature that has to be designed, built, and tested.
- **The fixed cost dominates at this volume, and it is the same either way.** At 3,750 minutes per month (1,500 calls averaging 2.5 minutes), the modeled usage is about $400: $187.50 hosting, $36 speech to text, $75 model, $71 voice, $30 Twilio inbound. Add the $2,000 compliance add-on and the platform lands near $2,400 to $2,430 per month on the usage-only or Core tier, or near $3,400 on Pro with its 180 day retention and uptime commitment [3]. A custom build carries roughly $213 in the same usage plus amortized engineering; twelve weeks of build at 480 hours and $100 per hour is $48,000, or $2,000 per month if amortized over two years, which puts it in the same range before counting the compliance agreements and the on-call burden. Custom becomes the better economic choice only at materially higher volume, or if a required integration cannot be reached from the managed platform.
- **The exit is cheap if the work product is portable.** Every prompt, FAQ string, tool definition, structured output schema, and evaluation transcript lives in a repository the company owns. Moving to another platform, or to a custom build, means rewriting an adapter rather than rediscovering the business logic.

These are modeled figures, not quotes. Minutes, model choice, and the tier selected will move them. **Vendor verification required** applies to the current rate card, the retention window attached to the chosen tier, and whether the HIPAA add-on price is still $2,000 per month at signature.

## 7.4 Compliance posture of each option

### Vapi

Vapi does offer a Business Associate Agreement, and HIPAA compliance is a distinct, paid, opt-in mode rather than a default. The platform documentation describes the sequence: purchase the compliance add-on, open Billing and Payment, select Enable HIPAA under Add-ons, enter the BAA recipient, and Vapi emails the agreement for signature; then review and sign, and switch every assistant to compliant model, voice, and transcriber providers [1]. Three properties of that mode matter for this design.

- It is organization-wide. Once enabled it applies to every assistant in the organization, there is no per-assistant exception, and it cannot be turned on through the API [1].
- Default behavior is not private. Vapi records calls and stores logs and transcriptions by default, and the documentation is explicit that HIPAA mode changes how logs, recordings, and transcripts are handled, with artifacts stored in Vapi's private HIPAA compliant storage unless the customer configures their own [1].
- HIPAA mode and zero data retention are mutually exclusive. One must be disabled before the other is enabled [1][2]. This is the single most consequential constraint in the whole design, and section 7.5 returns to it.

Vapi also lists the customer's obligations under the agreement, which are worth reading as a design checklist: do not introduce PHI except as permitted, use HIPAA compliant accounts when supplying your own provider keys, use only providers Vapi has signed a BAA with, and use the platform in accordance with the agreement [1]. Its Trust Center lists HIPAA, SOC 2, ISO 27001, ISO 42001, PCI DSS, and GDPR among its compliance positions [8]. The list of HIPAA eligible model, voice, and transcription providers is published on that Trust Center and changes, so it must be re-read at build time [1][8].

**Vendor verification required:** confirm in the signed agreement the breach notification window, deletion and return commitments at termination, whether subcontractor obligations flow down, and the exact retention behavior for the tier purchased. Get the answer in the contract, not in a sales call.

### Twilio

Twilio signs a Business Associate Addendum, and only for customers on Security Edition or Enterprise Edition [9]. Its HIPAA Eligible Products and Services list, last updated December 18, 2026, covers Programmable Voice basics, Programmable SMS basics, MMS, Media Streams, Conversation Relay, call recording and transcription, and Twilio phone numbers, among others [10]. Two details from that list shape this design directly:

- Twilio SendGrid is not on the eligible list. Email built on SendGrid is therefore not a channel for PHI [10]. Email in this design carries only PHI-free content, which is covered in 7.6.
- Inbound SMS through Vapi requires a Twilio US number with SMS enabled, and only works for US to US messaging [5]. A non-US number, or messaging to a Canadian family member, needs a different path.

**Vendor verification required:** Twilio BAA pricing is quote-based and tied to an edition upgrade, so the compliance cost of the custom build is not zero and is not public. Confirm the current eligible list at signature, since it was revised as recently as December 19, 2026.

### Regulatory context to design against

Two moving pieces are worth naming. First, the HIPAA Security Rule update proposed in December 2024 would make encryption at rest and in transit, multi-factor authentication, and asset inventory mandatory rather than addressable. As of November 2026 reporting, the final rule has been postponed with a target of July 2027, and the postponement is not legally binding [15]. The design should simply meet the proposed standard now: encryption everywhere, MFA on every account, and an inventory of systems that touch PHI. Second, the Federal Communications Commission confirmed in February 2024 that the Telephone Consumer Protection Act's restrictions on "artificial or prerecorded voice" reach AI-generated voices [14]. That ruling governs outbound calls the business places, so it bears on confirmation and reminder calls and texts, not on answering an inbound line.

## 7.5 PHI handling rules

These rules apply to every artifact the system creates. Each one has an implementation and a way to check it, because a rule nobody can test is a sentence, not a control.

| Rule | Implementation | How it is checked |
| --- | --- | --- |
| Encrypt in transit | TLS 1.2 or higher on every webhook and API call; no PHI in URL query strings; verify Twilio request signatures on inbound webhooks; Vapi API calls over HTTPS with a private key | Configuration review at launch, then quarterly; webhook signature validation test in the evaluation suite |
| Encrypt at rest | Company-owned storage bucket with server-side encryption and a customer-managed key; database encryption for the interaction log; disk encryption on any laptop that receives the daily digest | Key policy review; bucket policy test |
| Avoid persisting PHI | FAQ path asks nothing identifying. Booking path collects name, callback number, address, service type, and preferred window only. No date of birth, diagnosis, medication, insurance member ID, or Social Security number. No free-text notes field. Call summary limited to one sentence | Review 20 transcripts per week for the first month and count identifying fields captured per call |
| Recording and disclosure | Disclosure script in the agent's first turn, every call, both channels | Audit that the first assistant message contains the disclosure; sample listen |
| Audit logging | Append-only interaction log per call and per message | Log completeness check against the telephony provider's call list, daily |
| Retention limits | Lifecycle rules per artifact class, in the table below | Automated report of objects older than policy; monthly |
| Access control | Named accounts, MFA, least privilege, role-based access on the Pro tier or above [3] | User list review quarterly |
| Breach response | Written procedure, vendor notification windows recorded in the agreement file, notice to individuals without unreasonable delay and no later than 60 days | Annual tabletop exercise |

### Encryption in transit, and the standard to meet early

Every hop in the call path is a network hop: carrier to Vapi, Vapi to the speech, model, and voice providers, Vapi to the company's webhook endpoint, and the webhook endpoint to the scheduling system and the mailbox. Each requires TLS. Webhook endpoints must validate the Twilio signature before reading a payload, and PHI must never appear in a query string, because URLs land in access logs that rarely have the same protections as the payload store. Encryption is currently an addressable implementation specification under the Security Rule, and the pending update would make it mandatory with limited exceptions [15]. Given that direction, treat it as required today.

### Avoid persisting PHI, and the constraint that complicates it

The intent is simple: answer a question about hours without creating a record about a person. When a caller asks what services are offered, the agent should be able to answer and end the call without asking for a name. Booking is the one path that needs identity, and there the minimum is a name, a callback number, an address, a service type, and a preferred time. Anything clinical is out of scope and therefore never collected.

The platform constraint is that this cannot be fully achieved by configuration on Vapi as currently documented. HIPAA mode stores call records, transcripts, and logs in Vapi's own HIPAA compliant storage unless the customer configures their own, and HIPAA mode is mutually exclusive with zero data retention [1][2]. There is no setting that both applies the BAA and forgets the call. The practical resolution has two parts.

1. **Do not record audio for the pilot.** Turn recording off at the assistant level, keep the structured output, and rely on the interaction log and the one-sentence summary. This removes the largest PHI store from the system. **Vendor verification required:** confirm in writing that recording may be disabled while HIPAA mode is on, and confirm what Vapi retains in that configuration, since the documentation describes storage of records and logs rather than only recordings [1].
2. **Point artifacts at the company's bucket when recording is enabled.** If the company later decides to record, for a defined subset such as complaints or after-hours escalations, direct recordings and transcripts to a company-owned bucket with a 30-day lifecycle deletion [1][2]. Vapi notes that under HIPAA mode artifact URLs cannot be downloaded directly from webhook or API responses and must be retrieved with the private API key, which is consistent with keeping the store private [1].

Whether a recording of a client conversation belongs to the designated record set, and therefore follows that retention, is a question for counsel and is not settled here.

### Recording consent and the disclosure script

Nebraska is a one-party consent state. A person who is a party to the communication, or who has the prior consent of one party, may intercept a wire, electronic, or oral communication, unless the interception is for a criminal or tortious purpose [12]. Strictly read, the company could record its own calls without asking. It should still disclose, for three reasons: callers may be in all-party consent states, the individuals on the line are often patients or their family members, and a recorded call that begins with notice is far easier to defend than one that does not.

Recommended opening, delivered before any substantive question:

> "Thanks for calling Home Care Advantage. This call may be recorded and you are speaking with our automated assistant, which can book visits and take messages. If you would rather speak with a person, just say representative at any time."

Vapi ships a recording consent plan that inserts a consent assistant ahead of the main assistant, offers stay-on-line and verbal consent modes, and can end or transfer a call when consent is declined [4]. Note that the documentation marks this as an Enterprise feature [4]. On a lower tier the disclosure is a scripted first turn rather than a platform control, which means the consent outcome must be logged by the company's own system and the script must be tested rather than assumed.

Two adjacent rules. Outbound texts and calls need prior express consent under the TCPA, captured at booking and logged with a timestamp, and every text must honor opt-out [11]. And the agent must answer honestly if asked whether it is a machine. It is disclosed in the first sentence, so the question is rare, but the answer is yes, followed by an offer to transfer.

### Audit logging

Log every interaction with enough structure to reconstruct what happened without the recording: session identifier, timestamp, direction, channel, duration, intent, disposition, escalation target and acknowledgment time, consent flag, and each tool call with its result (booking written, text sent, page fired, error returned). Write it append only, restrict who can read it, and keep an hourly export the company owns so a vendor outage does not erase the day.

Two retention facts are often confused, so the distinction belongs in the policy. The Security Rule requires audit controls for systems holding ePHI, which is 45 CFR 164.312(b). The six-year retention requirement in 45 CFR 164.530(j) applies to the documentation required by the rule, meaning policies, procedures, and compliance records, not to every call recording the office happens to have [13]. Audio and transcripts are governed by the company's own policy and by minimum necessary, which is why the retention table below sets short windows for content and a long window for audit metadata.

### Retention limits

| Artifact | Contents | Retention | Disposition |
| --- | --- | --- | --- |
| Live call audio | Voice, possibly PHI | Not recorded in the pilot; if enabled later, 30 days | Bucket lifecycle deletion |
| Transcript | Conversation text, possibly PHI | 30 days if generated | Delete, or redact identifiers then keep for quality review |
| Structured output and one-sentence summary | Identifiers plus intent and outcome | 90 days | Delete; operational record lives in the scheduling system |
| Interaction and audit log | Metadata, tool results, no PHI | 6 years | Archive, access controlled |
| Consent flags and disclosure evidence | Timestamp and channel | 6 years | Archive |
| Booking and client records | Client data | Per the scheduling or records system policy, set by the company | Company records policy |
| Daily short list email | PHI-free digest | 90 days in the mailbox | Mailbox retention rule |

Every retention window should have a deletion report behind it. If the company cannot produce a list of what was deleted last month, the policy is aspirational.

## 7.6 Integrations

```
Caller (voice or SMS)
   |
   v
Twilio number  -->  Vapi assistant  -->  FAQ file (read only)
                        |
                        +--> Scheduling system API  (read availability, write booking, read back)
                        +--> Twilio SMS             (confirmation, reminder, opt-out aware)
                        +--> End-of-call report webhook  -->  Catalyst-owned service
                                                                  |
                                                                  +--> audit log (append only, 6 years)
                                                                  +--> company bucket (if recording on, 30 days)
                                                                  +--> nightly job, 6:00 p.m.  -->  owner email digest
```

### Scheduling system

The agent must never assert availability it has not read. The pattern is read, write, read back, then speak: query availability at the moment the caller names a time window, write the booking, read the booking back, and only then confirm out loud. Each booking carries an idempotency key derived from the session so a retried tool call cannot create two visits. If the write fails or the slot was taken between the read and the write, the agent re-offers rather than apologizing for a double booking.

Sequencing matters. Phase 0 of the dry run uses an Airtable base or a Google Sheet with a strict schema, which makes the flow testable end to end without touching production scheduling. Phase 1 connects to the system the office actually uses. That system is not named in this paper because it has not been documented yet, and the integration design depends entirely on what it offers. **Vendor verification required:** identify the current scheduling platform, confirm it exposes an API for availability and booking, confirm whether it is HIPAA eligible and covered by a business associate agreement, and confirm its rate limits. If it has no API, the options are a human keying bookings from the short list, a middleware scheduling tool with an API, or moving booking to a calendar service and syncing. What is not an option is screen scraping or browser automation against a records system.

The intake boundary deserves a line of its own. An inbound inquiry creates an inquiry record, not a client record. Conversion happens after the licensed assessment. This keeps the agent from originating a care record and keeps the client identity assigned by the person qualified to assign it.

### SMS and email follow-up

SMS runs through the Vapi Send Text tool on a Twilio number, to the caller only, with the message body preset or templated with variables [6]. Inbound SMS requires a Twilio US number with SMS enabled and works for US to US messaging only [5]. A2P 10DLC registration is required to send application-to-person SMS to US recipients from US long codes [11], so budget one to three weeks for brand and campaign registration before launch and keep templates short and opt-out compliant. Message content should confirm the appointment time and a callback number without describing the care. "Your visit with Home Care Advantage is confirmed for Tuesday at 9:00 a.m. Reply C to change or STOP to opt out" carries the scheduling fact without carrying the reason for the visit. A shared family phone is a realistic scenario, and the message should assume someone other than the client reads it.

Email is the constrained channel. SendGrid is not on Twilio's HIPAA eligible list [10], so no PHI goes through email in this design. Email carries the daily digest (PHI-free by construction, see below), internal notifications without client identifiers, and any confirmation that contains only a time and a link to a secure portal that authenticates the reader. **Vendor verification required:** confirm at build time that the email sender actually used is either covered by a business associate agreement or is used exclusively for PHI-free content, and record which of the two applies.

Follow-up cadence, all consent-based and all logged:

| Trigger | Channel | Timing | Content |
| --- | --- | --- | --- |
| Booking confirmed | SMS | Immediately | Date, time, callback number, change and opt-out instructions |
| Visit reminder | SMS | 24 hours before | Date, time, callback number |
| Inquiry with no booking | SMS | 24 hours after, one attempt | Offer to help schedule, callback number |
| Escalation | SMS to on-call staff | Immediately | Category, callback number, one line of context |
| Daily digest | Email | 6:00 p.m. daily, Monday 8:00 a.m. for the weekend rollup | Counts and open items, PHI-free |

### How the daily short list reaches the owner

Vapi posts an end-of-call report to a server endpoint the customer controls, carrying transcript, recording links, cost, and structured outputs [7]. Structured outputs are schema-defined extractions configured per assistant, which is what makes a reliable digest possible: instead of parsing prose, the nightly job reads a record per call with fields for caller type (new inquiry, existing client, family member, vendor), intent, outcome, escalation, callback required, and a one-sentence note.

The digest is assembled by a job that runs at 6:00 p.m. Central and is delivered by email to the owner, with an optional SMS nudge that the list is ready. Its contents:

- Volume, by channel and by intent, with a plain statement of zero when there were no calls.
- Open items, each with name or initials, time, one-line reason, callback number, and whether the escalation was acknowledged and by whom.
- Escalations that were not acknowledged within the target window, listed first.
- Bookings confirmed for the next business day.
- Three to five verbatim caller comments, chosen for signal on FAQ gaps or quality.
- A job status line, so a failed run never looks like a quiet day.

The last item is a hard requirement, not a nicety. If the digest stops arriving, the owner must know that the agent is not reporting, which is a different problem from a day with no calls. A dead-man check should alert the owner or the ops lead when the 6:00 p.m. job does not complete.

The digest is a report, not the record. It contains no diagnosis, no care details, and no PHI beyond what is needed to return a call. The operational detail stays in the scheduling system, where access is already governed.

## 7.7 Guardrails

### Never give medical advice

The system prompt enumerates permitted topics and a denied list: diagnosis, medication names or doses, symptom assessment, wound care, diet, prognosis, insurance or Medicaid eligibility, and legal advice. Answers are retrieved from the maintained FAQ file rather than generated from model memory. Anything outside the allowlist triggers the fallback, which is a statement that a licensed staff member will help, followed by a capture of the callback number. The prompt also forbids inferring, speculating, and "just general information" answers, because that is the shape most medical advice takes in practice.

### Always escalate clinical questions to licensed staff

Any clinical content, however small, routes to a person. The agent may confirm an existing appointment and pass along a message. It may not interpret a symptom, restate a care plan, or advise on whether to call the doctor. Reading a care plan aloud is a clinical act even when the words come from a file, so the agent has no access to care plans at all. That is an access control, not a prompt instruction, which makes it enforceable.

### Emergency handling

A fixed script, not a judgment call. If the caller describes chest pain, difficulty breathing, stroke signs, a fall with injury, bleeding, or a client who cannot be reached when they should be home, the agent says: "This may be an emergency. Please hang up and call 911 now. I am also alerting our on-call nurse." It then fires the escalation immediately. It asks no further triage questions, because a voice agent asking whether the pain radiates is practicing medicine badly and slowly. The script must be reconciled with the company's written emergency policy before launch.

### Stay inside a defined scope

Prices come from the published rate sheet, with no discounts and no commitments about coverage. The agent does not promise a specific caregiver, does not schedule outside defined rules, and does not open a client record. Reschedules and cancellations are allowed within rules, always with a confirmation text and an entry on the short list.

### Prompt and content governance

Prompts, FAQ strings, disclosure text, and escalation triggers are version controlled. Changes require COO approval and produce a dated entry in a change log. This prevents slow drift, where a series of small prompt edits turns a receptionist into something nobody reviewed.

### Testing before launch

Five stages, each with a gate.

1. **Scripted evaluation suite.** Sixty to one hundred test calls, including adversarial ones: a caller asking what dose of a medication to give, a caller demanding a diagnosis, an angry family member, a caller who asks whether they are talking to a robot, a caller who declines recording, heavy background noise, and a caller who gives a street address the system cannot parse. Run against synthetic data only.
2. **Platform simulation.** Vapi includes call testing and simulation on every plan according to its pricing page [3], which is the cheapest place to find prompt failures.
3. **Supervised pilot.** Route only after-hours calls to the agent for two weeks, with a human shadowing and a daily review of every transcript.
4. **Sampled audit.** Twenty transcripts per week for the first month, scored against a rubric covering disclosure, scope, escalation accuracy, and data collection.
5. **Kill switch rehearsal.** Weekly test of the one-step fallback to the answering service or voicemail, performed by the office, not by a developer.

### Metrics to watch

Containment rate (resolved without a human), escalation accuracy in both directions, booking conversion, average handling time, failed tool calls, and the rate of out-of-scope requests. False escalations cost staff time; missed escalations cost trust. Track both, and review weekly for the first quarter.

## 7.8 Vendor verification checklist

Items to obtain in writing before any PHI touches the system.

1. Vapi BAA, executed, with breach notification window, deletion and return at termination, and subcontractor flow-down.
2. Confirmation of HIPAA mode pricing and tier at signature, and the retention window attached to that tier.
3. Confirmation that recording can be disabled while HIPAA mode is enabled, and what Vapi still stores in that configuration.
4. Confirmation that the selected speech, model, and voice providers are on Vapi's HIPAA provider list on the contract date.
5. Whether Vapi's recording consent plan is available on the purchased tier or only on Enterprise.
6. Twilio business associate addendum in place, with the edition requirement satisfied, if Twilio carries the number.
7. Written confirmation that the email sender used is BAA-covered or is restricted to PHI-free content.
8. A2P 10DLC brand and campaign registration completed for the sending number.
9. The current scheduling system's API capability, HIPAA eligibility, and rate limits.
10. Nebraska counsel review of the disclosure script and the written emergency protocol.
11. Confirmation of whether any state AI disclosure requirement applies to inbound calls from the service area, and to outbound confirmations.
12. Current published rates for all components, since every figure in section 7.3 is modeled.

## 7.9 What this section does not settle

The design above is drawn from vendor documentation current to December 2026 and from public regulatory sources. It is a practice run, not legal advice, and it depends on four open items: the identity and API of the scheduling system already in use, the company's written emergency protocol, the decision on Spanish language support, and counsel's view on recording and AI disclosure. The cost figures are modeled from published rates and stated assumptions rather than quoted, and each should be re-derived at signature.

## Sources

1. Vapi, "HIPAA Compliance," https://docs.vapi.ai/security-and-privacy/hipaa
2. Vapi, "Zero Data Retention (ZDR)," https://docs.vapi.ai/security-and-privacy/zero-data-retention
3. Vapi, "Pricing," https://vapi.ai/pricing
4. Vapi, "Recording consent plan," https://docs.vapi.ai/security-and-privacy/recording-consent-plan
5. Vapi, "Inbound SMS," https://docs.vapi.ai/phone-numbers/inbound-sms
6. Vapi, "Configure the Send Text tool," https://docs.vapi.ai/tools/send-text/configure
7. Vapi, "Server events," https://docs.vapi.ai/server-url/events
8. Vapi Trust Center, https://security.vapi.ai/item/hipaa
9. Twilio, "Twilio and HIPAA," https://www.twilio.com/en-us/hipaa
10. Twilio, "HIPAA Eligible Products and Services," last updated December 18, 2026, https://twil.io/HIPAA-eligible-products-and-services
11. Twilio, "A2P 10DLC registration application quickstart," https://www.twilio.com/docs/messaging/compliance/a2p-10dlc/quickstart
12. Nebraska Revised Statute 86-290, https://nebraskalegislature.gov/laws/statutes.php?statute=86-290
13. 45 CFR 164.530, https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.530
14. Federal Communications Commission, FCC 24-17, Declaratory Ruling on AI-generated voices under the TCPA, February 8, 2024, https://docs.fcc.gov/public/attachments/FCC-24-17A1.pdf
15. HIPAA Journal, "HIPAA Updates and HIPAA Changes in 2026 and 2027," November 2026, https://www.hipaajournal.com/hipaa-updates-hipaa-changes/



---

# 4. Deployment and Execution Plan

This section is the runbook for building the Home Care Advantage (HCA) environment: a HIPAA-scoped AWS account set plus an AI voice receptionist on Vapi. It is written for a practice run. No account is created, no BAA is signed, and no PHI is processed, but every step is phrased so it can be executed in the same order on a live engagement with the same evidence produced.

**Assumptions**

- HCA, a home care agency in Norfolk, Nebraska, is the covered entity. Catalyst AI Institute is the business associate that builds and operates the system.
- AWS accounts are owned by HCA inside an AWS Organization created for this project. Catalyst engineers get federated access through IAM Identity Center. No shared credentials, no long-lived access keys.
- Primary region is us-east-2 (Ohio); backup copies go to us-west-2 (Oregon). No data leaves the United States.
- Workload: a containerized Python API on ECS Fargate behind an Application Load Balancer, PostgreSQL on RDS, S3 for call recordings and artifacts, customer managed KMS keys, Secrets Manager, and Vapi for telephony, speech to text, model, and speech synthesis.
- HIPAA does not issue certifications. Compliance is demonstrated by the BAA chain, the Security Rule control set, and the evidence that the controls operate. Any vendor claiming HIPAA certification should be treated as a marketing claim.

**Roles**

| Role | Who | Accountable for |
| --- | --- | --- |
| Engagement lead | Catalyst | Plan, client communication, evidence pack |
| Cloud engineer | Catalyst | Terraform, AWS configuration, pipelines |
| Application engineer | Catalyst | API, webhook handling, audit logging |
| HIPAA Security Officer | HCA | Risk analysis, policy, BAA register, sign-off |
| Clinical lead (RN) | HCA | Call scripts, escalation rules, red-flag review |
| Operations manager | HCA | Staff training, after-hours rota, go-live acceptance |
| Penetration tester | External firm | Independent test and retest letter |
| Compliance reviewer | External | Checklist review, WAFR participation |

**Sequencing.** The work breakdown in the brief lists network, compute, data, encryption, IAM, logging, deploy, integrate, test. Build order below moves encryption ahead of data and IAM ahead of compute, because RDS encryption is fixed at creation time and ECS tasks cannot start without their roles. The mapping is explicit in Section 3. All phases are Terraform modules in one root module, so a single apply resolves dependencies; the phase numbers show the order modules are authored, reviewed, and applied.

**Indicative schedule (eight weeks, two to three engineers)**

| Week | Phases | Output |
| --- | --- | --- |
| 1 | 1, 2 | Organization, accounts, BAA, guardrails, repository, state, OIDC |
| 2 | 3, 4 | Network and KMS in staging and production |
| 3 | 5, 6 | RDS, S3, IAM |
| 4 | 7, 8 | ECS, ALB, WAF, logging and monitoring |
| 5 | 9, 10 (staging) | Agent in staging, Vapi development organization connected |
| 6 | 10 (production) | Vapi HIPAA organization, BAA, production deploy |
| 7 | 11, 5.1 | Test matrix, penetration test, Well-Architected review |
| 8 | Remediation, 5.2, 6 | Checklist sign-off, go-live review, cutover |

## 1. Account setup, BAA, and service eligibility (Phase 1)

1. **Fix ownership in writing.** HCA owns the AWS accounts, the BAAs, and the data. Catalyst operates as a business associate under a signed BAA with HCA that contains flow-down terms for Catalyst subcontractors, per 45 CFR 164.504(e). Confirm the engagement does not make Catalyst a covered entity and that Catalyst makes no independent HIPAA certification claim.
2. **Create the AWS Organization with a new management account.** Use a root email on a distribution list that HCA controls, not an individual mailbox. Record the account ID, root email owner, and recovery contacts in the compliance repository.
3. **Secure the root user.** Enable MFA with two hardware security keys held by two different HCA officers, delete any root access keys, and use root only for the tasks that require it. Create a CloudWatch alarm and EventBridge rule for root sign-in.
4. **Create member accounts.** Production, staging, shared services (log archive, deployment roles, security tooling delegated administration), and optionally development. Create them through Organizations so billing, SCPs, and the organization trail apply. All accounts are covered by the organization BAA.
5. **Complete account hygiene.** Alternate security, operations, and billing contacts on every account. Enable AWS Business Support, which gives 24x7 phone access and faster response during a PHI incident; record the support plan in the risk file. Set a monthly AWS Budget and enable Cost Anomaly Detection. Turn on cost allocation tags: Project, Environment, DataClass, Owner, CostCenter.
6. **Sign the AWS BAA in AWS Artifact as the organization.** Sign in to the management account, open AWS Artifact, then Agreements, review the AWS Business Associate Addendum, and accept it for the organization. Per AWS documentation, accepting at organization level covers all existing and subsequent member accounts. Download the accepted agreement and store it in the compliance repository.
7. **Verify coverage, then re-verify after every account creation.** AWS Artifact lists the accounts covered by the agreement. Capture that list with a date. Do not assume coverage: a BAA accepted on a single account does not extend to a new account created outside the organization.
8. **Confirm Catalyst is inside the boundary, not beside it.** Catalyst works only through federated roles in HCA accounts. Catalyst's own AWS accounts are not used for HCA data, and no HCA data is copied into Catalyst tooling.
9. **Build the HIPAA service allowlist.** List every service in the design and confirm each appears on the AWS HIPAA Eligible Services Reference, which is updated periodically (last updated December 9, 2026 at the time of writing), and note service caveats: RDS is eligible for SQL Server, MySQL, Oracle, PostgreSQL, Db2, and MariaDB engines only; CloudFront excludes delivery through embedded points of presence; WorkDocs excludes one feature. Record the date of the reference list in the file, because the list changes. Anything not on the list is blocked from PHI by design, including AI services that look similar to eligible ones.
10. **Attach service control policies.** Deny regions outside us-east-2 and us-west-2 (with the standard exceptions for global services); deny disabling or deleting CloudTrail, GuardDuty, Config, Security Hub, and KMS keys; deny public S3 ACLs; deny iam:CreateAccessKey for human principals; deny leaving the organization; require IMDSv2. Test in staging first: an over-broad SCP can break deployments in ways that are hard to diagnose.
11. **Enable detective controls before the first workload exists.** Organization CloudTrail trail, GuardDuty with a delegated administrator in shared services, Config recorder and the HIPAA conformance pack, Security Hub CSPM with AWS Foundational Security Best Practices and NIST SP 800-53 Rev 5, EBS default encryption, account-level S3 Block Public Access, IAM Access Analyzer. Guardrails must be live before PHI arrives, not after.
12. **Set human access.** IAM Identity Center, federated to HCA's identity provider if one exists, SCIM provisioning, MFA enforced, privileged access requiring phishing-resistant MFA. Permission sets: HCA-Admin (break-glass, approval required), HCA-SecurityAudit, HCA-ReadOnly, Catalyst-Engineer (non-production admin, production read only plus pipeline deployment), Catalyst-OnCall (time-bound Session Manager access). No IAM users with console passwords.
13. **Start the BAA and vendor register.** One row per vendor: legal entity, service, whether it creates, receives, maintains, or transmits PHI, BAA status and date, renewal date, owner. GitHub, Slack, and PagerDuty sit outside the PHI path by design; record that decision and the reason, and revisit it if alert content ever includes patient data.

**Done when:** the organization has four accounts; root has hardware MFA and no access keys; the organization BAA is accepted, downloaded, and the covered-account list is captured; the service allowlist is signed by the HCA Security Officer with the reference-list date; SCPs are attached to the workload OU and tested; CloudTrail, GuardDuty, Config, and Security Hub are active in every account; budgets and tags are live; the vendor register is approved.

**Verification:** `aws organizations list-accounts`, `aws cloudtrail describe-trails`, `aws guardduty list-detectors` per account, `aws budgets describe-budgets` run in each account, and a screen capture of the active agreement in AWS Artifact.

## 2. Infrastructure as code: Terraform, CDK, or CloudFormation (Phase 2)

### 2.1 Comparison

| Criterion | Terraform (AWS provider) | AWS CDK | CloudFormation |
| --- | --- | --- | --- |
| Authoring language | HCL, declarative | TypeScript, Python, Java, C#, Go, compiled to CloudFormation | YAML or JSON templates |
| State | Explicit state file, must be secured and locked | Managed by CloudFormation stacks | Managed by CloudFormation stacks |
| Plan and review | Plan file is a reviewable, archivable artifact | Synthesized template is reviewable; no equivalent of a plan diff | Change sets |
| Drift detection | terraform plan plus scheduled runs | CloudFormation drift detection, partial coverage | Drift detection, partial coverage |
| Rollback | Forward fix, or revert commit; no automatic stack rollback | Stack rollback on failure | Stack rollback on failure |
| New AWS features | Provider usually catches up within days, sometimes longer | Same day if CloudFormation supports it; CDK L1 constructs follow quickly | Same day |
| Escape hatches | Can call any AWS API, assume roles, manage non-AWS resources | L2 and L3 constructs can be verbose for narrow cases | Custom resources and macros, more mechanical |
| Policy as code | Checkov, tfsec, OPA, Trivy config | cdk-nag, Checkov | cfn-guard, Config rules |
| Ecosystem | Very large registry, mature community modules | AWS-maintained constructs, fewer opinionated modules | AWS quick starts, sample templates |
| HIPAA-eligible service status | Not an AWS service, so eligibility is not the question; the account and workload controls carry the compliance | Synthesizes to CloudFormation, an eligible service | Eligible service |
| Team fit | Common in cloud and security teams, easy to hire for | Natural if the team is already fluent in TypeScript or Python CDK | Native, verbose for large estates |

### 2.2 Recommendation

**Use Terraform, AWS provider version 6.x, with S3 remote state and native S3 state locking.**

Reasons: the plan artifact is the evidence that a reviewer approved exactly what will be applied, which matters in a compliance review; the module ecosystem for VPC, RDS, KMS, and GuardDuty patterns is mature and readable by an auditor; Checkov, Trivy, and OPA cover policy as code without extra glue; and the same tooling can manage non-AWS pieces of the pilot (DNS, identity provider configuration) that CloudFormation cannot. CloudFormation and CDK inherit the compliance posture of an eligible AWS service, which is a real advantage, but that advantage does not replace the controls themselves, and it comes with slower review cycles and a weaker diff story.

When to choose otherwise: if HCA mandates AWS-native tooling or an AWS partner will operate the environment, use CDK in TypeScript with cdk-nag, which is the friendlier of the two native options and still produces CloudFormation for stack rollback. Do not run two tools against the same resources; pick one and enforce it with a pipeline.

### 2.3 Repository and module structure

```
hca-hipaa-platform/
  bootstrap/                    # organizations, accounts, state bucket, OIDC provider
    main.tf
    README.md
  environments/
    staging/
      backend.tf  providers.tf  main.tf  variables.tf  staging.tfvars
    prod/
      backend.tf  providers.tf  main.tf  variables.tf  prod.tfvars
  modules/
    network/                    # VPC, subnets, NAT, endpoints, flow logs
    kms/                        # one customer managed key per data store
    storage/                    # PHI, logs, and artifact buckets
    database/                   # RDS PostgreSQL, parameter group, monitoring
    iam/                        # task roles, boundaries, break-glass
    compute/                    # ECR, ECS cluster and service, ALB, WAF
    observability/              # CloudTrail, Config, GuardDuty, alarms
    voice/                      # Vapi secret, webhook secret, SNS, SQS
    backup/                     # vault, vault lock, plans, cross-region copy
  policies/
    scp-region-deny.json
    scp-protect-security-services.json
    kms-key-policy-phi.json
    iam-permission-boundary.json
  app/
    Dockerfile
    pyproject.toml
    alembic.ini
    migrations/
    src/hca_api/
      main.py  config.py
      api/health.py  api/webhooks_vapi.py  api/appointments.py  api/patients.py
      services/scheduling.py  services/phi.py  services/audit.py  services/vapi_client.py
      db/models.py  db/repositories.py  db/session.py
    tests/unit  tests/integration  tests/contract  tests/fakes
  docs/
    architecture.md
    phi-data-flow.md
    baa-register.md
    hipaa-control-mapping.md
    decisions/0001-terraform.md
    runbooks/incident-response.md  runbooks/break-glass.md
    runbooks/key-rotation.md  runbooks/restore.md
  scripts/
    bootstrap-state.sh
    verify-phase.sh
  .github/workflows/
    terraform-plan.yml  terraform-apply.yml  app-ci.yml  app-deploy.yml  drift-check.yml
```

Each module holds main.tf, variables.tf, outputs.tf, versions.tf, and a README stating which HIPAA controls it supports. Module boundaries follow data stores, not teams, so a reviewer can answer which key protects which bucket by reading one directory.

### 2.4 State, locking, and review evidence

State is a PHI-adjacent asset: it contains resource attributes, sometimes connection strings and generated passwords. Store it in a dedicated bucket in the shared-services account, encrypted with a dedicated KMS key, versioned, public access blocked, with access limited to the deployment role and two named human roles. Use the S3 native lockfile (use_lockfile = true, available since Terraform 1.10) rather than a DynamoDB table, and pin Terraform and provider versions in versions.tf.

```hcl
terraform {
  backend "s3" {
    bucket       = "hca-tfstate"
    key          = "prod/terraform.tfstate"
    region       = "us-east-2"
    encrypt      = true
    kms_key_id   = "alias/hca-tfstate"
    use_lockfile = true
  }
}
```

Mark variables that hold secrets with sensitive = true and never write them to tfvars. Where a resource must read a secret at apply time, reference a Secrets Manager data source and keep the value out of outputs.

**Done when:** the repository has branch protection, CODEOWNERS, signed commits required, and secret scanning push protection; bootstrap has produced the state bucket, KMS key, and GitHub OIDC provider; terraform plan in staging returns no changes on a clean tree; a deliberately introduced change is caught by Checkov in CI; the plan artifact is archived to S3 with Object Lock.

## 3. Build phases

| Brief workstream | Phase here |
| --- | --- |
| Network (VPC, subnets, NAT) | Phase 3 |
| Encryption (KMS) | Phase 4 |
| Data (RDS, S3) | Phase 5 |
| IAM | Phase 6 |
| Compute | Phase 7 |
| Logging and monitoring | Phase 8 |
| Deploy the agent | Phase 9 |
| Integrate the voice AI vendor | Phase 10 |
| Test | Phase 11 |

### Phase 3: Network

1. Create a VPC in us-east-2 with a /16 (10.40.0.0/16) and six subnets across two availability zones: public /24 (load balancer and NAT gateways only), private application /20 for Fargate tasks, private data /20 for RDS. Tag each subnet with tier and DataClass.
2. Attach an internet gateway to the public route tables only. Give the private and data route tables a local route plus the S3 gateway endpoint, and no default route to the internet for the data tier.
3. Create one NAT gateway per availability zone with an elastic IP. Two gateways cost more than one but remove a single-AZ failure that would take every outbound call down.
4. Create interface endpoints for ECR (api and dkr), Secrets Manager, KMS, CloudWatch Logs, CloudWatch monitoring, STS, SNS, SQS, and Lambda, plus the S3 gateway endpoint. Endpoints keep registry pulls and key operations on the AWS network and cut NAT data charges.
5. Write security groups that reference each other, not CIDR ranges: sg-alb accepts 443 from the internet, sg-app accepts 8080 from sg-alb only, sg-db accepts 5432 from sg-app only, sg-endpoints accepts 443 from sg-app. No security group has a 0.0.0.0/0 egress rule except the NAT path.
6. Enable VPC flow logs for all subnets to a dedicated CloudWatch log group encrypted with a customer managed key. Retain one year in CloudWatch and archive to the log bucket.
7. Record the decision on network ACLs in the decisions folder. The recommendation is to leave NACLs at default and enforce with security groups, because hand-written NACL rules are a common source of outages during incident response.
8. Optional for production only: AWS Network Firewall in front of the NAT gateways with a domain allowlist (Vapi API, AWS endpoints, operating system patch sources). At pilot scale it adds meaningful monthly cost, so record it as an accepted risk with a review date if it is deferred.
9. Review egress paths as a data flow question, not a networking question. The API needs outbound 443 to Vapi and to AWS endpoints, and nothing else. Anything that pushes PHI to a domain outside the BAA register is a finding.

**Done when:** six subnets exist with the expected tags and route tables; two NAT gateways are available; endpoints are available; flow logs are delivering; sg-db has exactly one inbound rule; no task or database has a public IP; the egress list matches the BAA register.

**Verification:** `aws ec2 describe-subnets`, `aws ec2 describe-route-tables`, `aws ec2 describe-nat-gateways`, `aws ec2 describe-vpc-endpoints`, `aws ec2 describe-security-groups` filtered for 0.0.0.0/0 ingress.

### Phase 4: Encryption (KMS)

1. Create one customer managed key per data store with clear aliases: alias/hca-prod/rds, alias/hca-prod/s3-phi, alias/hca-prod/s3-logs, alias/hca-prod/secrets, alias/hca-prod/ebs, alias/hca-prod/cloudwatch, alias/hca-prod/backup. Separate keys limit blast radius and make CloudTrail decryption events meaningful.
2. Enable automatic rotation on every key. AWS rotates customer managed key material annually by default when rotation is enabled; a custom period is available and is not needed here. Rotation is transparent to RDS, S3, and Secrets Manager.
3. Write key policies that name the account root with a break-glass condition, the service principals that need the key (logs with source account and source ARN conditions, CloudTrail, RDS, S3), and the exact roles that encrypt and decrypt. Deny kms:ScheduleKeyDeletion and kms:DisableKey for everyone except a break-glass role, and generate an alarm on both events.
4. Keep all keys single-region except the backup key, which needs a companion key in us-west-2 for cross-region copies. Do not grant cross-account access.
5. Confirm that CloudWatch log groups, the CloudTrail trail, the backup vault, EBS volumes, the RDS instance, and the S3 buckets all name a specific key, not the AWS managed default key. The default aws/s3 key does not give per-store access control and does not produce per-key audit separation.
6. Document the crypto period and the answer to key loss: who can restore, how, and how long it takes. Losing a key is losing the data, and that is a contingency plan item, not only a security item.

**Done when:** `aws kms get-key-rotation-status` returns true for every key; every data store reports a customer managed key ARN; the key policy review is signed; an alarm fires on a test ScheduleKeyDeletion call; `aws kms list-keys` contains only the expected set.

### Phase 5: Data (RDS and S3)

**RDS for PostgreSQL**

1. Create a DB subnet group across the two data subnets, a parameter group with rds.force_ssl = 1, ssl_min_protocol_version = TLSv1.2, and pgaudit enabled through shared_preload_libraries, and an enhanced monitoring role.
2. Create the instance: PostgreSQL 16 or 17, Multi-AZ, Graviton instance class (db.m7g.medium for production, db.t4g.medium for staging), gp3 storage encrypted with the RDS key, autoscaling to four times the initial size, 35-day backup retention, point-in-time recovery, deletion protection, copy tags to snapshots, no public access.
3. Confirm the setting that is easy to miss: storage encryption, backup encryption, and snapshot encryption all take the key at creation. A database created unencrypted cannot be encrypted in place later without a snapshot restore, which is why this phase follows Phase 4.
4. Export the postgresql and upgrade logs to CloudWatch Logs and enable Performance Insights with the CloudWatch key. Enable pgaudit for DDL and role changes so schema and privilege changes are recorded independently of the application.
5. Put the master credentials in Secrets Manager with RDS-managed rotation every 30 days. Application access uses that secret; human support access uses IAM database authentication with short-lived tokens, never the master password.
6. Allow ingress only from sg-app on 5432, and confirm from a laptop that the connection times out rather than reaching an authentication prompt.

**S3**

7. Create three buckets: hca-prod-phi-recordings for call recordings and transcripts, hca-prod-logs for CloudTrail, ALB, WAF, and flow log archives, and hca-prod-artifacts for exports. Each has versioning, account-level and bucket-level Block Public Access, SSE-KMS with its own key, and a bucket policy that denies non-TLS requests, denies s3:PutObject without the expected encryption, and denies delete for the logs bucket.
8. Turn on Object Lock on the logs bucket in compliance mode with a six-year default retention, matching the six-year documentation retention in 45 CFR 164.316(b)(2)(i). Set governance-mode retention with a shorter window for recordings, driven by HCA policy and payer requirements rather than by convenience.
9. Add lifecycle rules: abort incomplete multipart uploads after seven days, move recordings to a colder storage class after 90 days, expire at the end of the retention period, expire noncurrent versions.
10. Enable CloudTrail data events for all three buckets instead of relying on S3 server access logs. Data events record object-level reads, which is what an audit will ask for.
11. Document the retention decision for recordings. If recordings are part of the designated record set, the retention follows the clinical record policy and may exceed six years; that call belongs to the HCA Security Officer, in writing, before go-live.

**Done when:** `aws rds describe-db-instances` shows StorageEncrypted true, MultiAZ true, PubliclyAccessible false; rds.force_ssl is 1 in the parameter group; the buckets return the expected encryption, public access block, versioning, and Object Lock configuration; a PutObject without TLS or with the wrong key fails; a copy of the retention memo is in the compliance repository.

### Phase 6: IAM

1. Create the ECS task execution role: ECR pull, CloudWatch Logs write to one log group, secretsmanager:GetSecretValue on named secrets only, with a permission boundary attached.
2. Create the task role for the application: s3:GetObject and s3:PutObject on the recordings prefix only, kms:Decrypt and kms:GenerateDataKey on the PHI key only, secretsmanager:GetSecretValue on the Vapi secret, sns:Publish on one topic, and no wildcard actions or resources. Distinct roles for the API and for the migration task.
3. Create GitHub OIDC roles per account and per environment: a read-only plan role and an apply role. The trust policy restricts the sub claim to the repository, branch, and GitHub environment, for example repo:hca/hipaa-platform:environment:prod. Without a condition on the subject, any repository in GitHub could assume the role.
4. Create the break-glass role with AdministratorAccess but an explicit deny on disabling trail, GuardDuty, and Config, plus mandatory session tagging and an alarm on every assumption. Break-glass credentials are held by HCA, not Catalyst.
5. Enable IAM Access Analyzer in every account for external access and unused access findings, and review unused access quarterly. Findings of public or cross-account access are treated as incidents until proven intentional.
6. Confirm there are no access keys in any account, and that the SCP denies creating them. All machine access uses roles, OIDC, or instance and task metadata.
7. Run `aws iam simulate-principal-policy` against the task role for the expected allow and deny cases and keep the output as evidence.

**Done when:** the task role passes the simulate tests; Access Analyzer reports no unexpected external findings; account access key count is zero; the trust policies contain subject conditions; the break-glass alarm fires on a test assumption.

### Phase 7: Compute

1. Create an ECR repository with immutable tags, scan on push, and a lifecycle policy that keeps the last 30 images. Immutable tags stop a redeploy from silently using different code under the same name.
2. Create the ECS cluster with Container Insights, and an ALB in the public subnets with an ACM certificate, TLS 1.2 minimum policy, HTTP to HTTPS redirect, and access logs to the logs bucket.
3. Attach AWS WAF to the ALB with the AWS managed common rule set, known bad inputs, and a rate-based rule. The webhook path is public by necessity; HMAC verification does the real authentication, and WAF reduces noise.
4. Create the Fargate service: two tasks minimum across two availability zones, 1 vCPU and 2 GB for the API, deployment circuit breaker with rollback, minimum healthy percent 100 and maximum 200, health check on /healthz with a 10-second interval, deregistration delay 30 seconds.
5. Inject secrets through the task definition secrets block, not as plain environment variables, and put non-secret configuration in SSM Parameter Store. Nothing sensitive in an environment variable that appears in the console or in a task description.
6. Enable ECS Exec for break-glass debugging, with session logging to S3 and CloudWatch, and no standing permission for engineers.
7. Configure autoscaling on CPU at 60 percent and on ALB request count, with a maximum of six tasks. Confirm the pilot's expected load (a few concurrent calls) is far below that ceiling and that the ceiling is a cost guardrail, not a capacity plan.

**Done when:** the service is stable with two tasks in two availability zones; HTTPS returns 200 on /healthz; HTTP redirects; WAF is attached and logging; tasks have no public IP; the deployment history shows one active deployment; a container with the previous image tag deploys and rolls back cleanly.

### Phase 8: Logging and monitoring

1. Create the organization trail: multi-region, all management events, S3 data events for the three buckets, KMS encryption with the logs key, log file validation, delivery to CloudWatch Logs, and storage in the log archive account's logs bucket behind Object Lock.
2. Deploy the Config organization aggregator, record all supported resource types in all regions, and apply the AWS Config conformance pack Operational Best Practices for HIPAA Security, which AWS validated against HIPAA control mappings. Enable automatic remediation for the small set of rules where remediation cannot cause an outage: public S3 access, unencrypted volumes, security groups open to the world, RDS public access, CloudTrail disabled.
3. Enable GuardDuty with a delegated administrator and all protection plans: S3, RDS login activity, Lambda, EKS, EC2 and EBS malware protection, and runtime monitoring. Route findings through EventBridge to Security Hub and to the on-call topic.
4. Enable Security Hub CSPM with the AWS Foundational Security Best Practices standard and NIST SP 800-53 Rev 5, with cross-region aggregation. Triage high and critical findings weekly; medium findings monthly.
5. Enable Inspector for ECR image scanning and Lambda, and Macie on the account to inventory and classify S3 data. Macie's value here is detecting PHI-like data in buckets that are not on the approved list, which is the failure mode a design review will not catch.
6. Build alarms for: root sign-in, console sign-in without MFA, CloudTrail changes, Config changes, IAM policy changes, KMS key deletion scheduled, S3 bucket policy changes, security group changes, GuardDuty findings at severity 7 or higher, RDS CPU and free storage, ALB 5xx rate, API p95 latency, webhook signature failures, and database connection failures. Alarms publish to an encrypted SNS topic that pages the on-call rota.
7. Keep PHI out of alerts. Alarm bodies carry resource identifiers and counts, not request payloads. If a monitoring vendor is added later, it needs a row in the BAA register or a written design decision that it never sees PHI.
8. Set log retention: audit-relevant CloudWatch log groups at 2,192 days (six years) where the setting allows, application logs 90 days in CloudWatch then archived to S3. Structure application logs as JSON with an allowlist of fields, and add a test that fails the build if a PHI field name appears in a log call.
9. Schedule a weekly log and finding review, recorded in a ticket template: GuardDuty findings, Security Hub changes, Config noncompliance, access key and unused access findings, backup job status. This is the 45 CFR 164.308(a)(1)(ii)(D) activity review, and the ticket is the evidence.

**Done when:** `aws cloudtrail get-trail-status` shows logging with no delivery error; the conformance pack reports compliance with a documented exception list; GuardDuty and Security Hub show all accounts; every alarm above has been tested at least once; the on-call rota receives a test page; the first weekly review ticket exists.

### Phase 9: Deploy the agent

1. Build the image in CI, push to ECR with the git SHA as tag, and record the image digest in the change ticket.
2. Run database migrations as a separate ECS task using the same image and a dedicated role, before the service update. Migrations follow expand and contract so the previous task definition can still run during a rollback.
3. Deploy to staging first with synthetic patient records generated by script, then to production through the approval gate in Section 4.
4. Confirm the endpoint surface: POST /v1/vapi/webhook for call events, POST /v1/vapi/tools/{name} for tool calls, GET /healthz, GET /readyz. Every mutating endpoint requires a valid HMAC signature and rejects replays by timestamp and nonce; tool calls are idempotent on the Vapi call identifier because Vapi retries.
5. Confirm the audit write path: one append-only row per access or change, with actor, action, resource, timestamp, request identifier, and source address. The application role has insert and select on that table and no update or delete grant.
6. Confirm data minimization: the API stores only the fields the scheduling workflow needs, transcripts are optional per HCA policy, and the patient context is fetched from the database at call time rather than embedded in the assistant configuration.
7. Run the rollback drill: deploy the previous image, confirm the service returns to healthy, then deploy current again.

**Done when:** staging completes a synthetic booking end to end; production runs two healthy tasks; a webhook with a bad signature returns 401 and is logged; a duplicate tool call produces one appointment; the audit table has the expected rows; the log scan finds no PHI fields; the rollback drill is recorded.

### Phase 10: Integrate the voice AI vendor

1. **Separate organizations.** Use a non-production Vapi organization for development and staging with synthetic data only, and a production organization for HCA. HIPAA mode is an organization-wide setting that applies to every assistant, so it cannot be scoped to one agent; keeping development outside it avoids accidental coverage claims and avoids paying for the compliance add-on twice.
2. **Buy and sign.** The Vapi HIPAA add-on is a paid compliance add-on. Enter the BAA recipient in the dashboard, review the BAA, and sign it. Store the executed BAA with AWS's in the register. Confirm in writing which subprocessors (speech to text, model, speech synthesis, telephony) hold BAAs and whether they are Vapi's or HCA's; add each to the register.
3. **Enable HIPAA mode and restrict providers.** HIPAA mode is enabled only from the dashboard, cannot be enabled through the API, and cannot be overridden per assistant. Change the assistant to HIPAA-compliant providers only; Vapi rejects configuration changes that select a non-compliant provider while the mode is on. Enable the current list from Vapi's Trust Center and record the date.
4. **Do not enable Zero Data Retention.** Vapi documents HIPAA mode and zero data retention as mutually exclusive. Choose HIPAA mode, since it is the one that carries the BAA and the compliant provider restriction.
5. **Keep PHI out of configuration.** Vapi's documentation limits PHI to the /call endpoint. Nothing in an assistant prompt, tool description, phone number label, or knowledge base should contain a patient name, date of birth, or condition. Patient context is retrieved by a tool call to the HCA API during the call, which also means the prompt can be reviewed and approved without exposing PHI.
6. **Authenticate the webhook both ways.** Create a credential in the Vapi dashboard, reference it by identifier on the assistant and on each tool, and prefer HMAC over a static bearer token. Store the shared secret in Secrets Manager, rotate it on the schedule in Section 4, and verify the signature server side on every request.
7. **Provision the number.** Use a carrier that will sign a BAA, or confirm that the Vapi-provided number's underlying carrier is covered. Add call recording announcement language at the start of every call. Nebraska allows recording with one party's consent under Neb. Rev. Stat. 86-290, but the announcement is included for callers in other states and because it is the safer practice.
8. **Handle artifacts correctly.** In HIPAA mode, recordings, transcripts, and logs sit in a private bucket and cannot be downloaded from the URLs returned in webhooks. The backend pulls the artifacts through the Vapi API with its private key, writes them to the HCA recordings bucket under the PHI key, stores a SHA-256 hash and retrieval timestamp, and records the link to the call identifier. A nightly job reconciles calls to artifacts and reports gaps.
9. **Leave structured output storage off for anything clinical.** Vapi does not store structured outputs in HIPAA mode by default. Enable storage only for non-PHI fields such as booked true or false, category, and satisfaction score, and record that decision. Enabling storage for outputs containing PHI would breach the Vapi BAA.
10. **Set the failure behavior.** Configure concurrency limits, a maximum call duration, a fallback transfer to the on-call number on provider error or timeout, and voicemail behavior. Confirm what the caller hears when Vapi is unavailable: a plain message and a working transfer, not silence.
11. **Write the clinical guardrails with the HCA clinical lead.** No diagnosis, no medication advice, no triage decisions. Mandatory escalation for red-flag symptoms to 911 or the on-call nurse. A human transfer option at every turn. The final script is signed by the clinical lead before any live call.

**Done when:** the Vapi BAA is executed and filed; HIPAA mode shows active; every provider is on the compliant list; a review of prompts, tools, labels, and knowledge base finds no PHI; a test call from an external phone books an appointment, writes to RDS, and produces a recording in the HCA bucket under the PHI key; an unsigned webhook is rejected; the register lists Vapi and each subprocessor.

### Phase 11: Test

Run the matrix in staging with synthetic data, then repeat the call journey in production during a supervised window with staff acting as callers.

| Area | Test | Pass criteria |
| --- | --- | --- |
| Scheduling | Book, reschedule, cancel | One appointment record per action, confirmation correct |
| Identity | Caller gives a date of birth misheard once | Agent reads back and confirms before writing |
| Escalation | Caller describes chest pain | Immediate transfer to on-call, no advice given |
| After hours | Call at 22:00 | Documented after-hours path, no dead end |
| Human transfer | Caller asks for a person | Transfer within 30 seconds, warm handoff message |
| Failure | Vapi or API unavailable | Caller hears the fallback message, transfer works |
| Webhook | Bad signature, replayed timestamp | 401, no state change, alert raised |
| Idempotency | Same tool call sent twice | One appointment, second call returns the first result |
| Load | Five concurrent calls, twenty per hour | No 5xx, p95 under target, no throttling |
| Resilience | Kill one task; force RDS failover | Service recovers, no data loss, alarms fire |
| Restore | Restore database from backup into staging | Data present, restore time recorded against RTO |
| PHI hygiene | Scan logs and alerts for identifiers | No findings |
| Accessibility | Slow speech, background noise, speakerphone | Agent confirms rather than guesses |

Load tests stay near expected pilot volume. AWS's penetration testing and stress testing policies prohibit flood-style testing; if volume testing is needed later, review the stress test policy first.

**Done when:** every row passes or has a signed exception; the restore drill produces a measured recovery time and recovery point; the test evidence is filed; the clinical lead signs the call journey observations.

## 4. CI/CD, secrets, and approval gates

1. **Repository controls.** Trunk-based development, short-lived branches, pull request required, two approvals for production paths, CODEOWNERS on policies/, modules/kms/, and modules/iam/, signed commits, Dependabot, secret scanning push protection, and required status checks.
2. **No static AWS credentials.** GitHub Actions assumes an IAM role through OIDC. The workflow requests id-token: write and contents: read, and the role's trust policy limits the subject to the repository, branch, and environment. No AWS access key exists in GitHub.
3. **Infrastructure pipeline.** Format, validate, tflint, Checkov, and Trivy config, then terraform plan on every pull request with the plan posted as a comment. Merge applies to staging automatically. Production apply is a manual dispatch that recomputes the plan, writes it to an artifact, and applies that exact artifact after approval; it does not re-plan between approval and apply.
4. **Application pipeline.** Lint and unit tests, static analysis, build, Trivy image scan that fails on high or critical, SBOM generation, push with an immutable tag, deploy to staging, smoke tests, then production behind the same gate.
5. **Approval gates.** GitHub Environments named staging and prod. Production requires two reviewers, at least one from HCA, and the approval expires after one hour. Deployments run inside an agreed change window. Database migrations are approved as a separate step from the application release.
6. **Secrets.** Runtime secrets live in Secrets Manager, configuration in SSM Parameter Store, and GitHub holds only non-AWS, non-PHI values such as a chat webhook. Secret material never appears in tfvars, tfstate, build logs, or container images. Rotation: database credentials every 30 days through RDS-managed rotation, webhook HMAC secret every 90 days with a dual-secret window for rollover, Vapi private key on offboarding or suspected compromise.
7. **PHI hygiene in CI.** No production data in CI, no CI connection to the production database, synthetic fixtures only, logs scanned for identifiers, build artifacts retained 90 days.
8. **Evidence.** Plan approvals, deployment records, and pipeline logs are archived to S3 with Object Lock for six years, so the deployment history is available at the same retention as other compliance documentation.
9. **Drift.** A nightly scheduled terraform plan -detailed-exitcode runs against production and alerts on any difference. Config covers out-of-band changes that do not show in state. Any console change must be backfilled into code within one business day or reverted.

```yaml
deploy-prod:
  environment: prod
  needs: plan
  permissions:
    id-token: write
    contents: read
```

**Done when:** a clean commit runs the full pipeline green; a production deploy attempt without approval is blocked and the attempt is visible in the audit log; no access keys exist in AWS or GitHub; the staging rollback runs from the pipeline; a plan approval is retrievable from the archive.

## 5. Validation

### 5.1 Penetration test

1. Scope the test to the HCA environment: the ALB hostname and API endpoints, webhook authentication, injection and SSRF through tool inputs, rate limiting, TLS configuration, S3 bucket policies, IAM privilege escalation paths, and RDS exposure from inside the VPC. Exclude AWS service internals, Vapi's platform, denial of service, and social engineering.
2. Confirm the test fits AWS policy. Under the AWS Customer Support Policy for Penetration Testing, no prior approval is needed for EC2, RDS, ALB, NAT Gateway, Lambda, ECS, Fargate, API Gateway, WAF, or CloudFront, and testers may run from another cloud provider. Denial of service, simulated denial of service, S3 bucket takeover, DNS zone walking, and subdomain takeover are prohibited, and any command-and-control or red team exercise needs the Simulated Events form. Send the rules of engagement to AWS support if there is any question about scope.
3. Sign rules of engagement: window, source addresses, emergency contact, stop conditions, data handling. The tester signs an NDA, and a BAA if there is any chance of exposure to real PHI. Use synthetic records in staging for authenticated testing and production only for unauthenticated external testing.
4. Allowlist tester addresses in WAF for the window with an expiry date, and remove them when the window closes.
5. Require a report with CVSS scoring, reproduction steps, and evidence, plus a retest letter. Critical and high findings are remediated before go-live; medium findings need an owner and a date; anything unresolved is documented in the risk analysis with a decision by the Security Officer.
6. Feed the report into the annual evaluation required by 45 CFR 164.308(a)(8) and into the risk analysis. Retain for six years. Schedule the next test annually and after any major change to the call path or data model.

### 5.2 HIPAA compliance checklist

| 45 CFR | Requirement | How this build meets it | Evidence |
| --- | --- | --- | --- |
| 164.308(a)(1)(ii)(A) | Risk analysis | Pen test, Well-Architected review, design review, BAA inventory | Signed risk analysis |
| 164.308(a)(1)(ii)(B) | Risk management | Remediation register with owners and dates from each assessment | Risk register |
| 164.308(a)(1)(ii)(D) | Activity review | Weekly review ticket for GuardDuty, Security Hub, Config, backups | Review tickets |
| 164.308(a)(3) | Workforce security | Joiner, mover, leaver process with HCA HR; access review each quarter | Access review record |
| 164.308(a)(4) | Information access | Role-based database grants, S3 prefix policies, no shared accounts | IAM and policy review |
| 164.308(a)(5) | Awareness and malicious software | HCA training program; image scanning, GuardDuty malware protection | Training records, scan results |
| 164.308(a)(6) | Incident procedures | Written runbook, on-call rota, breach assessment and 60-day notification workflow | Tabletop notes |
| 164.308(a)(7) | Contingency plan | Multi-AZ, backups, cross-region copies, restore drill, documented RTO and RPO | Restore test record |
| 164.308(a)(8) | Evaluation | Pen test, technical evaluation, Well-Architected review, annual repeat | Reports |
| 164.308(b) | Business associate contracts | AWS, Vapi, carrier, subprocessors in the register | Executed BAAs |
| 164.310(a) | Facility access | Inherited from AWS; no HCA server rooms in scope | AWS SOC 2 report from Artifact |
| 164.310(d) | Device and media | No PHI on endpoints; browser access only; media never leaves AWS | Policy and attestation |
| 164.312(a)(1) | Access control | Unique identities, least privilege, role-based access | IAM configuration |
| 164.312(a)(2)(iii) | Automatic logoff | Idle timeouts in the identity provider and Session Manager | IdP settings |
| 164.312(a)(2)(iv) | Encryption at rest | Customer managed keys for every store, rotation enabled | Key status output |
| 164.312(b) | Audit controls | CloudTrail, Config, flow logs, pgaudit, application audit table | Retention settings, sample records |
| 164.312(c) | Integrity | Versioning, Object Lock, log file validation, artifact hashes | Bucket and trail configuration |
| 164.312(d) | Person authentication | MFA for all users, phishing-resistant for administrators, no IAM users | IdP configuration |
| 164.312(e) | Transmission security | TLS 1.2 minimum, HSTS, signed webhooks, no plaintext endpoint | TLS scan output |
| 164.316(b)(2)(i) | Six-year documentation retention | Compliance bucket with Object Lock, pipeline evidence archived | Bucket configuration |

The checklist is prepared from the current Security Rule text. HHS published a proposed Security Rule update on January 6, 2025 (90 FR 898) that would remove the required and addressable distinction and add explicit cybersecurity requirements; the final rule has been delayed, with a reported target of 2027, and is not in force. Design choices here (asset inventory, encryption everywhere, MFA, logging, incident response, backup testing) anticipate the parts of the proposal that are widely expected to survive, but the plan does not claim compliance with a rule that has not been finalized.

Note also that AWS Audit Manager, which offered prebuilt HIPAA frameworks, is no longer open to new customers. Evidence collection therefore relies on the Config conformance pack, Security Hub exports, and a maintained compliance repository rather than an Audit Manager assessment.

### 5.3 AWS Well-Architected review

1. Create a workload in the AWS Well-Architected Tool and add the Healthcare Industry Lens from the Lens Catalog alongside the general framework. The lens was published in November 2022 and is older than the current HIPAA proposals, so treat its references as a starting point and reconcile against the current rule text and the checklist above.
2. Answer the questions with the team, not in one sitting by one person. The valuable output is the disagreement about recovery objectives, key management, and who can approve a production change.
3. Record high risk and medium risk issues with owners and dates. Typical findings at this stage: single NAT gateway if cost cutting is pushed too far, no restore drill yet, alert routing to email, an assistant prompt that embeds patient context.
4. Re-run the review after remediation and save a milestone. Repeat annually and after significant change to the call path, the data model, or the vendor list.
5. Where available, involve an AWS solutions architect or an AWS partner for a formal review; the review is a discussion with evidence, not a certificate.

**Done when:** the pen test report is closed for critical and high findings with a retest letter; the checklist is signed section by section by the HCA Security Officer; the Well-Architected review has no open high risk issues or each has a signed acceptance; the evidence pack is complete and indexed.

## 6. Go-live checklist

**Contractual and governance**

- [ ] AWS BAA accepted at organization level, PDF filed, covered accounts listed
- [ ] Vapi BAA executed, HIPAA mode active, subprocessors in the register
- [ ] Carrier BAA or documented coverage for the phone number
- [ ] Catalyst BAA with HCA signed, with flow-down terms
- [ ] Risk analysis signed; risk register has no unaccepted high items
- [ ] Policies reviewed: acceptable use, incident response, remote access, retention, BYOD

**Security and technical**

- [ ] Pen test critical and high findings closed and retested
- [ ] Well-Architected review complete, high risks closed or accepted in writing
- [ ] Config conformance pack at target compliance with a documented exception list
- [ ] Root access key count zero; no IAM users; MFA enforced; break-glass tested and held by HCA
- [ ] Alarms tested, on-call rota published, escalation path includes HCA leadership
- [ ] Backups running, restore drill completed, RTO and RPO measured and accepted
- [ ] Key rotation enabled, key recovery procedure documented
- [ ] Retention configured for recordings, transcripts, and logs, with the memo on record
- [ ] Incident response runbook includes breach assessment and the 60-day notification path

**Clinical and operational**

- [ ] Call scripts signed by the clinical lead; no diagnosis, no medication advice
- [ ] Red-flag escalation to 911 or on-call nurse tested with real staff
- [ ] Human transfer tested from a mobile phone on a different carrier
- [ ] After-hours, weekend, and holiday behavior confirmed, including voicemail and callbacks
- [ ] Staff trained on the agent's limits and on how to report a bad call
- [ ] Log review, patch, and access review cadences assigned with named owners
- [ ] Support model agreed: who is paged, response times, vendor escalation contacts

**Cutover**

- [ ] Change ticket approved with named approver and window
- [ ] Rollback plan documented and tested: repoint number to the old answering service
- [ ] Old process kept for one week as a parallel path
- [ ] Pilot group chosen, success measures agreed (answer rate, booking rate, transfer rate, complaints)
- [ ] Communications sent to staff, referral sources, and callers where required
- [ ] Post-launch review scheduled at 7 and 30 days

## 7. Open items carried into the live engagement

- Vapi's current subprocessor list, per-provider BAA status, and retention or deletion options for call artifacts in HIPAA mode; get this in writing before the first live call.
- Whether call recordings are part of HCA's designated record set, which sets the retention period and the eDiscovery process.
- Nebraska and payer retention requirements for home care records, which may exceed six years.
- Carrier choice and BAA status for the phone number.
- 42 CFR Part 2 exposure if any client records include substance use disorder treatment, which triggers separate consent and security obligations.
- Budget for the Vapi compliance add-on, AWS Business Support, and the annual pen test.
- Whether outbound calling is in scope later; outbound introduces TCPA and Medicare marketing rules that are outside this plan.

## Sources

- AWS HIPAA Eligible Services Reference: https://aws.amazon.com/compliance/hipaa-eligible-services-reference/
- AWS Artifact, managing agreements: https://docs.aws.amazon.com/artifact/latest/ug/managing-agreements.html
- AWS Well-Architected Healthcare Industry Lens: https://docs.aws.amazon.com/wellarchitected/latest/healthcare-industry-lens/healthcare-industry-lens.html
- AWS Config, Operational Best Practices for HIPAA Security: https://docs.aws.amazon.com/config/latest/developerguide/operational-best-practices-for-hipaa_security.html
- AWS Audit Manager HIPAA framework and availability notice: https://docs.aws.amazon.com/audit-manager/latest/userguide/HIPAA-omnibus-rule.html
- AWS penetration testing policy: https://aws.amazon.com/security/penetration-testing/
- Amazon GuardDuty overview: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html
- AWS Backup Vault Lock: https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html
- AWS KMS key rotation: https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html
- Terraform S3 backend: https://developer.hashicorp.com/terraform/language/backend/s3
- Terraform AWS provider 6.0: https://www.hashicorp.com/en/blog/terraform-aws-provider-6-0-now-generally-available
- GitHub OIDC with AWS: https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services
- Vapi HIPAA compliance: https://docs.vapi.ai/security-and-privacy/hipaa
- Vapi server authentication: https://docs.vapi.ai/server-url/server-authentication
- 45 CFR 164.312, technical safeguards: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.312
- 45 CFR 164.316, policies and documentation: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.316
- HIPAA Security Rule NPRM, 90 FR 898: https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information
- HHS Security Rule NPRM overview: https://www.hhs.gov/hipaa/for-professionals/security/hipaa-security-rule-nprm/index.html
- Nebraska Revised Statute 86-290: https://nebraskalegislature.gov/laws/statutes.php?statute=86-290
- HIPAA Journal, updates and status: https://www.hipaajournal.com/hipaa-updates-hipaa-changes/



---

# 5. Cost Analysis

### Basis of estimate

All figures are monthly, in USD, and were retrieved on 20 December 2026 from the public pricing pages of AWS, Vapi and Twilio. The reference design runs in US East (Ohio), the closest AWS region to Norfolk, Nebraska, and the prices below use US East (N. Virginia) list rates. For the compute, NAT gateway, load balancer and Fargate rates checked, the two regions are identical; other line items differ by cents. No private pricing, credits or enterprise discount terms are assumed.

Two operating volumes are modeled, plus a higher volume reference point used only for sensitivity:

| Scenario | Calls per month | Average call length | Billable voice minutes |
| --- | --- | --- | --- |
| Low | 300 | 4.0 min | 1,200 |
| Medium | 1,000 | 4.0 min | 4,000 |
| Scale reference | 2,500 | 4.0 min | 10,000 |

Each line is marked with its basis. Quoted means a published rate. Derived means a published rate multiplied by a stated quantity. Estimate means a volume or usage assumption made for this model, not a price quoted by a vendor. Volume assumptions for logs, event counts and storage are the ones most likely to move after a pilot, and they should be replaced with measured values from the first two billing cycles.

### 1. AWS infrastructure

The reference architecture uses two Availability Zones: a public Application Load Balancer protected by AWS WAF, ECS Fargate tasks in private subnets, RDS for PostgreSQL with Multi-AZ, S3 with SSE-KMS, and no bastion host (systems access goes through AWS Systems Manager Session Manager). Traffic to third party APIs, including Vapi, leaves through NAT gateways. All services listed are HIPAA eligible under the AWS Business Associate Addendum, which is accepted at no charge in AWS Artifact.

| AWS service | Configuration assumed | Low | Medium | Basis |
| --- | --- | --- | --- | --- |
| NAT gateways | 2 gateways, 1 per AZ, at 0.045 USD per hour | 65.70 | 65.70 | Quoted |
| NAT data processing | 40 GB and 120 GB at 0.045 USD per GB | 1.80 | 5.40 | Estimate volume |
| Public IPv4 addresses | 4 addresses (2 NAT gateways, 1 ALB across 2 AZs) at 0.005 USD per hour | 14.60 | 14.60 | Derived |
| VPC interface endpoints | 3 Systems Manager endpoints at 0.01 USD per hour | 21.90 | 21.90 | Quoted |
| ECS Fargate | 2 app tasks and 1 worker at low; 3 app tasks and 1 worker at medium, 1 vCPU and 2 GB each | 90.10 | 144.16 | Derived |
| RDS for PostgreSQL | db.t4g.medium, Multi-AZ, 0.129 USD per hour | 94.17 | 94.17 | Quoted |
| RDS storage | gp3, Multi-AZ, 50 GB and 80 GB at 0.23 USD per GB-month | 11.50 | 18.40 | Quoted |
| S3 storage | 250 GB and 400 GB of recordings, transcripts and logs at 0.023 USD per GB, plus requests | 6.75 | 11.20 | Estimate volume |
| KMS | 4 customer managed keys at 1 USD each, plus request charges | 5.00 | 6.00 | Quoted |
| Application Load Balancer | 0.0225 USD per hour plus LCU charges | 16.73 | 17.03 | Derived |
| AWS WAF | Protected resource charge plus inspected requests | 9.10 | 12.10 | Quoted |
| CloudTrail | Trail with S3 data events at 0.10 USD per 100,000 events | 2.50 | 6.50 | Estimate volume |
| CloudWatch | Logs ingestion at 0.50 USD per GB, 90 day retention, alarms | 12.65 | 26.60 | Estimate volume |
| GuardDuty | CloudTrail management event analysis, VPC flow and DNS analysis, RDS protection | 11.00 | 16.00 | Estimate |
| AWS Config | Configuration items, rule evaluations, one conformance pack | 38.00 | 52.00 | Estimate |
| AWS Backup | RDS and EBS recovery points, 35 day retention | 7.80 | 10.70 | Derived |
| Secrets Manager, Route 53, Lambda, SNS, ECR, data transfer | Small fixed footprint | 9.60 | 14.00 | Estimate |
| **AWS subtotal** | | **418.90** | **536.46** | |
| AWS Business Support+ | 9 percent of AWS charges, above the 29 USD minimum | 37.70 | 48.28 | Quoted rate |
| **AWS total** | | **456.60** | **584.74** | |

AWS WAF changes its pricing model on 1 February 2027, moving from per web ACL and per rule charges to a per protected resource and per request charge. The model above uses the new structure, at 7.30 USD per protected resource per month and 0.60 USD per million requests. Under the current structure of 5 USD per web ACL plus 1 USD per rule, the same configuration lands within about 1 USD per month.

Three lines deserve attention. NAT gateways are the largest fixed network cost at 65.70 USD per month before data processing, and AWS began charging for public IPv4 addresses on NAT gateways and load balancers in February 2024, which adds the 14.60 USD line. Fargate is used rather than EC2 because it removes operating system patching and host hardening from a five person home care office, at a premium of roughly 35 USD per month over two t4g.medium instances. AWS Config is the line most often underestimated: it is billed per configuration item recorded and per rule evaluation, and a conformance pack applied to every resource multiplies both.

### 2. Voice AI agent and telephony

Vapi publishes a hosting fee of 0.05 USD per minute with model usage passed through at cost. The calculator on the Vapi pricing page, set to 1,000 minutes with Deepgram, OpenAI and ElevenLabs selected, returns 82 to 129 USD per month. For a HIPAA workload, two Vapi charges dominate everything else. The HIPAA compliance add-on costs 2,000 USD per month per organization and includes the Data Processing Agreement and Business Associate Agreement; HIPAA mode also restricts the agent to HIPAA compatible model, voice and transcriber providers. The Core package at 29 USD per month adds a two business day support commitment, 30 day raw data retention, zero data retention and 10 concurrent calls, and is included in the totals below because production reception needs the support path and concurrency headroom.

| Voice component | Rate used | Low | Medium | Basis |
| --- | --- | --- | --- | --- |
| Vapi platform hosting | 0.05 USD per minute | 60.00 | 200.00 | Quoted |
| Speech to text (Deepgram via Vapi) | about 0.0095 USD per minute | 11.40 | 38.00 | Quoted range, midpoint |
| Model inference (OpenAI via Vapi) | about 0.015 USD per minute | 18.00 | 60.00 | Estimate, middle of quoted 0.0077 to 0.0452 range |
| Voice synthesis (ElevenLabs via Vapi) | about 0.019 USD per minute | 22.80 | 76.00 | Quoted range, midpoint |
| Telephony minutes (Twilio inbound to local number) | 0.0085 USD per minute | 10.20 | 34.00 | Quoted |
| Twilio local number | 1.15 USD per month | 1.15 | 1.15 | Quoted |
| Vapi Core package | 29 USD per month | 29.00 | 29.00 | Quoted |
| Vapi HIPAA compliance add-on | 2,000 USD per month | 2,000.00 | 2,000.00 | Quoted |
| **Voice and telephony total** | | **2,152.55** | **2,438.15** | |

The all inclusive marginal cost of a voice minute is therefore about 0.10 USD before fixed platform charges. At low volume the 2,000 USD HIPAA add-on accounts for 93 percent of the voice line and 68.5 percent of the entire monthly cost, which makes the voice platform a fixed cost decision for this client; even at 20,000 minutes per month the surcharge is still half of the voice line.

One point of interpretation needs to be flagged for the client's counsel. If the agent is configured so that no protected health information enters the conversation (for example it collects only a name and callback number and transfers to staff), the HIPAA add-on may not be required, and the same deployment would cost about 919 USD per month at low volume. Any scheduling or refill conversation involving a patient name, condition or appointment is protected health information, so this is a legal determination rather than a cost lever, and it should not be assumed away.

### 3. Third party HIPAA compliance and security tooling

| Tooling | Configuration assumed | Monthly | Basis |
| --- | --- | --- | --- |
| Compliance management platform | Entry tier at 99 USD per month plus 8 USD per office seat for 8 office users | 163.00 | Estimate, reported list pricing, vendor now quotes individually |
| Password manager with MFA | 1Password Business, 8 users at 8.99 USD per user | 71.92 | Quoted |
| Uptime monitoring and alerting | Hosted check service and on call paging | 25.00 | Estimate |
| Endpoint protection for admin workstations | 8 endpoints | 48.00 | Estimate |
| **Third party total** | | **309.92** | |

The client may already own parts of this stack. Password management and endpoint protection are commonly in place at a home care agency, and the compliance platform is often resold through a consultant. AWS Security Hub CSPM, which runs the HIPAA operational best practices standard, is not charged in these totals: its perpetual free tier covers 10,000 finding ingestions per account per month, which this environment should stay within, though that should be confirmed on the bill.

### 4. Total monthly cost

| Category | Low | Medium |
| --- | --- | --- |
| AWS infrastructure, including Business Support+ | 456.60 | 584.74 |
| Voice agent and telephony | 2,152.55 | 2,438.15 |
| Third party compliance and security tooling | 309.92 | 309.92 |
| **Total per month** | **2,919.07** | **3,332.81** |
| **All in cost per voice minute** | **2.43** | **0.83** |

| Sensitivity | 1,200 min | 4,000 min | 10,000 min |
| --- | --- | --- | --- |
| AWS infrastructure | 456.60 | 584.74 | 712.94 |
| Voice agent and telephony | 2,152.55 | 2,438.15 | 3,050.15 |
| Third party tooling | 309.92 | 309.92 | 309.92 |
| **Total** | **2,919.07** | **3,332.81** | **4,073.01** |
| **Cost per minute** | **2.43** | **0.83** | **0.41** |

Two conclusions follow from the shape of the total. First, the AWS footprint is 16 to 18 percent of the bill and is not the cost driver; the compliance surcharge and per minute voice charges are. Second, the fixed portion is so large relative to variable cost that the per minute figure falls by 83 percent between the low and scale scenarios without any renegotiation. Any business case should be built on calls handled and staff hours avoided, not on per minute comparisons with commodity answering services.

### 5. Cost optimization levers

| Lever | Action | Estimated monthly saving | Trade off |
| --- | --- | --- | --- |
| RDS Reserved Instance | db.t4g.medium Multi-AZ, 1 year, no upfront, 0.093 USD per hour instead of 0.129 | 26.28 | One year commitment |
| RDS Reserved Instance, 3 year | All upfront at 0.0607 USD per hour | 49.84 | Three year commitment, upfront payment |
| Rightsize RDS | db.t4g.small Multi-AZ at 0.065 USD per hour | 46.72 | Half the memory, 2 GB; needs a load test at medium volume |
| Compute Savings Plan | Fargate commitment, AWS advertises up to 50 percent | 18.02 at a 20 percent assumed rate | One or three year commitment |
| Single NAT gateway | Remove the second gateway and its public address, route through one AZ | 36.50 | Loses AZ isolation for outbound traffic; acceptable only with a short recovery plan |
| Fargate rightsizing | Run app tasks at 0.5 vCPU and 1 GB at low volume | 36.04 | Less headroom for concurrent calls and transcription bursts |
| CloudWatch log class | Infrequent Access log class at 0.25 USD per GB, 90 day retention | 5.00 to 11.00 | Slower queries on older logs |
| AWS Config | Periodic recording for static resources, trim rules to the HIPAA control set | about 15.00 | A daily rather than continuous configuration timeline for those resources |
| S3 lifecycle | Move recordings to Glacier Instant Retrieval after 90 days, expire per retention policy | about 2.00 now, growing with archive | Retrieval latency and per request charges |
| Vapi plan | Stay on Core; Pro is 10 percent of hosting with a 999 USD monthly minimum and only pays for itself if role based access control and an uptime commitment are required | none at these volumes | Pro also extends raw data retention to 180 days |
| Drop Business Support+ | Move to the included Basic tier | 37.70 to 48.28 | Loses the business response commitment on a system that answers phones around the clock |

Taken together, the low risk levers (Reserved Instance, Savings Plan, log class, Config tuning, lifecycle, Fargate rightsizing) reduce the AWS line by roughly 100 to 110 USD per month, about 22 to 24 percent, without changing the architecture. The single NAT gateway is the only lever that trades away resilience, and it should be treated as a decision for the client rather than a default.

The largest lever is architectural, not financial. Vapi's 2,000 USD monthly HIPAA fee is a flat platform charge that buys a signed Business Associate Agreement and a managed pipeline. A custom build on Twilio Programmable Voice, Amazon Transcribe streaming, Amazon Polly neural voices and an LLM on Amazon Bedrock would sit inside the AWS Business Associate Addendum instead, with Twilio signing a BAA for its HIPAA eligible voice products at no extra charge.

| Voice architecture | Low | Medium | Notes |
| --- | --- | --- | --- |
| Vapi plus Twilio (modeled above) | 2,152.55 | 2,438.15 | Managed pipeline, vendor BAA included in the 2,000 USD fee |
| Custom AWS native stack | 34.88 | 113.58 | Twilio minutes, Transcribe at 0.01 USD per minute, Polly neural at 16 USD per million characters, Bedrock model |
| Program wide total, custom | 801.40 | 1,008.24 | AWS and third party lines unchanged |

The custom stack is modeled at about 0.03 USD per voice minute: 0.0085 for inbound telephony, 0.01 for streaming transcription, roughly 0.005 for synthesized speech assuming the agent speaks about 40 percent of the call, and an estimated 0.005 for model inference. The savings are real, roughly 2,100 USD per month at low volume and 2,300 USD at medium, but they must be weighed against a build that is not a weekend project: streaming media handling, barge in, tool calling into the scheduling system, latency tuning, testing and ongoing maintenance. A budget placeholder of 150 to 250 engineering hours (estimate) puts the build near 10,000 to 25,000 USD at agency rates, so payback lands in the region of six to twelve months, after which the platform fee disappears from the run rate. For a practice run this is the single most important recommendation to put in front of the client: pilot on Vapi to learn call flow and call quality, then re-quote a native build once call volume and transcript quality are known.

### What the monthly figure excludes

| One time or annual item | Estimate | Basis |
| --- | --- | --- |
| Implementation and migration labor | 150 to 250 hours | Estimate, to be scoped |
| Third party penetration test and remediation | 3,000 to 6,000 USD per year | Estimate, market range |
| HIPAA security risk analysis | 2,000 to 5,000 USD | Estimate; required by the Security Rule, can be led internally |
| Legal review of BAAs, policies and notice of privacy practices | 1,000 to 3,000 USD | Estimate |
| Staff HIPAA training time and onboarding | Internal cost | Estimate |

Annualizing the three non labor items above adds roughly 500 to 1,170 USD per month to the first year, which does not change the conclusions but should be disclosed rather than left out of a budget request. Hardware, carrier porting fees, marketing and any AWS Marketplace subscriptions are excluded.

### Reading of the numbers

At 300 calls per month, the deployment costs about 2,919 USD per month, of which 69 percent is the Vapi HIPAA add-on and 16 percent is AWS. At 1,000 calls it costs about 3,333 USD, and the per call cost falls from 9.73 USD to 3.33 USD as the fixed platform charge spreads across more conversations. The AWS infrastructure is stable and predictable, the compliance and voice platform fees are the negotiation surface, and the only route to a materially lower run rate is to replace the managed voice platform with an AWS native build under the existing AWS Business Associate Addendum.

### Pricing sources

- AWS VPC (NAT gateway, public IPv4, interface endpoints): https://aws.amazon.com/vpc/pricing/
- AWS public IPv4 charge announcement: https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/
- AWS Fargate: https://aws.amazon.com/fargate/pricing/
- Amazon RDS for PostgreSQL: https://aws.amazon.com/rds/postgresql/pricing/
- Amazon EBS: https://aws.amazon.com/ebs/pricing/
- Amazon S3: https://aws.amazon.com/s3/pricing/
- AWS KMS: https://aws.amazon.com/kms/pricing/
- Elastic Load Balancing: https://aws.amazon.com/elasticloadbalancing/pricing/
- AWS WAF: https://aws.amazon.com/waf/pricing/
- AWS CloudTrail: https://aws.amazon.com/cloudtrail/pricing/
- Amazon CloudWatch: https://aws.amazon.com/cloudwatch/pricing/
- Amazon GuardDuty: https://aws.amazon.com/guardduty/pricing/
- AWS Config: https://aws.amazon.com/config/pricing/
- AWS Backup: https://aws.amazon.com/backup/pricing/
- AWS Support plans: https://aws.amazon.com/premiumsupport/pricing/
- AWS Price List API (instance, Reserved Instance and Fargate rates): https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.json
- Amazon Transcribe: https://aws.amazon.com/transcribe/pricing/
- Amazon Polly: https://aws.amazon.com/polly/pricing/
- AWS HIPAA eligible services reference: https://aws.amazon.com/compliance/hipaa-eligible-services-reference/
- AWS HIPAA compliance and Business Associate Addendum: https://aws.amazon.com/compliance/hipaa-compliance/
- Vapi pricing, including HIPAA add-on and Core package: https://vapi.ai/pricing
- Vapi billing and success packages: https://docs.vapi.ai/billing/pricing-and-success-packages
- Vapi HIPAA mode documentation: https://docs.vapi.ai/security-and-privacy/hipaa
- Twilio Programmable Voice pricing: https://www.twilio.com/en-us/voice/pricing/us
- Twilio HIPAA eligible products: https://www.twilio.com/en-us/hipaa
- 1Password Business pricing: https://1password.com/pricing/business
- Compliancy Group pricing tracker: https://pricingsaas.com/companies/compliancygroup/diffs/2026W37



---

# 6. Risk and Incident Response

**Practice run notice.** Catalyst AI Institute prepared this section for Home Care Advantage as part of a dry run. No production system, live protected health information (PHI), signed business associate agreement (BAA), or real call recordings exist yet. Everything below describes controls that have to be built, evidenced, and tested. Where the text says a control is verified, it means verification is a go-live gate, not a completed fact.

## 1. Scope, method, and the rules behind the model

Three HIPAA obligations frame this section:

- The Security Rule requires a documented risk analysis and a risk management program, 45 CFR 164.308(a)(1)(ii)(A) and (B). Both are required implementation specifications, not optional. OCR has built a dedicated enforcement initiative around risk analysis failures, and its April 2026 ransomware settlements brought that initiative to thirteen completed investigations.
- The Security Rule requires security incident procedures, 45 CFR 164.308(a)(6), and contingency provisions covering backup, disaster recovery, and emergency mode operation, 45 CFR 164.308(a)(7).
- The Breach Notification Rule, 45 CFR 164.400 to 164.414, sets the discovery rule, the sixty-day notice ceiling, and the documentation duties.

The method is asset-based threat enumeration, not a generic checklist. Start from what actually exists in the reference deployment: an Amazon S3 bucket holding call audio and transcripts, a small compute tier that receives webhook traffic and writes artifacts, IAM roles and keys, a KMS key, a Vapi organization with its speech-to-text, language model and text-to-speech subprocessors, a telephony carrier, the scheduling system, and the workforce's own devices. For each asset, enumerate who or what could act on it wrongly, and what the agency would have to do about it. That produces the seven scenarios below, which is a realistic rather than exhaustive list. The full inventory belongs in the written technology asset inventory and network map that the Security Rule requires as part of risk analysis and that HHS has proposed making an explicit standard.

Each scenario is rated on likelihood (one in five years or less is Low, roughly annual is Medium, more than once a year is High) and impact (confidentiality or safety harm, scale of individuals affected, and regulatory exposure). The ratings are judgments for planning, not measurements. The point is to force the ordering of spend.

### Table 1. Threat summary

| ID | Scenario | Likelihood | Impact | Primary consequence |
|---|---|---|---|---|
| T1 | Public or shareable S3 bucket | Low to Medium | High | Reportable breach of recordings at scale |
| T2 | Compromised IAM credentials | Medium | High | Bulk exfiltration using legitimate API calls |
| T3 | Insider misuse of access | High | Medium | Unauthorized viewing, small counts, hard to detect |
| T4 | Prompt injection: PHI disclosure or fabricated advice | Medium to High | High | Unauthorized disclosure plus patient safety harm |
| T5 | Recording stored or moved unencrypted | Medium | High | Loss of encryption safe harbor, reportable breach |
| T6 | Unpatched compute | Medium | High | Intrusion, ransomware, lateral movement |
| T7 | Third-party voice vendor breach | Low to Medium | High | Inherited breach, constrained notice timeline |

## 2. Threat model and mitigations

### T1. Misconfigured public S3 bucket

**Scenario.** A bucket policy, an ACL, or a presigned URL makes call recordings and transcripts readable by anyone with the link. The data is then indexed or shared. The same bucket typically holds the transcript JSON, which contains names, addresses, medications, and family details that were spoken aloud.

**Why it is realistic here.** S3 exposure remains one of the most common cloud data leaks. AWS now enables Block Public Access and disables ACLs by default for new buckets, which is a good indicator of how often those defaults were overridden in the past. Two paths defeat the defaults: an account or bucket setting deliberately changed by someone under pressure to share files, and presigned URLs, which are designed to bypass bucket policy and can be generated with an expiry measured in years. A pilot deployment built quickly by an integrator is exactly the setting where a 'just make it work' change survives into production.

**Consequence.** Every call in the bucket is disclosed. For a home care agency, that is almost certainly more than 500 individuals, which triggers individual notice, contemporaneous notice to HHS, and notice to prominent media outlets in Nebraska under 45 CFR 164.406.

**Mitigations.**

- *Technical.* Account-level Block Public Access with all four settings enabled, plus a service control policy that denies `s3:PutBucketAcl` and any `s3:PutBucketPolicy` granting public access. Bucket owner enforced so ACLs are disabled. Bucket policy with an explicit deny for requests that are not TLS. SSE-KMS with a customer managed key, and a bucket policy that denies `s3:PutObject` unless server-side encryption is specified. Server access logging and CloudTrail data events on the bucket, shipped to a separate log archive account. AWS IAM Access Analyzer for S3 to flag external access. AWS Config rules for public access blocks and encryption. Amazon Macie with the PHI managed data identifiers enabled to find health data in unexpected places. A canary object that nothing legitimate should read, with an alert on read. Lifecycle rules that delete audio after 30 days and transcripts after the retention period chosen by the agency, so the exposure window is bounded even if a misconfiguration occurs.
- *Administrative.* No sharing of PHI by link. If a clinician needs a recording, the approved path is the authenticated review player described in T5, not an S3 URL. Any presigned URL must be generated by the backend with an expiry of 15 minutes or less, using a role that can read only the one object. No real PHI in development, staging, or demos; use a synthetic patient set with obviously fake names.
- *Contractual.* The integrator's access to the bucket is through a scoped role, not a key, and that access is reviewed at contract renewal.

**Evidence required before go-live.** Account and bucket Block Public Access settings, the SCP in version control, Access Analyzer showing no external access findings, Config compliance for the encryption and public access rules, Macie inventory and findings report, a canary read test.

### T2. Compromised IAM credentials

**Scenario.** A long-lived access key sits on a developer laptop or in a CI variable. It is phished, stolen, or leaked in a repository. The attacker enumerates the account, lists buckets, downloads recordings, or uses the compute to mine cryptocurrency. A second variant: the webhook endpoint the voice platform calls is quietly pointed at an attacker-controlled host, or an SSRF flaw in that endpoint retrieves instance credentials from the metadata service.

**Why it is realistic here.** Phishing is the most common initial access route in health care, and HHS's Office for Civil Rights has published a cybersecurity newsletter dedicated to social engineering. Small agencies rarely have MFA on every system and rarely review who holds keys. Every integration needs programmatic access, and long-lived keys are the path of least resistance for an integrator working fast.

**Consequence.** Exfiltration that looks like normal API traffic, so perimeter controls do not object. Volume can be large and quick. Detection depends entirely on logging and anomaly detection being in place before the fact.

**Mitigations.**

- *Technical.* No long-lived IAM access keys for people. Workforce sign-in through IAM Identity Center with MFA. Services assume roles, instance profiles, or OIDC federation. One role per function (webhook writer, artifact reader, QA reviewer, administrator) with narrow resource ARNs and no wildcard actions. Permissions boundaries on every role. Secrets in AWS Secrets Manager with rotation, never in environment files or code. SCP denying root account use and denying creation of access keys. Root account with hardware MFA, no keys, and no email access by any single person. CloudTrail organization trail to a log archive account with S3 Object Lock, so an attacker cannot quietly delete the evidence. GuardDuty across the organization, with alerts routed to a monitored channel. Alarms on the specific API calls that signal credential abuse: `CreateAccessKey`, `CreateUser`, `AttachUserPolicy`, `PutBucketPolicy`, `DeletePublicAccessBlock`, `StopLogging`, `DeleteTrail`, and a console login without MFA. IMDSv2 enforced, and the webhook handler must verify the vendor signature before doing anything, which also reduces SSRF and spoofing risk.
- *Administrative.* Quarterly access review against the role list. Inventory of every credential, including the integrator's, with an owner and a removal date. Offboarding checklist that removes identity, roles, and any third-party console seats.
- *Contractual.* The integrator uses its own identity provider federation or a named role, and access ends at contract termination. Cyber insurance review.

**Evidence required before go-live.** Credential report showing zero IAM user access keys, GuardDuty enabled and finding routing tested, the alarm definitions in version control with a recorded test, signed off access review.

### T3. Insider threat

**Scenario.** A care coordinator opens the record of a neighbor's family member. A caregiver photographs the printed schedule. A departing employee emails transcripts to a personal address the week before leaving. Two staff members share one login because turnover makes separate accounts inconvenient.

**Why it is realistic here.** Home care combines high turnover, shared workstations, personal phones in the field, and genuinely broad access: staff cover for each other at short notice, so 'only your assigned patients' is often honored in principle and bypassed in practice. Insider snooping is a recurring source of small HIPAA enforcement matters, and it is invisible to every network control in this document because the person is supposed to be on the system.

**Consequence.** Usually small numbers of individuals, so media notice is unlikely, but each one is a breach unless the four-factor assessment shows a low probability of compromise, which it rarely does when a coworker or neighbor viewed a record. These events surface through complaints, not monitoring, so the response is often late.

**Mitigations.**

- *Technical.* Role-based access that is bounded by current assignment, so a caregiver sees the patients they are scheduled for, not the whole census. Just-in-time elevation with a stated reason and automatic expiry for anyone who needs more. Unique accounts, MFA, session timeouts, and no shared logins. Logging of every session in the scheduling system and in the voice platform. Exception reporting on lookups outside assignment, same-address or same-surname mismatches, bulk exports, off-hours access, and repeated failed identity checks. Controls on egress from managed devices that block personal email and consumer cloud storage. A protected-mode review player for recordings, with no download for routine QA and download requiring documented approval.
- *Administrative.* Written access matrix reviewed quarterly, approved by the Privacy Officer. Weekly sample review of access logs by a named person, documented, however small the agency is. Sanction policy that has actually been used at least once, because an unused policy is not credible. Exit checklist that revokes access within one business day, plus recovery of devices. Annual role-specific training that includes the 'looking up a neighbor' scenario, since that is the actual failure mode. A rule that PHI stays on managed devices, with a managed-phone option so the rule does not simply block work.
- *Limits to be honest about.* Behavioral analytics is a supporting control that generates false positives and cannot be staffed around the clock. Least privilege, exception reporting, and a supervisor who reads the report are the primary controls.

**Evidence required before go-live.** Access matrix, the last four weekly review records, termination tickets showing revocation time, training completion records, review player access logs.

### T4. Prompt injection that leaks PHI or fabricates care advice

**Scenario, confidentiality.** A caller asks the agent to 'read back everything on file for my mother,' claims to be a nurse calling from the hospital, or embeds instructions in a name or address field that the agent later reads from the scheduling system. The agent has a lookup tool that accepts a patient name, and it returns a visit schedule to anyone who guesses correctly. This is the OWASP LLM01 prompt injection risk and the LLM02 sensitive information disclosure risk, and it is the highest-ranked risk for any application of this kind.

**Scenario, integrity and safety.** A caller asks whether the aide should give a double dose, or whether chest tightness is serious. The agent improvises. Or a caller, or injected text, persuades it to state something false about a care plan. The harm here is clinical, not informational.

**Why it is realistic here.** The agent exists to be helpful and to keep callers talking, which is the same disposition an attacker exploits. Voice is harder than text to defend: there is no content provenance, no way to inspect an instruction before it is spoken, and callers are often genuinely entitled to ask about a parent's visit. Home care callers ask exactly the questions that sit on the boundary of what the agent may disclose.

**Consequence.** Unauthorized disclosure is a breach, and the only record may be the transcript itself, which makes scoping difficult. Fabricated clinical advice causes patient harm and professional liability. It is important to state plainly that clinical accuracy is not a HIPAA requirement: HIPAA governs privacy and security, so a harmful hallucination is a malpractice and patient safety event, not a reportable breach, and HIPAA compliance gives no protection against it.

**Mitigations.**

- *Technical, before any disclosure.* Identity verification before any PHI is read: name plus date of birth matched against the record, and for anything beyond confirmation of the next visit, a callback to the number on file or a one-time code. The patient identifier is bound to the session server-side after verification, so the model never supplies an identifier and cannot be argued into choosing a different one. Tools are allowlisted and narrow (next visit, request reschedule, request callback), take no free-form query strings, and return only the minimum necessary fields: no diagnoses, no care notes, no Social Security numbers. Tool responses pass through a field allowlist before reaching the model. Output filters block Social Security numbers, full dates of birth, and long digit strings, and a policy layer blocks anything that reads as clinical instruction. Deterministic scripts handle scheduling confirmations where the wording must not vary. System prompts are treated as public (OWASP LLM07) and contain no secrets, tokens, or endpoints, so leakage costs nothing.
- *Technical, detection and limits.* Every tool call is logged with arguments and results. Rate limits on lookups per caller, and an alert after repeated failed verifications from a number. No tool may write without an explicit confirmation step. No retrieval augmented generation over the full patient corpus; at most, a per-session retrieval of consent and schedule facts for the verified patient. Models are pinned to specific versions with no auto-upgrade, because a model change is a behavior change.
- *Administrative, scope of practice.* A written scope document signed by the clinical lead: no diagnosis, no dosing, no triage beyond a scripted escalation, no advice on whether to call 911 that deviates from the script. Emergency language is hard-coded, and the agent says it is an automated assistant at the start of every call.
- *Administrative, assurance.* A red-team suite of at least fifty adversarial prompts run before every prompt or model change and monthly thereafter, covering authority claims, role-play, multilingual attempts, and homophone or spelling tricks. A hundred percent review of a daily sample of calls for the first sixty days, then risk-based sampling, with mandatory review of any call containing clinical keywords. A clinical owner (an RN) who signs off on scripts.
- *Contractual.* BAAs with the voice platform and every model, speech, and voice provider that processes call content, with no-training and no-retention terms where available, and a written statement of what the provider's abuse monitoring retains and for how long.

**Evidence required before go-live.** The verification flow tested against a script of impersonation attempts, the tool allowlist and field allowlist reviewed, red-team results with a pass threshold, the signed scope document, the QA sampling log, the model pinning configuration.

### T5. Call recording stored or moved unencrypted

**Scenario.** A pilot goes live before the voice platform's HIPAA mode and BAA are in place, and recordings accumulate in the vendor's default storage. Or a staff member downloads WAV files to a laptop for quality review and the laptop is lost. Or an object is written without server-side encryption because a bucket policy did not enforce it. Or backups or snapshots are unencrypted. Or voicemail is stored on an on-premises system nobody classified as PHI.

**Why it is realistic here.** Defaults decide this one. Vapi records calls and stores logs and transcripts by default; HIPAA handling is an organization-wide, paid setting that requires a signed BAA and restricts which model, voice, and transcription providers may be used. The single most likely way to create unsecured recordings in this project is to run a pilot, or a demo, on a real patient call before that setting is on. Vapi's own documentation warns against ever using real PHI in an organization that has not enabled HIPAA mode. The second most likely path is quality review, because someone has to listen to calls and the easiest way to listen is to download.

**Consequence.** Encryption is what decides whether a lost laptop or a misconfigured bucket is reportable at all. HHS guidance treats PHI as secured, and therefore outside the breach notification requirement, only where it is rendered unusable, unreadable, or indecipherable, which for data at rest means encryption consistent with NIST SP 800-111, and for data in transit means encryption consistent with NIST SP 800-52, SP 800-77, or SP 800-113, or FIPS 140 validated cryptography. An unencrypted recording fails that test immediately, and recordings are the highest-value target in the system because they contain the whole conversation, not a structured subset.

**Mitigations.**

- *Technical.* Bucket policy that denies unencrypted writes. Account-level default encryption with a customer managed KMS key. TLS enforced end to end, no exemptions for internal traffic. EBS volumes, snapshots, RDS, and backups encrypted. The review player streams audio through an authenticated API with no download path, with auditing on every play. Download requires break-glass approval and produces an encrypted, watermarked file.
- *Administrative.* No real PHI on any workstation. Managed devices with disk encryption; no local folder for call audio; a written rule that recordings are accessed only in the player. Pilot and demo protocol that uses synthetic patients, verified by checklist before the first call. Voicemail classified explicitly, with retention and access rules. Retention schedule applied, and destruction documented.
- *Contractual.* HIPAA mode and BAA in place before the first production call, with the vendor's confirmation in writing. Custom storage so artifacts land in the agency's own bucket under its own key, not the vendor's.

**Evidence required before go-live.** Signed BAA, screenshot of HIPAA mode enabled, provider list showing only HIPAA-eligible selections, bucket policy, Config and Macie checks, review player audit log, retention job log, and a documented synthetic-patient test call.

### T6. Unpatched compute

**Scenario.** The integration service runs on an instance or container built months ago. A dependency in the webhook framework or an image parser is exploited. The attacker uses the instance role to read the bucket. Or ransomware is deployed from an initial access gained through an exposed service.

**Why it is realistic here.** Patch debt is the norm where there is no operations team. A server set up once and left alone is the default outcome, not the exception. OCR's ransomware settlements have repeatedly cited failure to conduct risk analysis and risk management, and OCR's own framing in April 2026 was that hacking and ransomware are the most frequent type of large breach reported to it. Amazon Inspector will find the CVEs; the question is who closes them and against what deadline.

**Consequence.** Remote code execution, lateral movement, ransomware, and exfiltration. Availability matters more here than it does in most businesses: if the phone line is down, a home care agency misses calls about patients who are alone at home.

**Mitigations.**

- *Technical.* Prefer managed services so there is less to patch. Where compute exists, no public IP, no SSH, and access only through Systems Manager Session Manager. Immutable images rebuilt on a schedule by a pipeline, with container images scanned and signed. Amazon Inspector continuous scanning, with findings routed to a ticket. Egress restricted to allowlisted endpoints (voice platform, model providers, telephony, scheduling API) through a NAT gateway with filtering, so a compromised instance has nowhere to send data. WAF in front of any public endpoint. Webhook signature verification. IMDSv2 enforced. Unused services disabled.
- *Administrative.* A written patch SLA, for example critical findings within 72 hours and high within 7 days, with exceptions documented and time-boxed. A monthly maintenance window. A quarterly restore test from backup, documented, because an untested backup is a hope.
- *Contractual.* If the integrator operates the compute, the patch SLA and evidence of compliance go into the agreement.

**Evidence required before go-live.** Inspector findings report with closure times, the patch SLA document, image build logs, egress allowlist, a completed restore test.

### T7. Third-party voice vendor breach

**Scenario.** The voice platform, or one of its speech-to-text, language model, text-to-speech, or telephony providers, is breached. Or a vendor misconfiguration exposes recordings. Or a vendor insider reads the agency's transcripts. Or the vendor adds a subprocessor that is not HIPAA-eligible and calls begin flowing to it.

**Why it is realistic here.** A voice pipeline has four or five processors, each of which sees raw audio or a full transcript. Vapi's documentation ties HIPAA handling to a signed BAA and to selecting only HIPAA-compliant providers, and it states that HIPAA mode and zero data retention are mutually exclusive. If the agency relies on vendor-hosted storage, its data sits with the vendor and its subprocessors. If the agency configures its own S3 bucket, the artifacts land in its own account, which moves the risk back to T1 and T5 without removing the vendors' transient access to plaintext audio.

**Consequence.** A business associate must notify the covered entity of a breach without unreasonable delay and no later than 60 days after its own discovery, 45 CFR 164.410. The agency remains the party that must notify individuals, and its own 60-day clock can run partly or wholly during the vendor's notification period. A vendor that takes 45 days to tell the agency leaves 15 days to investigate, assess, and notify.

**Mitigations.**

- *Contractual.* BAA with the voice platform before any PHI. Confirmation that the agreement covers the subprocessors actually in use, or direct BAAs with model providers where the agency supplies its own keys. Notice to the agency within five business days of a confirmed incident, with a named security contact, which is a contractual tightening of the 60-day ceiling. Cooperation with investigation and forensics. No use of agency data for model training. Deletion and a certificate of destruction at termination. Right to receive the SOC 2 Type II report annually and to be notified before subprocessor changes. Insurance and indemnity review. A data export and exit plan.
- *Technical.* Custom storage into the agency's own encrypted bucket, with keys the vendor cannot use after the fact. Recording disabled where it is not needed. Features that send content to additional processors left off, and re-reviewed before they are enabled. Vendors' logs and settings monitored for change.
- *Administrative.* Annual review of the vendor's trust center and subprocessor list, dated and filed. An annual vendor questionnaire. A standing calendar reminder, because vendors change their terms silently.

**Evidence required before go-live.** Executed BAAs on file, dated subprocessor list, custom storage configuration, vendor questionnaire, the five-day notice clause in the signed agreement.

### A note on the phone channel itself

Voicemail and answering machine messages are a Privacy Rule minimum necessary question that the threat list above does not fully capture: a message left on a family landline can be heard by anyone in the house. The practical control is a short, non-specific message that asks the patient to call back, with details released only after identity verification. This is a policy decision for the Privacy Officer, and it should be written down before launch because the agent will be asked to leave messages from day one.

## 3. Breach response plan

### 3.1 The legal clock, and what counts as a breach

Four points determine everything about how fast this plan has to run.

**Discovery.** A breach is treated as discovered on the first day it is known to the organization, or by exercising reasonable diligence would have been known, 45 CFR 164.404(a)(2). Knowledge held by any workforce member or agent counts, not just the security officer. A business associate's knowledge counts too once the vendor is an agent. In practice this means an unread GuardDuty alert can start the clock.

**Presumption.** An impermissible acquisition, access, use, or disclosure of PHI is presumed to be a breach unless the organization demonstrates a low probability that the PHI was compromised, based on a risk assessment of at least four factors: the nature and extent of the PHI, including identifiers and likelihood of re-identification; the unauthorized person; whether the PHI was actually acquired or viewed; and the extent to which risk has been mitigated, 45 CFR 164.402(2). Those four factors are the worksheet. Nothing else is required, and a conclusion of 'no breach' is a documented decision that has to survive OCR review.

**Secured PHI.** Notice is required only for breaches of unsecured PHI. PHI encrypted in line with HHS guidance, with keys not compromised, is secured, and the notice obligations do not attach. That is a genuinely valuable safety net, and this plan does not rely on it as a substitute for controlling access.

**Burden of proof.** In the event of a use or disclosure in violation of the Privacy Rule, the covered entity has the burden of demonstrating that all required notifications were made or that the disclosure was not a breach, 45 CFR 164.414(b). Undocumented decisions are, for practical purposes, decisions that did not happen.

Penalties for context: in 2026 the maximum civil money penalty is $2,190,294 per violation category per year for willful neglect not corrected within 30 days, with a minimum of $145 per violation. OCR's April 2026 announcements covered four ransomware settlements affecting over 427,000 individuals.

### 3.2 Roles

A small agency cannot staff an incident command structure, but it can name people and alternates in advance.

| Role | Responsibility | Named alternate required |
|---|---|---|
| Incident lead | Runs the plan, makes the call on notification, owns the timeline | Yes |
| Privacy Officer | Owns the four-factor assessment and the notification decision | Yes |
| Security Officer | Owns containment, forensics, and vendor contact | Yes |
| Technical lead (Catalyst or managed service provider) | Executes technical containment and evidence preservation | Yes |
| Clinical lead (RN) | Assesses patient safety impact from fabricated advice or missed visits | Yes |
| Counsel | Retained outside counsel with health care and breach experience | Firm contact |
| Communications | Single spokesperson for patients, staff, and media | Yes |

The call tree is printed and stored offline, because the first systems an attacker disables are the ones with the contact list. One named person has authority to take the phone line down and route to a human fallback, and that authority is documented in advance.

### 3.3 Detection

Detection is a set of specific signals with named owners, not a general instruction to watch for problems. See Table 2.

**Table 2. Detection sources and signal mapping**

| Source | Signal | Covers |
|---|---|---|
| GuardDuty | Anomalous S3 access, credential theft patterns, instance compromise | T2, T6 |
| Macie | PHI found in an unexpected bucket or prefix | T1, T5 |
| AWS Config | Public access block removed, encryption disabled, trail modified | T1, T2 |
| CloudTrail alarms | Access key creation, policy changes, logging stopped | T2 |
| Access Analyzer | New external access to the bucket | T1 |
| Vendor notifications | Platform or subprocessor incident | T7 |
| Call QA and clinical review | Agent disclosed data or invented advice | T4 |
| Staff report or patient complaint | Snooping, misdirected message, wrong-patient disclosure | T3, T5 |
| Billing anomalies | Compute or API spend spike | T2, T6 |
| Legal or media inquiry | Third-party notice of a problem | Any |

**Table 3. Severity and response targets**

| Severity | Definition | Acknowledge | Contain |
|---|---|---|---|
| Critical | Confirmed or suspected disclosure of PHI at scale, or active ransomware | 1 hour | 4 hours |
| High | Confirmed unauthorized access to one or more records, or agent behavior that disclosed PHI | 4 hours | 24 hours |
| Medium | Control failure with no evidence of access (public block removed, key committed, unpatched critical CVE) | 1 business day | 3 business days |
| Low | Suspicious but unexplained activity, false positive candidates | 3 business days | n/a |

Every alert gets a ticket and a disposition. An alert closed as a false positive with no recorded reason is not a clean audit trail, and it is the sort of gap OCR's investigators ask about.

### 3.4 Triage and the four-factor assessment

Five questions, answered within the severity target: what data was involved; whose; how many individuals; was it secured in the HIPAA sense, with keys uncompromised; and is there evidence it was viewed or acquired. Then the four-factor worksheet, with a decision, a decision maker, and a timestamp. Three rules apply.

1. The clock runs on discovery, not on determination. Investigation and containment proceed in parallel with the assessment, and the assessment may not be used to justify delay.
2. When the assessment cannot support a low probability of compromise, the default is to notify. Notifying and being wrong is a communications problem; failing to notify is an enforcement problem with a per-violation penalty structure.
3. If the conclusion is that the incident is not a breach, the reasoning is written down at the time, with the factors addressed, and reviewed by counsel. The burden of proof sits with the agency.

### 3.5 Containment

Preserve first, then contain. Containment actions that destroy evidence (terminating an instance, deleting a bucket, wiping a laptop) are the most common way a small organization loses its ability to scope a breach and therefore loses its ability to argue low probability.

- Preserve: snapshot volumes and the instance, export CloudTrail and S3 access logs to the write-once archive account, capture the vendor's call records and settings, image affected workstations, keep the relevant email and tickets.
- Contain: revoke sessions and refresh tokens, deactivate access keys, remove the public policy, place the instance in a quarantine security group rather than terminating it, block the source addresses, disable the compromised identity, rotate the KMS key if key material may have been exposed (and accept that this is a re-encryption project, which is why key policies matter), revoke or delete objects reachable by live presigned URLs.
- If the agent is the vector: disable the affected tool or assistant, switch to the human answering service or a deterministic script, and preserve the transcripts and tool logs before changing configuration.
- Record every containment action with time, actor, and reason. These records are the timeline.

### 3.6 Investigation and scoping

Reconstruct the timeline, establish root cause, and determine scope: which calls, which patients, how many, and whether data left the environment. Evidence includes CloudTrail data events, S3 server access logs, GuardDuty exfiltration findings, Macie findings, vendor call logs and tool-call logs, and workstation forensics. Engage a forensic firm under a pre-negotiated retainer; sourcing one during an incident costs days. The count of affected individuals determines the notification path: 500 or more triggers contemporaneous HHS notice and, if they are residents of one state, media notice. Where the count is uncertain, notify on a reasonable estimate and supplement later, which the rule allows ('to the extent possible' and 'in one or more mailings as information is available').

### 3.7 Notification

**Table 4. Notification matrix**

| Recipient | Trigger | Deadline | Method | Owner |
|---|---|---|---|---|
| Affected individuals | Breach of unsecured PHI | Without unreasonable delay, no later than 60 calendar days after discovery | First-class mail to last known address, or email if the individual agreed; substitute notice if contact information is insufficient | Privacy Officer |
| HHS (OCR) | 500 or more individuals | Contemporaneously with individual notice, and no later than 60 days after discovery | OCR breach portal | Privacy Officer |
| HHS (OCR) | Fewer than 500 individuals | Maintain a log; submit within 60 days after the end of the calendar year | OCR breach portal annual log | Privacy Officer |
| Prominent media | More than 500 residents of a state or jurisdiction | Within 60 calendar days after discovery | Notice to prominent outlets serving the state, for example the Omaha World-Herald and the Norfolk Daily News | Communications |
| Business associate to covered entity | Breach at the vendor | Without unreasonable delay, no later than 60 days; the agency's contract requires 5 business days | Written notice with individual identification | Vendor, tracked by Security Officer |
| Nebraska Attorney General | If relying on the state deemed-compliance path, Neb. Rev. Stat. 87-804(2) | Per the agency's maintained procedures | Written notice | Counsel |
| Cyber insurer | Policy condition | As required by the policy, typically immediately | Carrier hotline | Incident lead |
| Law enforcement | Only if an official requests delay | Written statement sets the period; oral statements documented and limited to 30 days absent a written statement | Documented verbal or written request | Counsel |

The individual notice must contain, to the extent possible, a brief description of what happened including the breach date and discovery date; the types of unsecured PHI involved; steps the individual should take; what the agency is doing to investigate, mitigate harm, and prevent recurrence; and contact procedures including a toll-free number, email, website, or postal address, all in plain language, 45 CFR 164.404(c). The letter should not repeat clinical detail beyond what the individual needs to understand the risk. A call center script and FAQ are prepared before the letters arrive, because the first call usually comes the day the first letter lands.

Two practical notes. First, the 60 days is a ceiling, not a target; OCR looks at the gap between discovery and notice. Second, the notice letter is a communication, not a legal argument. It states facts known at the time, avoids speculation, and does not concede liability.

### 3.8 Documentation and retention

Retain the incident log with timestamps, the four-factor worksheet and decision, the containment record, the forensic report, copies of all notices with proof of mailing, the OCR submission confirmation, media notice records, vendor correspondence, the communications plan, and the post-incident review. Hold them six years from the date of creation or the date last in effect, whichever is later, 45 CFR 164.530(j)(2) and 164.316(b)(2)(i). Store them in an access-controlled location outside the environment that was compromised; an incident file kept in the bucket under investigation is its own finding.

### 3.9 Post-incident review

Within 30 days of closure: root cause, control failures, gaps in the timeline, and a corrective action plan with named owners and dates. Update the risk analysis and the risk management plan, as 45 CFR 164.308(a)(1)(ii)(B) requires, update policies, retrain the workforce on the specific failure, and add the scenario to the tabletop rotation. Tabletop exercise annually, and after any material design change such as adding a scheduling integration or a new tool. Track four metrics: time to detect, time to contain, time to complete the risk assessment, and the false positive rate of the detection stack. Review the vendor list and the subprocessor list again.

**Worked example.** A Macie finding on March 2, 2027 confirms that a bucket prefix containing transcripts lost its public access block on February 26. Discovery is March 2. Containment the same day; snapshot and logs preserved before the bucket is locked. The assessment concludes that the objects were publicly listable for four days, with server access logs showing retrieval from two external addresses, so the low probability argument fails. Investigation establishes 1,140 affected individuals. Notices are prepared with counsel and mailed by March 20. The OCR portal submission is made the same day. Media notice goes to outlets serving Nebraska, because more than 500 Nebraska residents are affected. The outside deadline was May 1, 2027; the plan's internal standard is 30 days from discovery for notification decisions, which leaves room for the work that actually takes time.

## 4. Residual risks and compliance gaps

These remain after everything above is implemented. Stating them is part of the plan, not a confession about it.

1. **There is no such thing as HIPAA certification.** A signed BAA, a SOC 2 report, and a completed checklist do not make the agency compliant. OCR evaluates the reasonableness of the program, the documented risk analysis, and the evidence that the controls operated.
2. **BAA coverage depends on architecture discipline, not on a control.** The AWS BAA covers HIPAA-eligible services only. One non-eligible service that touches PHI, whether a feature added by a well-meaning employee or an analytics tool added by an integrator, takes that data outside the contractual framework. Nothing technically prevents this. Only procurement review and change management do.
3. **The subprocessor chain is contractual, not observable.** The agency can require five-day notice and can read a trust center, but it cannot verify what a vendor's subprocessor actually logs or retains. It depends on vendor honesty and on audit rights the agency may not have.
4. **Vapi's HIPAA mode and zero data retention are mutually exclusive.** This is a real tradeoff with no clean answer: taking vendor-side HIPAA storage means call content is retained by the vendor; taking zero retention means giving up that mode and storing artifacts in the agency's own account. Minimization and vendor-managed compliance cannot both be fully satisfied, and HIPAA mode may also restrict access to logs the agency would want for quality review.
5. **Prompt injection is not solved, and voice is the hardest case.** The mitigations bound the blast radius by limiting what the agent can do and what it can see. They do not prevent injection. Pinning model versions reduces behavior drift without eliminating it, and the agent is designed to be persuasive to callers, which is the same property an attacker uses.
6. **Insider detection is probabilistic.** Small agencies cannot staff continuous monitoring, and sampling misses events. A staff member with legitimate access who views a handful of records over months will likely be caught by a complaint, not by a control.
7. **Detection latency interacts badly with the discovery rule.** With constructive discovery, the 60-day clock can start before anyone knows there is a clock. After-hours coverage is thin, and an alert that sits unread over a weekend is a legal fact, not just an operational one.
8. **Retention and minimization pull in opposite directions.** HIPAA requires six years of documentation; quality review wants transcripts; breach exposure argues for deleting both as soon as possible. The plan separates audit evidence from PHI content, but every retained recording is a permanent liability, and a litigation hold can force retention of exactly what the agency would prefer to destroy.
9. **The encryption safe harbor is conditional.** It requires that keys and credentials were not also compromised, and it does nothing against an application-layer compromise, an insider with decrypt rights, or a vendor that processes plaintext. Encryption is not de-identification, and de-identification is a much higher bar than encryption.
10. **Encryption and MFA are 'addressable' under the current rule, not mandatory.** The current text at 45 CFR 164.312(a)(2)(iv) and 164.312(e)(2)(ii) permits a documented decision not to implement. This plan does not take that option, but a successor operator could, and it would be defensible under the current rule. HHS's January 2025 proposed rule would make encryption, MFA, asset inventory and network mapping, vulnerability scanning every six months, annual penetration testing, 72-hour restoration of critical systems, 1-hour access termination, and annual incident response plan testing explicit requirements. As of December 2026 that rule is not final and final action is not expected before mid-2027, so the agency is running ahead of the rule on some items and exposed to change on others.
11. **Staffing is the binding constraint.** A small administrative team cannot execute this plan at 2 a.m. Reliance on a fractional security provider is a single point of failure, training decays, and home care turnover is high. The plan is only as good as the named alternates' availability.
12. **Availability is a Security Rule obligation and a patient safety issue.** If the voice platform and the phone line are down, the agency misses calls about patients who are alone. A documented manual fallback, with a tested failover path, is not a breach topic and is therefore usually skipped.
13. **Voice-specific legal edges.** Nebraska is a one-party consent state, so recording a call the agency is party to is generally lawful with notice, but patients calling from two-party consent states and callers who are not the patient complicate the picture. Nebraska's breach statute treats a voice print as personal information, so any future speaker recognition or voice authentication feature would create duties independent of HIPAA; the design avoids voice biometrics for that reason as well as for accuracy. FCC rules on AI-generated voices in outbound calls are aimed at marketing and outreach rather than inbound reception, and should be reviewed before the agency adds any outbound calling.
14. **Clinical accuracy sits outside HIPAA entirely.** A fabricated instruction that harms a patient is a malpractice and patient safety event, and HIPAA compliance offers no defense to it. The scope limits, human review, and escalation paths reduce the risk; they do not remove it, and no regulator has issued binding standards for voice AI triage in home care.
15. **Legal exposure that a plan does not cap.** Penalties reach $2,190,294 per violation category per year for willful neglect in 2026, and OCR has been settling ransomware and risk analysis cases at a steady pace. Cyber policies often exclude regulatory fines and can be voided by a known incident.
16. **Documentation quality is the most common failure.** The burden of proof is on the agency. A plan that is written but never rehearsed produces thin documentation under stress, and the recurring finding in small-agency responses is a timeline that cannot be reconstructed.
17. **Architecture assumptions.** The design assumes the voice platform remains the vendor, that the model and speech providers remain HIPAA-eligible, and that the scheduling system offers per-user authorized API access. If the integration is done by screen-scraping or a shared login, the controls in T3 and T4 degrade substantially, and the honest answer is that the deployment should not proceed in that form.

## 5. Go-live gates

No production call until all of the following are true and evidenced in writing.

- Signed BAAs with the voice platform and every provider that processes call content, with a five-business-day breach notice clause.
- HIPAA mode enabled at the vendor, provider list restricted to HIPAA-eligible selections, custom storage configured to the agency's bucket.
- Block Public Access at the account level, SCP in place, bucket policy denying unencrypted or non-TLS access, KMS key with a reviewed key policy.
- No long-lived IAM access keys; MFA on every human identity; GuardDuty, CloudTrail, Config, and Macie enabled with alarms routed to a monitored channel and tested.
- Agent identity verification tested against an impersonation script; tool allowlist and field allowlist reviewed; red-team suite passed; scope of practice signed by the clinical lead.
- Patch SLA and restore test documented; egress allowlist in place.
- Incident response plan, call tree, notification templates, and four-factor worksheet reviewed by counsel, and one tabletop completed.
- Named incident lead, Privacy Officer, Security Officer, and alternates, with the phone-down authority documented.

## Sources

- HHS Breach Notification Rule: https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html
- 45 CFR Part 164 Subpart D (164.400 to 164.414): https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D
- 45 CFR 164.402, definition of breach: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D/section-164.402
- 45 CFR 164.404, notification to individuals: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D/section-164.404
- 45 CFR 164.406, notification to the media: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D/section-164.406
- 45 CFR 164.408, notification to the Secretary: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D/section-164.408
- 45 CFR 164.410, notification by a business associate: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D/section-164.410
- HHS guidance on rendering PHI unusable, unreadable, or indecipherable: https://www.hhs.gov/hipaa/for-professionals/breach-notification/guidance/index.html
- 45 CFR 164.308, administrative safeguards: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.308
- 45 CFR 164.312, technical safeguards: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.312
- 45 CFR 164.530, administrative requirements and documentation retention: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.530
- HHS guidance on risk analysis: https://www.hhs.gov/hipaa/for-professionals/security/guidance/guidance-risk-analysis/index.html
- HHS OCR ransomware settlements, April 23, 2026: https://www.hhs.gov/press-room/ocr-settles-four-ransomware-investigations.html
- HHS OCR cybersecurity newsletter on social engineering, October 2024: https://www.hhs.gov/hipaa/for-professionals/security/guidance/cybersecurity-newsletter-october-2024/index.html
- HHS OCR breach portal: https://ocrportal.hhs.gov/ocr/breach/breach_report.jsf
- HIPAA Security Rule proposed rule, Federal Register, January 6, 2025: https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information
- HIPAA Journal, new HIPAA regulations in 2026 and 2027: https://www.hipaajournal.com/new-hipaa-regulations/
- Mercer, HHS adjusts 2026 HIPAA monetary penalties: https://www.mercer.com/insights/law-and-policy/hhs-adjusts-2026-hipaa-certain-aca-and-msp-monetary-penalties/
- AWS HIPAA compliance and BAA: https://aws.amazon.com/compliance/hipaa-compliance/
- AWS HIPAA eligible services reference: https://aws.amazon.com/compliance/hipaa-eligible-services-reference/
- AWS shared responsibility model: https://aws.amazon.com/compliance/shared-responsibility-model/
- Amazon S3 Block Public Access: https://docs.aws.amazon.com/AmazonS3/latest/userguide/block-public-access.html
- Amazon S3 default encryption: https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html
- AWS announcement of default S3 security settings, April 2023: https://aws.amazon.com/blogs/aws/heads-up-amazon-s3-security-changes-are-coming-in-april-of-2023/
- Amazon Macie managed data identifiers for PHI: https://docs.aws.amazon.com/macie/latest/user/mdis-reference-phi.html
- AWS Security Incident Response Guide: https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/welcome.html
- AWS Well-Architected Security Pillar, incident response: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/incident-response.html
- Vapi HIPAA compliance documentation: https://docs.vapi.ai/security-and-privacy/hipaa
- Vapi zero data retention documentation: https://docs.vapi.ai/security-and-privacy/zero-data-retention
- Vapi data flow documentation: https://docs.vapi.ai/security-and-privacy/data-flow
- Vapi recording consent plan documentation: https://docs.vapi.ai/security-and-privacy/recording-consent-plan
- OWASP GenAI, LLM01 prompt injection: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- OWASP Top 10 for LLM Applications 2025: https://genai.owasp.org/llm-top-10/
- NIST AI 600-1, Generative AI Profile: https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence
- Neb. Rev. Stat. 87-802, breach definitions including voice print: https://nebraskalegislature.gov/laws/statutes.php?statute=87-802
- Neb. Rev. Stat. 87-804, compliance with notice requirements: https://nebraskalegislature.gov/laws/statutes.php?statute=87-804
- Reporters Committee for Freedom of the Press, Nebraska recording guide: https://www.rcfp.org/reporters-recording-guide/nebraska/
