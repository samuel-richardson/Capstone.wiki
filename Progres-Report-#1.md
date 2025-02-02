# Progress Report #1

## Email Spoofing and Escaping Spam
### Sending emails.
In order to spoof emails, we needed to acquire both an SMTP server to really our messages as well as a domain. The ownage of the domain allows us to configure both dkim and spf so that we can send emails to Microsoft and Google inboxes. In addition to the use of our own SMTP server, which allows us to authenticate with and send emails as credentials of our choice.

Using Oracle's built-in email server for OCI clients, we configured both spf and dkim as well as created authorized senders. We are using the Oracles solution since it is both free and provides easy management of dkim keys. The content of authorized senders is sensitive, so it will not be shown; however, it contains the spoofed emails and their addresses. The screenshot below shows the Email setup.
![image](https://github.com/user-attachments/assets/5f695682-47f4-43f5-8c0d-0a3caa544a49)

To support the email setup, the purchased domain `limerock.xyz` also had to be configured. Purchased on Namecheap txt records were made for spf, dkim, and dmarc to give the domain as much trustworthiness as necessary.
![image](https://github.com/user-attachments/assets/27b6a1d2-cbe6-4aee-bace-64dfe1a69fb2)

With this infrastructure being built, we are now able to send emails using this server and domain. Since we are using our own email server,, we can bypass SPF, which checks the send IP address against the sender domain DNS records. Sending an email pretending to be sam@limerock.com results in the below email arriving in the spam folder. The email will arrive in the spam folder since it fails DKIM when the email signature is checked against limerock.com's actually key signature.
![image](https://github.com/user-attachments/assets/998ce0c2-a880-47e2-a0d5-e552a1264029)


