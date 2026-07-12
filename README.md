## **Cybersecurity Research & Development Portfolio** 

12-07-2026 

**─** 

Rudraksh Yadav 
rudrakshyadav816@gmail.com 
rudraksh-yadav-340591230/ 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 1 

## **INDEX** 

1. Introduction 

2. 1st Year Projects (2023) 

2.1 Data Limit Bypass System 2.2 Bug Hunting (Web Exploitation) 2.3 Dark Web Exploration (Onion Routing) 2.4 Wi-Fi Exploitation (MAC Spoofing Attack) 

3. 2nd Year Projects (2024) 3.1 Data Scraper 1.0 (Selenium-Based) 3.2 Data Scraper 1.1 (Optimized Scraper) 3.3 OSINT Methodology Development 3.4 Cyber Recon and Defence Toolkit (Flask-Based) 4. 3rd Year Projects (2025) 

4.1 Bug Hunting (Payment System VAPT) 

4.2 Data Scraper 2.0 (Requests-Based) 4.3 Data Scraper 2.1 (CSRF Exploitation) 4.4 Data Scraper 2.2 (Advanced Recon + Multithreading) 4.5 Data Scraper 3.0 

5. Internship Project (2026) 

5.1 LinkSpy (Visitor Intelligence & Threat Monitoring Platform) 

5.2 Cyber Citizen Hub (CVN) – Cybercrime Reporting & Investigation Platform 

5.3 Investigation of Unethical Gaming Websites 

5. Conclusion 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 2 

## **1. Introduction** 

This document presents a structured overview of cybersecurity projects developed across three academic years. The work focuses on practical implementation of offensive security techniques, data extraction systems, and network-level exploitation, supported by automation and analysis. 

The primary objective of these projects is to understand real-world system weaknesses, identify vulnerabilities in web applications and networks, and develop efficient methods to interact with and analyze large-scale data. Each project is designed to explore specific areas such as authentication flaws, session management issues, insecure configurations, and lack of input validation. 

The work spans multiple domains, including web application security, network security, reconnaissance methodologies, and data engineering. It also demonstrates the transition from manual and GUI-based approaches to optimized, script-driven and API-based solutions, improving efficiency, scalability, and control. 

These projects collectively reflect applied knowledge of penetration testing, vulnerability assessment, automation, and data processing, with emphasis on understanding both attack mechanisms and underlying system behavior. 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 3 

## **2. 1st Year Projects** 

## Data Limit Bypass System : 

- Problem : Students were restricted to 3 GB of data per day on the college network, limiting continuous usage. 

- Solution : Developed a Python-based automation script that continuously monitored internet connectivity and triggered re-authentication once the data limit was reached, enabling extended usage. 

- Concept : The network relied on session-based authentication with data caps. 

- After the limit was exhausted, access depended on session validity. 

- By automating repeated login attempts and session resets, the script 

- maintained an active authenticated session, exploiting weak enforcement of rate limiting. 

## Bug Hunting (Web Exploitation) : 

Problem : Required extracting user data from an organization’s website for 

structured processing and display. 

- Solution : Performed penetration testing, bypassed authentication mechanisms, 

escalated privileges to admin level, and accessed the backend database. 

- Concept : Weak input sanitization enabled SQL Injection, allowing manipulation 

- of database queries. Directory traversal vulnerabilities exposed 

- restricted resources. These combined flaws led to privilege escalation 

- and direct database access. 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 4 

## Dark Web Exploration (Onion Routing) : 

Problem : Required understanding of anonymous communication systems. 

Solution : Studied darknet platforms and analyzed onion routing mechanisms. 

Concept : Onion routing encrypts data in multiple layers and routes it through several nodes. Each node decrypts only one layer, ensuring anonymity 

and preventing tracing of the original source. 

## Wi-Fi Exploitation (MAC Spoofing Attack) : 

Problem : Limited access due to low-privilege accounts and restricted bandwidth. 

Solution : Identified higher-privileged devices, disconnected them using deauthentication techniques, spoofed their MAC address, and reused their authenticated session. 

