# Methodology For Phishing Simulation and Analysis

## Build a phishing simulation platform.
The backbone of the phishing simulation is the infrastructure it is built on. Oracle Cloud was chosen to host public infrastructure due to its generous free tier of resources. A VPS like an OCI is also important since features such as reserved IPs and PTR records are more accessible than self-hosting and working with a retail ISP. This infrastructure will provide logging, sending, and web hosting for the phishing simulation. Each client will use separate nodes to separate data and distribute resources.
1. Create an Oracle Cloud Account.
2. Use identity management to configure logins for user account access to OCI and Networking.
3. Deploy a Ubuntu 24.04 micro1 OCI instance with amd64.
4. Obtain a reserved IP address from Oracle.
5. Modify the Ubuntu 24.04 instance to use the reserved IP. A reserved IP is needed for consistency and DNS records.
6. Download and configure gophish to run as a systemd process on the Ubuntu machine.
7. Setup a postfix SMTPS email server.
8. Create Python and bash scripts to send templated and AI-generated emails.
9. Install Mariadb and create databases for each client.
10. Use go phish (configured for MySQL) and another web hosting with php to run phishing websites and collect data in a SQL DB. This data does not include any personally identifiable information or other sensitive data, such as passwords.
11. Write connection logs and submission information the SQL db.

### Further details on postfix SMTPS
SMTPS is used because most VPS providers block outbound port 25 at the ISP level while still allowing 465 and 587 for tls and starttls implementations. A PTR record is also required but can be requested. Many email providers, such as Google, use it to verify emails. Otherwise, they will be dropped.
1. Obtain a domain name similar to clients.
2. Configure dns records for an email server on the domain.
3. Configure postfix smtps server, which only accepts smtps requests from local networks.
4. Request PTR records for IP and DNS from Oracle Cloud for verification.
5. Test email sending with a custom SMTPS server.

### Further details on SQL db.
The SQL database will serve as a logging and storage solution for data collected from phishing websites and can then be used to create analytics from the data.
1. Install mariadb SQL
2. Create DBs and tables for recording logs.
3. Implement DB insertion into web components.
4. Test web components with simulated data.
5. Use the data stored in the DB for analytics to aid training.

## Meet with clients to discuss deliverables and environment.
1. Establish objectives and client expectations
2. Gather information regarding client's environment and security posture

## Craft phishing materials based on information gathered from clients and other sources
Information about the client and the tools they use will be acquired primarily from public resources, along with any critical information supplemented by the client.
1. Gather information on the clients and employees from OSINT, such as investigating LinkedIn.
2. Supplement open-source information with other details from clients.
3. Use Gophish and custom tools to template emails.
4. Use AI to generate target emails.

## Conduct phishing simulations
1. Launch simulated phishing attacks 
2. Monitor user interaction and collect data

## Analyze data gathered from simulations to formulate training material and recommendations.
1. See how effective different phishing attacks are and compare
2. Generate a visual for client 

## Meet with the client to present training materials and recommendations.
1. Create meeting with client and present data and recommendations to increase security