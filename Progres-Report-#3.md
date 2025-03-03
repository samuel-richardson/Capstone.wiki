# Setting up SSL
Used Certbot, an open-source tool that helps with obtaining and renewing SSL/TLS certificates from Let's Encrypt, a free certificate authority. This was a crucial part for our project to seem like a legitimate website and to avoid any browser warnings for unsecure sites.

![image](https://github.com/user-attachments/assets/7ddfced1-8d84-4534-84eb-1bbcbb5d9aa0)
![image](https://github.com/user-attachments/assets/615a82de-e273-4892-80ef-60a1852fcd0b)


# Login Page (Will be used to collect analytics, no credentials)

Created a login page for Generator. This was created before we received the correct page to phish this client from, and later found to be only used by network administrators. 

![image](https://github.com/user-attachments/assets/a56db9cd-6148-482b-9223-379b46296b7b)

Using Generator's Forum page, where users will sign in, we created a page to look similar. Upon clicking the box to log in, users are redirected to the clients main domain page. 


![image](https://github.com/user-attachments/assets/57856ca0-e43c-4f94-a017-b2618b35daed)




Currently facing a warning on one client, likely due to email delivery sending from "xyz@generator-vt.com" while the sender service is provided from Oracle. 

![image](https://github.com/user-attachments/assets/1b26c0c3-a004-4301-b57a-800603ae7e79)
# Backend Email Sending
We made some additions and improvements to the framework for sending our phishing emails. This included adding functionality for adding sender profiles as well as targets using CSV files. Additionally, we added the functionality of storing the SMTP servers configuration within the database. Additionally, we changed to using uuids for sent emails, which will allow them to be used in the URL of the generated emails for data collection. These updates were made to the backend and can be seen [here](https://github.com/samuel-richardson/Capstone/blob/main/mailer/database.py).

Experimented with a flask web server to connect with this backend for sending emails. Although the tests were successful in the interest of time, a web app is too complex for our needs. The GitHub repository contains a web branch, should this become an option again. Located [here](https://github.com/samuel-richardson/Capstone/tree/web). In place, a command-line implementation will be completed.
![image](https://github.com/user-attachments/assets/c37d1f58-dbf4-4b4d-8bc5-ab49650cd2e7)