Concept : The network associated user privileges with MAC addresses instead of secure session validation. By capturing and spoofing a privileged 

device’s MAC address after forcing it offline, the system granted 

equivalent access, exposing weak identity binding mechanisms. 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 5 

## **3. 2nd Year Projects** 

## Data Scraper 1.0 (Selenium-Based) : 

Problem : Lack of accessible and structured information about individuals 

within the organization, making identification and tracking difficult. 

- Solution : Developed a Selenium-based automation script to log into multiple 

- user accounts, extract data, and store it in a structured database. 

- Built a web interface with a search feature to retrieve information. 

- Approximately 10,000 user records were collected. 

- Concept : The authentication system followed predictable credential patterns. 

- Selenium automated browser interactions to perform repeated logins, 

- extract user data, and store it systematically. This highlighted 

- weaknesses in authentication design and lack of rate limiting. 

## Data Scraper 1.1 (Optimized Scraper) : 

Problem : Previous implementation lacked clear mapping between IDs and users 

- and required high processing time (~1 minute per user). 

Solution : Optimized the scraper to extract only essential fields such as 

ID, name, and email using fewer request-response cycles, 

improving both speed and accuracy. 

Concept : The system used weak credentials (ID:ID pattern). 

By directly interacting with backend endpoints instead of full 

browser automation, the number of requests was reduced to ~4 per user, 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 6 

significantly increasing efficiency. 

## OSINT Methodology Development : 

Problem : Required a structured approach for collecting precise and relevant information about targets. 

- Solution : Developed a methodology to gather and correlate publicly available 

data from multiple sources, including social platforms and open records. 

- Concept : OSINT involves collecting publicly available information and correlating small data points to build detailed profiles. 

This includes analyzing digital footprints, behavior patterns, 

- and publicly shared data. 

## Cyber Recon and Defence Toolkit (Flask-Based) : 

Problem : Cybersecurity learners require practical exposure to attack vectors 

and real-world scenarios. 

Solution : Built a Flask-based application integrating multiple modules 

to simulate different cybersecurity scenarios and attack techniques. 

Concept :  A modular architecture allows independent components to simulate various attack vectors. This helps in understanding attacker behavior, 

system vulnerabilities, and defensive mechanisms in a controlled environment. 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 7 

## **4. 3rd Year Projects** 

## Bug Hunting (Payment System VAPT) : 

Problem : Reports suggested possible bypass of the college fee payment system, requiring validation and analysis. 

- Solution : Performed Vulnerability Assessment and Penetration Testing (VAPT) 

- on the application, identified critical vulnerabilities, and 

- documented them with proof-of-concept. 

Concept : The application contained business logic flaws and lacked proper 

- input validation. By manipulating request flow and exploiting 

- logical inconsistencies, it was possible to bypass intended 

- transaction processes. 

## Data Scraper 2.0 (Requests-Based) : 

Problem : Previous Selenium-based scraper was inefficient, slow, and consumed 

- high system resources due to browser automation. 

Solution : Rebuilt the scraper using Python requests module to directly 

- communicate with server endpoints, reducing processing time 

to approximately 8–10 seconds per user. 

Concept : Web applications operate over HTTP/HTTPS protocols using APIs. 

- By sending crafted requests directly to endpoints, browser overhead 

- is eliminated. This improves efficiency, reliability, and allows 

better handling of logging, exceptions, and structured data processing. 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 8 

## Data Scraper 2.1 (CSRF Exploitation) : 

Problem : Needed a method to control accounts beyond data visibility, 

- specifically for accounts using default credentials. 

- Solution : Automated password change functionality for such accounts 

- without direct user interaction. 

Concept : The application lacked CSRF protection mechanisms. 

By replicating authenticated requests, sensitive actions such as 

- password changes could be executed without verifying request origin, 

- exposing a CSRF vulnerability. 

## Data Scraper 2.2 (Advanced Recon + Multithreading) : 

Problem : Previous approach was ineffective for accounts where passwords 

