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

