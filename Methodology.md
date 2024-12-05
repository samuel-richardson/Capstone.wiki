# Methodology For Phishing Simulation and Analysis

## Build a phishing simulation platform.
The backbone of the phishing simulation is the infrastructure it is built on. [[Oracle Cloud]] was chosen to host public infrastructure due to its generous free tier of resources. A VPS like an OCI is also important since features such as reserved IPs and PTR records are more accessible than self-hosting and working with a retail ISP. This infrastructure will provide logging, sending, and web hosting for the phishing simulation. Each client will use separate nodes to separate data and distribute resources.
1. Create an Oracle Cloud Account.
2. Use identity management to configure logins for user account access to OCI and Networking.
3. Deploy a Ubuntu 24.04 micro1 OCI instance with amd64.
4. Obtain a reserved IP address from Oracle.
5. Modify the Ubuntu 24.04 instance to use the reserved IP. A reserved IP is needed for consistency and DNS records.
6. Download and configure gophish to run as a systemd process on the Ubuntu machine.
7. Setup a postfix SMTPS email server.
8. Create Python and bash scripts to send templated and AI-generated emails.
9. Install Mariadb and create databases for each client.
10. Use gophish (configured for MySQL) and another web hosting with php to run phishing websites and collect data in a SQL DB. This data does not include any personally identifiable information or other sensitive data, such as passwords. Running [[gophish as a service]].
11. Write connection logs and submission information the SQL db.

### Further details on postfix SMTPS
SMTPS is used because most VPS providers block outbound port 25 at the ISP level while still allowing 465 and 587 for tls and starttls implementations. A PTR record is also required but can be requested. Many email providers, such as Google, use it to verify emails. Otherwise, they will be dropped. Several SMTP providers were tested as an alternative to running our own server. However, they have protections in place to protect against their service being used for phishing. For example, one provider recognized the use of an email being sent by gophish; additionally, the same provider doesn't allow domains younger than 3 months to send more than 1 email a day.
1. Obtain a domain name similar to clients.
2. Configure DNS records for an email server on the domain. The current DNS records can be found using `dig limerock.xyz` and were configured using namecheaps dns. 
3. Configure [[postfix smtps server]], which only accepts smtps requests from local networks.
4. Request PTR records for IP and DNS from Oracle Cloud for verification.
5. Test email sending with a custom SMTPS server.

### Further details on SQL DB.
The SQL database will serve as a logging and storage solution for data collected from phishing websites and can then be used to create analytics from the data.
1. Install mariadb SQL
2. Create DBs and tables for recording logs.
3. Implement DB insertion into web components.
4. Test web components with simulated data.
5. Use the data stored in the DB for analytics to aid training.

## Reached out and met with clients to discuss deliverables and environment.
1. Established objectives and client expectations, which each hold similar values: improving security posture and finding an interest in receiving additional resources like training. 
2. Gathered information regarding client's environment and security posture. Information gathered includes the size of the company, employee names, platforms and tools used, and rough understand of company's understanding of security awareness. 

## Craft phishing materials based on information gathered from clients and other sources
Information about the client and the tools they use will be acquired primarily from public resources, along with any critical information supplemented by the client.
1. Gather information on the clients and employees from OSINT, such as investigating LinkedIn and other forms of social media.
2. Supplement open-source information with other details from clients.
3. Use Gophish and custom tools to template emails.
4. Use AI to generate target emails. Below is an example chatgpt gave us, as a trial run.
![image](https://github.com/user-attachments/assets/70cb3953-654d-44c2-a6b8-0997066bd46a)


## Conduct phishing simulations
1. When the infrastructure is done, employee emails have been retrieved, OSINT has been completed and the emails have been crafted, we will launch the simulated phishing attacks.
2. Monitor and capture user interactions, such as clicks and responses to links within the phishing emails, but to make it clear we are not collecting sensitive information like login credentials. Our aim is purely to understand how people respond to phishing attempts. We are also not releasing names of those who clicked the email to prevent embarrassment and any other negative emotion.

## Analyze data gathered from simulations to formulate training material and recommendations.
1. Effectively categorize AI vs hand-crafted emails and the success rates of input. This will include what the actual email sent out was, whether it be a login attempt, account locked, or some other form of the templates in the documentation. 
2. We will be taking the data we collected and turn them into graphs and other visuals for our clients to digest the information easily. We are looking to do a video explaining email headers and what to look for when analyzing suspicious emails. We are aiming to make these very engaging videos to make sure they grasp the information. We are going to make recommendations based off of our results and the client's environment. 

## Meet with the client to present training materials and recommendations.
1. After our simulation and when data collection has stopped, we will reach out to the client and schedule a follow up meeting to present our findings, identify vulnerable areas, and offer a security training tailored to the company that is engaging. 