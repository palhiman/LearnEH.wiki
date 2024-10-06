Security tools help organizations achieve comprehensive security posture. Various tools are used depending on specific security challenge such as **collecting security data**, **detecting & analyzing threats** or **automating tasks**.
Here we will focus on different types of logs & their significance.

- one of the responsibilities of any security analyst includes _**analyzing log data to mitigate threats, risks & vulnerabilities**_.

- **LOG** is a record of events that is happening within an organization's systems and networks.

- Common log sources:
1. **Firewall Logs**: records both **incoming** and **out-going** traffic of attempted or established connections.
2. **Network Logs**: record of all computer and devices that gets connected or disconnected to and from the network, respectively. Also keeps record of connection between devices and services on the network.
3. **Server Logs**: record of events related to services such as websites, emails or file shares. Also stores login, password & username requests.

- Understanding logs is important because SIEM tools _uses logs_ to **monitor systems** and **detect** security threats.

# Security Information & Event Management (SIEM) tool

- **collects** log
- **analyzes** log data to monitor **critical** activities in an organization.
- **provides** _real-time visibility, event monitoring & analysis and automated alerts_.
- **stores** all log data in a central location.
- efficient and saves time.
  

# Security Orchestration, Automation & Response (SOAR)
- a collection of applications, tools and workflows that _uses **automation**_ to respond to security events.


- **Accessibility** is making information, activities or environments meaningful, sensible, usable to as many people as possible.

# Types of SIEM tools based on security needs
1. **Self-Hosted SIEM**
- organization at their level **install, operate and maintain** the tool using it's OWN physical infrastructure.
- managed and maintained by organization's IT department
- **good** for those organizations where they want to **maintain physical control** over **confidential data**.

2. **Cloud-Hosted SIEM**
- maintenance and management is done by the SIEM provider
- accessible through the internet

> SPLUNK is a **data analysis platform**
   
# Splunk Enterprise **(Proprietary)**
- provides SIEM solutions
- self-hosted 
- used for _retaining, analyzing and searching organization's **log** data_
- then provide **security information & alerts** in real-time.

# Splunk Cloud **(Proprietary)**
- cloud-hosted
- **used to** _collect, search & monitor_ **log data**.

# Google's Chronicle **(Proprietary)**
- cloud-native tool (i.e. managed by the vendor of SIEM tool)
- **used to** _retain, analyze and search data_
- **provides** _log monitoring, data analysis and data collection_.
- takes full advantage of cloud computing capabilities **(availability, flexibility & scalability)**.

# SURICATA **(Open source)**
- a _network-analysis_ and _threat detection_ software.
- used for **inspecting network traffic** to **identify _suspicious_ behavior** and **generate network data logs**.
- developed by the **Open Information Security Foundation** (OISF).


# Playbook (an important tool)
- manual that provides details about any operational action of an organization.
- it _clarifies what tools should be used in response to a security incident_.
## Different types of playbooks:
> 1. Incident response: an attempt to **identify** an attack, **contain** the damage and **mitigate** effects of a security breach. **(_6 Phases_)**
>> - 1st Phase: **Preparation**
>>> - documenting
>>> - staffing plans
>>> - educating employees/users
>> - 2nd Phase: **Detection & Analysis**
>>> - detect & analyze events by using defined processes and technology.
>> - 3rd Phase: **Containment**
>>> - prevent further damage
>>> - reduce impact of incidents
>> - 4th Phase: **Eradication & Recovery**
>>> - remove incident artifacts and return to normal operations
>> - 5th Phase: **Post-Incident activity**
>>> - Document incidents
>>> - inform leadership
>>> - apply 
- 6th Phase: **Coordination**

2. Security Alerts
3. Teams-specific
4. Product-specific purpose



