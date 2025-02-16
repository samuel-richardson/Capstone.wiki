# Backend Server for Sending Emails and Managing the Campaign

I updated the mailer.py to function using functions instead of being a script on its own. This allows for later integration into the server component. To continue testing of email spoofing while working on the server, I created a small sender script for the time being shown below.

![image](https://github.com/user-attachments/assets/baf48531-f037-4571-9073-4f8eb619c4fd)

In addition to updating the mailer module, I also began database design and implementation. The database will be used to manage the sending of emails in bulk in an organized manner. The database has four tables so far. One for storing the campaigns being run, this allows for us to organize our other data and more easily send bulk with multiple clients. One is storing target information; this is how we know who to send emails to and what information to include. Another is for storing sender information; this allows us to send emails based on a configured sender, for example, specifying the email message, any spoofed information, and or mail servers. In addition to the [database here](https://github.com/samuel-richardson/Capstone/blob/main/mailer/database.py) I also created a Python script to test the database's functionality and the functions of the database program. This test can be found [here](https://github.com/samuel-richardson/Capstone/blob/main/mailer/dbtest.py). Running the test currently has the following output showing the functionality of the database and database functions.

![image](https://github.com/user-attachments/assets/3db726b1-6382-483a-a880-d4b49d3d59b7)

With this, the database and its related functions are working and can now be rolled into the program for sending emails. For testing purposes and further development, the MariaDB MYSQL server was created in a docker-compose container. The compose file can be found [here](https://github.com/samuel-richardson/Capstone/blob/main/docker/mariadb-docker-compose.yml). Testing locally and running the container in Podman are shown below.

![image](https://github.com/user-attachments/assets/235ac50a-8ea6-4d91-a5e3-46eb6bd29794)

Using containers and docker-compose will also allow for easy development of the Python server in the future. This is all set up and ready to go, meaning progress can now start on the user-facing side of interacting with sending emails.


# Email Testing

Previous testing of sending phishing emails resulted in them populating in the spam folder. Standard Google warning will appear and notify the user that the email is sent from an external domain. The external domain alert, however, is a small notification beside the emails subject. Alongside that notification, a larger warning will be presented if a name inside the email contains a name similar to one inside the organization, but the address does not belong to the domain or Gmail couldn't verify it came from the sender address. 

![image](https://github.com/user-attachments/assets/09ee921c-3b43-491c-b5bf-dfc92105fc02)

We were able to have emails populate in the normal inbox. To do this, the SENDERNAME was changed to a non-existent user in the domain. The only warning was the same external box next to the emails subject. This was tested with our "generator-vt.com" and "limerock.xyz" domains. Both domains were accepted into the inbox, ".xyz" was not flagged as suspicious.

![image](https://github.com/user-attachments/assets/acf840ae-86fe-4bac-a6cf-c333a1ad352a)

It is unlikely to spoof the domain name due to clients DMARC protection. We would need access to each clients '.com' DNS settings. When changing the sender name, SPF, DKIM, DMARC all pass. When attempting to spoof the domain, only SPF passes.

Workarounds we thought about would be using "Friendly-From" with a Return Path, but that still requires access to the main domain.

# NGINX

I set up an Nginx web server and installed PHP, as we want to use PHP for our websites instead of plain HTML. I completed this for both domains, limerock.xyz and generator-vt.com.

![image](https://github.com/user-attachments/assets/928a901a-6ac7-470a-bcbb-d9e68d33a9a2)
![image](https://github.com/user-attachments/assets/c6170921-12f9-4a88-8249-393ffb28ad08)

Additionally, I configured a robots.txt file for each domain to disallow web crawlers from indexing the content. This is done to prevent search engines from crawling and indexing the site.

![image](https://github.com/user-attachments/assets/514a4bfb-347c-423c-8ceb-133088197937)
![image](https://github.com/user-attachments/assets/fdd2f72c-fecf-4a58-a785-5ff2290260f3)

I also attempted to implement ModSecurity for added security, but encountered some issues during the setup. I plan to explore solutions and will work on resolving the issue moving forward.