

We will be learning from  two different sources i.e:
- CISCO Network Academy
- The Knowledge Academy
- Coursera

I will be using this wiki to record my learning like important topics and present them in summarized form.

Let's Start.

# 1. Introduction to Cyber Security

## 1.1.1. What is Cyber Security?
It is an way of protecting (whom): 
+ individuals
+ organizations
+ governments

from: digital attacks
by protecting (what):
+ networked systems
+ data

from (what): unauthorized access.
 
## 1.1.2. Protecting Personal Data

Personal data: any information that can uniquely identify you.
\-> existence: ONLINE & OFFLINE.
\--> What is considered as personal data:
+ Name
+ Social Security numbers (Aadhaar or PAN, etc.)
+ DoB & PoB
+ Family Information
+ Personal Photos or images that you have exchanged with your family or friends.

Using these information any cyber-criminal can uniquely identify and impersonate an individual that may infringe their privacy and cause serious reputational damage.


Data is stored (where):
+ medical data
+ shopping data
+ smart devices
+ bank records
+ employment records
+ educational records
+ etc.

Who wants my data (who):
+ ISP
+ Advertisers
+ Search Engines
+ Social Media Platforms
+ Website that you are visiting


## Security Frameworks
> these are guidelines used for building plans to help mitigate risks, vulnerabilities and threats to data and privacy.
> guides organizations, how to prevent, detect and respond to security breaches.

## Security Controls
> used to reduce _**specific**_ risks.

# Cyber Threat Framework (CTF)

It provides _ a common language for describing & communicating information about cyber threat activity_. It helps professionals in analyzing and sharing information more efficiently.

# International Organization for Standardization/International Electrotechnical Commission (ISO/IEC) 27001

ISO 27000 family of standards enables organizations of all sectors & sizes to manage the _**security of assets**_ such as _financial information_, _intellectual property_, employee data, _information entrusted to 3rd parties_.
Provides collection of controls to improve security posture.

## Controls
> used alongside frameworks
> use for reducing possibility & impact of a security threat, risk & vulnerability.
> it can be **physical**, **technical** & **administrative** 
> used to prevent, detect or correct security issues.

Examples of **physical** controls:
- gates, fences & locks
- security guards
- CCTV, surveillance cameras & motion detectors
- access cards or badges

Examples of **technical** controls:
- firewalls
- MFA
- Antivirus S/W

Examples of **administrative** controls:
- separation of duties
- authorization
- asset classification


# CIA Triad

## Confidentiality
- it states that only **authorized** users can access **specific** assets or data.
- using _**principle of least privilege**_ can enhance confidentiality

## Integrity
- idea that the data is **verifiably correct, authentic & reliable**.

## Availability
- idea that data is accessible to those who are authorized to use it when they require it.

#---

# NIST Cyber Security Framework

- Framework consists of **standards, guidelines & best practices** to manage cybersecurity risk.
- 5 Core functions
1. Identify
2. Protect
3. Detect
4. Respond
5. Recover


### 1. **Identify**
The **Identify** function helps you understand the environment and assets that could be threatened. This step is critical for recognizing potential risks and vulnerabilities.

#### Key activities:
- **Asset Management**: Inventory and classify your assets (hardware, software, data) to identify what needs protection.
- **Business Environment**: Understand the business context, mission priorities, and critical services to align cybersecurity efforts.
- **Governance**: Define organizational policies, roles, and responsibilities for managing cybersecurity risks.
- **Risk Assessment**: Identify threats, vulnerabilities, and risks by analyzing potential attack vectors (e.g., phishing, malware, insider threats).
- **Risk Management Strategy**: Develop a risk management approach that includes identifying and prioritizing risks based on their potential impact on the organization.


### 2. **Protect**
The **Protect** function establishes safeguards to ensure critical infrastructure and data are protected against identified threats and vulnerabilities.

#### Key activities:
- **Access Control**: Limit access to critical systems and data based on roles, responsibilities, and the principle of least privilege.
- **Awareness and Training**: Implement cybersecurity training for staff to recognize social engineering attacks like phishing and to follow best practices.
- **Data Security**: Protect data through encryption, secure backups, and strong controls around sensitive information.
- **Information Protection Processes and Procedures**: Develop security policies, standards, and procedures, such as patch management and system hardening.
- **Maintenance**: Perform regular updates and patching of systems to address known vulnerabilities.
- **Protective Technology**: Use firewalls, anti-malware tools, endpoint detection, and other technical defenses to reduce risks.