had already been changed. 

- Solution : Developed an advanced methodology combining reconnaissance techniques 

- with multithreading to target such accounts efficiently at scale. 

Concept : Active and passive reconnaissance provided additional data points 

for targeting. Multithreading enabled parallel execution of tasks, 

- significantly improving performance and reducing total processing time. 

## Data Scraper 3.0 : 

Problem :— 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 9 

Solution :— 

Concept :— 

## **5. Internship Project** 

## LinkSpy - Visitor Intelligence & Threat Monitoring Platform : 

Problem : Modern firewalls and EDR agents easily flag standard tracking links and embedded PDFs, alerting targets and ruining digital investigations. 

Solution : LinkSpy dynamically generates convincing social-engineering templates and documents that mimic trusted services to ensure target engagement. 

Concept : A **Python** tracking engine hosted on **AWS** and proxied through **Cloudflare** to mask endpoints behind high-reputation CDN edge infrastructure, managed via a centralized **Flask** dashboard for real-time geolocation and IP intelligence. 

## Cyber Citizen Hub (CVN) – Cybercrime Reporting & Investigation Platform : 

Problem : Decentralized or legacy cybercrime reporting systems often lack seamless collaboration between citizens and law enforcement, leading to slow response times, poor case tracking, and inefficient data triaging for fast-evolving digital crimes. 

Solution : Cyber Citizen Hub (CVN) provides a centralized, role-based platform that streamlines the intake, tracking, and management of diverse cyber threats like phishing, financial fraud, and identity theft. 

Concept : A full-stack application built using **React** for the frontend and **Flask** with **SQLite** for the backend, featuring dedicated investigative dashboards, secure OTP verification, audit logging, and automated case-analytics modules. 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 10 

## Investigation of unethical gaming websites : 

Problem : Numerous illegal betting websites were operating across India, causing significant financial, psychological, and social harm to users. To combat this issue, Superintendent of Police (SP) Sumeet Meharda assigned me the task of identifying the infrastructure behind these websites and supporting their large-scale disruption. 

Solution : Through technical investigation, infrastructure analysis, and the development of custom automation tools, we successfully contributed to the takedown of **1,500+ illegal betting websites** and **25+ servers** hosting these operations. 

Concept : The investigation began with a collection of betting website URLs. Initial analysis revealed that many of these domains pointed to proxy or intermediary servers. Simply taking down individual domains would have had minimal long-term impact, as new domains could be deployed rapidly. 

The objective was to identify the **origin infrastructure** —the backend servers responsible for hosting and managing multiple betting websites. To achieve this, I developed a **Pythonbased correlation and investigation tool** that analyzed relationships between domains, IP addresses, hosting patterns, SSL certificates, DNS records, and other infrastructure indicators. This enabled us to trace multiple websites back to their common hosting infrastructure, allowing coordinated action against the underlying servers rather than individual domains. 

By targeting the root infrastructure instead of isolated websites, the investigation significantly increased the effectiveness and scale of enforcement efforts. 

**Cybersecurity Research & Development Portfolio** Offensive Security | Data Intelligence | Network Exploitation | Automation 11 

## **5. Conclusion** 

This document presents a comprehensive overview of cybersecurity projects developed across three academic years, focusing on practical implementation, system analysis, and process optimization. The work demonstrates a progression from basic automation and exploratory analysis to advanced techniques involving direct system interaction, vulnerability identification, and large-scale data processing. 

Through these projects, key areas such as web application security, network behavior, authentication mechanisms, and data handling were analyzed in depth. The transition from manual and GUI-based approaches to efficient, script-driven methodologies reflects improved understanding of system architecture and communication protocols. 

The findings highlight that many real-world systems are vulnerable due to weak input validation, improper session management, and flawed logical design. Identifying such weaknesses provides insight into how systems can be strengthened through better security practices and defensive implementation. 

Overall, this work establishes a strong foundation in cybersecurity concepts, combining technical execution with analytical thinking, and emphasizes the importance of understanding both offensive techniques and their role in improving system security. 

