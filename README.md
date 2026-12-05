
# SOC Automation Project

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Blue_Team-blue)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-005571)
![Shuffle](https://img.shields.io/badge/SOAR-Shuffle-orange)
![TheHive](https://img.shields.io/badge/Case_Management-TheHive-yellow)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420)
![Cloud](https://img.shields.io/badge/Cloud-Vultr-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project demonstrates the design, deployment, and implementation of an automated Security Operations Center (SOC) environment using Wazuh, Shuffle, and TheHive.

The project replicates a real-world SOC environment by integrating endpoint monitoring, threat detection, automated alert enrichment, incident management, and analyst notifications into a centralized security workflow.

Using cloud-hosted infrastructure and security automation tools, the environment processes security events from a Windows endpoint, generates alerts, enriches indicators of compromise (IOCs), and automatically creates investigation alerts for SOC analysts.

The primary objective of this project was to gain hands-on experience in security operations, incident response, SIEM administration, SOAR integration, and cloud infrastructure management while reducing repetitive manual security tasks.

---

## Project Objectives

- Deploy a cloud-based SOC infrastructure.
- Configure a centralized SIEM environment using Wazuh.
- Collect and analyze Windows endpoint security telemetry.
- Integrate security automation using Shuffle SOAR.
- Enrich indicators of compromise using VirusTotal.
- Automate security alert creation in TheHive.
- Configure automated email notifications.
- Simulate and investigate security events.
- Establish an end-to-end security detection and incident response workflow.

---

## SOC Architecture

```mermaid
flowchart TD
    A[Windows 11 Endpoint] --> B[Wazuh Agent]
    B --> C[Wazuh Manager / SIEM]
    C --> D[Shuffle / SOAR]
    D --> E[VirusTotal Threat Intelligence]
    E --> D
    D --> F[TheHive Incident Management]
    D --> G[Automated Email Notification]
    F --> H[SOC Analyst]
    G --> H
    H --> I[Investigation and Incident Response]
```

### Workflow Overview

1. Security events are generated on the Windows endpoint.
2. The Wazuh Agent collects and forwards endpoint telemetry.
3. Wazuh analyzes security events and generates alerts.
4. Qualifying alerts are forwarded to Shuffle through a webhook.
5. Shuffle extracts relevant indicators of compromise.
6. VirusTotal enriches supported indicators with threat intelligence.
7. Shuffle automatically creates security alerts in TheHive.
8. Email notifications are sent to the SOC analyst.
9. The analyst reviews the alert and performs incident investigation.

---

## Technologies Used

| Technology | Function |
|---|---|
| Wazuh | Security Information and Event Management (SIEM) |
| Shuffle | Security Orchestration, Automation and Response (SOAR) |
| TheHive | Incident response and case management |
| VirusTotal | Threat intelligence and IOC enrichment |
| Apache Cassandra | Database management |
| Elasticsearch | Data indexing and search |
| Vultr | Cloud infrastructure hosting |
| Ubuntu Server | Linux server environment |
| Windows 11 | Endpoint monitoring and security testing |
| SSH | Secure remote administration |
| REST APIs | Communication between security platforms |
| Webhooks | Automated security alert forwarding |

---

## Lab Environment

The SOC infrastructure was deployed using Vultr cloud services, with separate virtual machines dedicated to security monitoring and incident management.

| System | Operating System | Purpose |
|---|---|---|
| Virtual Machine 1 | Ubuntu Server | Wazuh Manager and SIEM |
| Virtual Machine 2 | Ubuntu Server | TheHive, Cassandra and Elasticsearch |
| Endpoint | Windows 11 | Security event generation and monitoring |
| Shuffle | SOAR Platform | Security workflow automation |
| VirusTotal | Cloud API | Threat intelligence enrichment |

Separating the infrastructure into dedicated systems improves resource management, scalability, troubleshooting, and service isolation.

For additional setup information, refer to
[Prerequisite.md](./Prerequisite.md).

---

## Project Implementation

### Step 1: Deploy Cloud Infrastructure

Two virtual machines were provisioned using Vultr to host the core SOC infrastructure.

The first virtual machine was dedicated to Wazuh, while the second hosted TheHive and its supporting database and indexing services.

Secure remote access was established using SSH.

```bash
ssh username@SERVER_IP
```

Cloud firewall rules were configured to permit the required communication between services while restricting unnecessary network access.

### Step 2: Install and Configure Wazuh

Wazuh was deployed as the centralized SIEM platform responsible for collecting, analyzing, and monitoring security events.

The Wazuh environment provides:

- Endpoint security monitoring
- Log collection and analysis
- Threat detection
- File integrity monitoring
- Security alert generation
- Security event investigation

The Wazuh dashboard was used to monitor connected endpoints, review security alerts, and investigate suspicious activity.

### Step 3: Configure Apache Cassandra

Apache Cassandra was configured as the database backend supporting TheHive.

The Cassandra configuration file was modified to establish the appropriate cluster and network configuration.

```bash
sudo nano /etc/cassandra/cassandra.yaml
```

Configuration included:

- Cluster name
- Listen address
- RPC address
- Seed configuration
- Network communication

Following configuration, the Cassandra service was restarted.

```bash
sudo systemctl restart cassandra
sudo systemctl status cassandra
```

### Step 4: Configure Elasticsearch

Elasticsearch was configured to provide indexing and search functionality for TheHive.

```bash
sudo nano /etc/elasticsearch/elasticsearch.yml
```

The configuration established the appropriate node settings, cluster configuration, and network connectivity.

The service was restarted and checked using:

```bash
sudo systemctl restart elasticsearch
sudo systemctl status elasticsearch
```

### Step 5: Install and Configure TheHive

TheHive was configured as the centralized incident response and case management platform.

The application configuration file was modified to establish communication with Cassandra and Elasticsearch.

```bash
sudo nano /etc/thehive/application.conf
```

TheHive was then enabled and started.

```bash
sudo systemctl enable --now thehive
sudo systemctl status thehive
```

TheHive provides a centralized environment for:

- Security alert management
- Incident investigation
- Case creation
- Observable analysis
- Investigation task assignment
- Incident response documentation

### Step 6: Configure Windows Endpoint Monitoring

A Windows 11 virtual machine was configured as the monitored endpoint.

The Wazuh Agent was installed and registered with the Wazuh Manager.

The endpoint provides security telemetry, including:

- Windows security logs
- Authentication events
- System activity
- File integrity events
- Security-related endpoint activity

Agent connectivity was verified through the Wazuh dashboard, establishing centralized monitoring of the Windows environment.

### Step 7: Integrate Wazuh with Shuffle

Shuffle was configured as the SOAR platform responsible for automating security alert processing.

A webhook was established to receive qualifying security alerts from Wazuh.

The automation workflow performs the following actions:

1. Receives security alert data from Wazuh.
2. Parses the incoming JSON payload.
3. Extracts relevant security event information.
4. Identifies supported indicators of compromise.
5. Performs threat intelligence enrichment.
6. Forwards enriched alerts to TheHive.
7. Sends notifications to the SOC analyst.

This integration reduces the manual effort required to transfer and process security alerts across multiple platforms.

### Step 8: Integrate VirusTotal Threat Intelligence

VirusTotal was integrated into the Shuffle workflow to provide additional context about indicators of compromise.

Supported indicators include:

- File hashes
- IP addresses
- Domain names
- URLs

The threat intelligence workflow retrieves available reputation information and associates relevant findings with the original security alert.

This additional context supports alert prioritization and helps analysts make informed investigation decisions.

API credentials are managed separately from publicly accessible project files.

### Step 9: Automate Security Alert Creation in TheHive

TheHive was integrated with Shuffle using its REST API.

When a qualifying security alert is processed, Shuffle creates a corresponding alert within TheHive.

The automated alert contains relevant information, including:

- Alert title
- Detection timestamp
- Alert severity
- Affected endpoint
- Wazuh detection rule
- Security event description
- Indicators of compromise
- Threat intelligence findings

SOC analysts can review incoming alerts, create investigation cases, document findings, and determine appropriate response actions.

### Step 10: Configure Automated Email Notifications

An automated notification workflow was configured to inform SOC analysts when qualifying security events are detected.

Email notifications provide relevant incident information, including:

- Security alert summary
- Affected endpoint
- Alert severity
- Detection timestamp
- Available threat intelligence
- Investigation details

This enables analysts to receive security notifications without continuously monitoring multiple dashboards.

---

## Automated Incident Response Workflow

```mermaid
flowchart TD
    A[Security Event Detected] --> B[Wazuh Generates Alert]
    B --> C[Shuffle Receives Webhook]
    C --> D[Extract Alert Information]
    D --> E{Supported IOC Available?}
    E -->|Yes| F[VirusTotal Enrichment]
    E -->|No| G[Process Original Alert]
    F --> H[Create TheHive Alert]
    G --> H
    H --> I[Send Email Notification]
    I --> J[SOC Analyst Investigation]
    J --> K[Determine Response]
    K --> L[Document Findings]
```

The automated workflow centralizes security event processing and reduces the number of manual steps required during the initial stages of incident response.

Human oversight is maintained throughout the investigation and response process.

---

## Security Event Simulation

Security events were simulated within the controlled lab environment to evaluate the detection and automation capabilities of the SOC infrastructure.

The validation process focused on the following scenarios:

| Security Scenario | Expected Security Outcome |
|---|---|
| Failed authentication attempts | Authentication event detection |
| File integrity modifications | File integrity monitoring alert |
| Suspicious endpoint activity | Security event generation |
| Qualifying Wazuh alert | Automated Shuffle workflow execution |
| Supported indicator of compromise | VirusTotal threat intelligence enrichment |
| Processed security alert | Automated TheHive alert creation |
| Qualifying security incident | Email notification to SOC analyst |

All security simulations were conducted within an authorized, isolated lab environment.

---

## Testing and Validation

The SOC environment was evaluated across its core infrastructure, security monitoring, automation, and incident management components.

| Component | Validation |
|---|---|
| Cloud Infrastructure | Virtual machines deployed and accessible |
| Wazuh Manager | SIEM services operational |
| Wazuh Agent | Windows endpoint connected |
| Cassandra | Database service operational |
| Elasticsearch | Indexing service operational |
| TheHive | Incident management platform accessible |
| Shuffle | Security workflow configured |
| Webhook Integration | Wazuh alerts forwarded to Shuffle |
| VirusTotal | Threat intelligence enrichment integrated |
| TheHive API | Automated alert creation configured |
| Email Notifications | Automated notification workflow configured |
| End-to-End Workflow | Security event processing validated |

---

## Project Results

The completed SOC automation environment demonstrates the integration of multiple cybersecurity technologies into a centralized security operations workflow.

The project establishes the following capabilities:

- Centralized endpoint security monitoring.
- Automated security alert collection and processing.
- Threat intelligence enrichment of supported indicators.
- Automated incident alert creation.
- Centralized security investigation management.
- Automated analyst notifications.
- Reduced manual alert handling.
- Improved consistency in security event processing.

The environment demonstrates how SIEM and SOAR platforms can work together to streamline security operations and support incident response.

---

## Challenges and Solutions

### Infrastructure Configuration

Deploying multiple security services required careful management of system resources, configuration dependencies, and network communication.

Separating Wazuh and TheHive into dedicated virtual machines provided a more manageable infrastructure.

### Database and Service Dependencies

TheHive relies on supporting database and indexing services.

Service dependencies were addressed through configuration management, service status checks, and troubleshooting of application logs.

### Cross-Platform Integration

Connecting Wazuh, Shuffle, VirusTotal, and TheHive required consistent communication between different security platforms.

Webhooks and REST APIs provided the integration mechanisms required to automate data transfer and security alert processing.

### Alert Data Processing

Security alerts contain multiple fields and nested data structures.

The automation workflow extracts relevant security information and formats it for threat intelligence enrichment and incident management.

### Credential Management

API integrations require authentication credentials.

Sensitive credentials were kept separate from public repository content to reduce the risk of unauthorized access.

---

## Skills Demonstrated

### Security Operations

- SIEM deployment and administration
- Endpoint security monitoring
- Security log analysis
- Threat detection
- Security alert triage
- Indicator of compromise analysis
- Incident response fundamentals
- Threat intelligence integration

### Security Automation

- SOAR workflow development
- Automated alert processing
- REST API integration
- Webhook configuration
- JSON data processing
- Automated incident management
- Security notification workflows

### Cloud and Infrastructure

- Cloud infrastructure provisioning
- Linux system administration
- Windows endpoint administration
- SSH remote administration
- Database configuration
- Network security fundamentals
- Service troubleshooting

---

## Security Best Practices

The project incorporates the following security considerations:

- Restricting access to cloud-hosted services.
- Protecting authentication credentials and API keys.
- Applying least-privilege access controls.
- Separating security monitoring and incident management services.
- Avoiding unnecessary public exposure of database services.
- Using authorized environments for security testing.
- Maintaining human oversight of incident response decisions.

---

## Project Completion Checklist

- [x] Deploy cloud infrastructure using Vultr.
- [x] Install and configure Wazuh.
- [x] Configure Apache Cassandra.
- [x] Configure Elasticsearch.
- [x] Install and configure TheHive.
- [x] Configure Windows endpoint monitoring.
- [x] Connect Wazuh Agent to Wazuh Manager.
- [x] Integrate Wazuh with Shuffle.
- [x] Configure automated security workflows.
- [x] Integrate VirusTotal threat intelligence.
- [x] Automate TheHive alert creation.
- [x] Configure automated email notifications.
- [x] Validate the end-to-end SOC workflow.
- [x] Complete project documentation.

---

## Future Improvements

Although the core SOC automation workflow is complete, the environment can be expanded through:

- Sysmon integration for enhanced endpoint telemetry.
- Custom Wazuh detection rules.
- MITRE ATT&CK detection mapping.
- Automated phishing analysis.
- Alert deduplication and correlation.
- Severity-based incident prioritization.
- Automated endpoint isolation with analyst approval.
- Additional Windows and Linux endpoints.
- Mean Time to Detect (MTTD) measurement.
- Mean Time to Respond (MTTR) measurement.
- Security operations reporting dashboards.

---

## Conclusion

This project demonstrates the practical implementation of a Security Operations Center automation environment through the integration of Wazuh, Shuffle, TheHive, and VirusTotal.

By combining centralized security monitoring, automated threat intelligence enrichment, incident management, and analyst notifications, the project illustrates how security automation can improve operational efficiency and support incident response.

The project provided hands-on experience with technologies and workflows commonly used in SOC environments while strengthening practical knowledge of cybersecurity, cloud infrastructure, security automation, and system administration.

---

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [TheHive Documentation](https://docs.strangebee.com/)
- [Shuffle SOAR](https://shuffler.io/)
- [VirusTotal Documentation](https://docs.virustotal.com/)
- [Apache Cassandra](https://cassandra.apache.org/)
- [Elasticsearch](https://www.elastic.co/)
- [Vultr Documentation](https://docs.vultr.com/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

---

## Author

**Md Al Minhaz**

Cybersecurity | Security Operations | Cloud Security | Security Automation

[GitHub](https://github.com/Mdalminhaz)

---

*This project was developed for educational purposes and hands-on cybersecurity experience within an authorized lab environment.*