### 3. **Detect**
The **Detect** function focuses on timely discovery of cybersecurity incidents. Without detection capabilities, threats could remain unnoticed for extended periods, causing greater damage.

#### Key activities:
- **Anomalies and Events**: Monitor systems for unusual activities that could indicate an attack (e.g., network traffic anomalies, login failures).
- **Security Continuous Monitoring**: Implement continuous monitoring of networks, endpoints, and systems for signs of malicious activity or unauthorized access.
- **Detection Processes**: Ensure detection capabilities (such as security information and event management, or SIEM, systems) are in place to identify and respond to incidents quickly.


### 4. **Respond**
The **Respond** function ensures that once a cybersecurity incident is detected, the organization can effectively contain and mitigate its impact.

#### Key activities:
- **Response Planning**: Develop and regularly update an incident response plan that outlines the steps to take when a threat is detected.
- **Communications**: Establish internal and external communication protocols to notify stakeholders during an incident.
- **Analysis**: Conduct a root cause analysis of incidents to understand how the attack occurred and to prevent future incidents.
- **Mitigation**: Reduce the severity of incidents by taking immediate action to contain threats. For example, this could involve isolating infected machines, closing vulnerable access points, or terminating malicious processes.
- **Improvements**: After handling an incident, document lessons learned and update the incident response plan to improve future responses.

### 5. **Recover**

The **Recover** function is about ensuring timely restoration of systems and data after a cybersecurity incident and making improvements to recovery capabilities for future events.
Key activities:
- **Recovery Planning**: Develop and maintain a disaster recovery and business continuity plan. This should include processes for restoring data from backups, recovering compromised systems, and ensuring operations resume as quickly as possible.
- **Improvements**: Review and update recovery plans and capabilities based on lessons learned from incidents. This helps ensure you are better prepared for future attacks.
- **Communications**: Coordinate communications with key stakeholders, including employees, customers, partners, and regulatory bodies, to maintain transparency and trust during and after recovery efforts.

## How to use this framework to protect against threats, risks & vulnerabilities ??
- **Against Threats**: The NIST CSF framework helps organizations proactively identify and address potential attack vectors (e.g., malware, phishing, insider threats) through robust protections (access controls, firewalls, etc.) and continuous monitoring.

- **Against Risks**: By performing a thorough risk assessment (part of the Identify function), organizations can prioritize which risks to address based on their potential impact and likelihood. The Protect and Respond functions help mitigate these risks through targeted security measures and swift action when incidents occur.

- **Against Vulnerabilities**: Regular vulnerability scanning and patch management (part of the Protect function) ensure that known vulnerabilities are addressed. Continuous monitoring and anomaly detection (Detect) also play a key role in spotting and addressing new vulnerabilities before they can be exploited.


# ---

## OWASP Security Principles

- first principle is to **minimize** the _**attack surface area**_.
- secondly **principle of least privilege**, makes sure that users have the least amount of access required to perform their tasks.
- third is **Defense in Depth** principle states that an organization should have **multiple security controls** that address risks & threats in different ways.
- fourth principle is **separation of duties** states that _no one should be given so many privileges that they can misuse the system_.
- **keep security simple** suggests that when implementing security controls avoid complicated solutions because they can become unmanageable.
- sixth one is **fix security issues correctly**. When an incident occurs, identify the root cause, contain the impact, identify vulnerabilities & conduct test to ensure that remediation is successful.
- **establish secure defaults** 
- **fail securely** means that when a control fails it should do so by defaulting to its most secure option.
- **don't trust services**
- **avoid security by obscurity**

## NOTE: Security of an application must not rely on keeping the source code secret but other factors such as **reasonable password policies**, **defense in depth**, **business transaction limits**, **solid network architecture** & **audit controls** must also be considered.


# Security Audits
- It is a review of an organizations' security controls, policies and procedures.
- it can be **internal** or **external**.
- Internal security audits help security teams identify organizational risk, assess controls & correct compliance issues.
- audit planning process includes:
1. establishing the **scope & goals** i.e. **identify** people, assets, policies, procedures and technologies that can impact organization's security posture.
- it involves _**assessing user permissions**_
2. conduct **risk assessment** that is focused on identifying potential threats, risks & vulnerabilities.
3. **controls assessment** involves closely reviewing existing assets and related risks, to ensure internal controls and processes are effective.
4. **assessing compliance** helps determining that the organization is adhering to necessary compliance regulations.
5. **communicating results** and recommendations to the stakeholders is of eminence importance because it lists existing risks and how quickly those risks need to be addressed.


