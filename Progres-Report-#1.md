# Progress Report #1

## Email Spoofing and Escaping Spam
### Sending emails.
In order to spoof emails, we needed to acquire both an SMTP server to really our messages as well as a domain. The ownage of the domain allows us to configure both dkim and spf so that we can send emails to Microsoft and Google inboxes. In addition to the use of our own SMTP server, which allows us to authenticate with and send emails as credentials of our choice.

Using Oracle's built-in email server for OCI clients, we configured both spf and dkim as well as created authorized senders. We are using the Oracles solution since it is both free and provides easy management of dkim keys. The content of authorized senders is sensitive, so it will not be shown; however, it contains the spoofed emails and their addresses. The screenshot below shows the Email setup.
![image](https://github.com/user-attachments/assets/5f695682-47f4-43f5-8c0d-0a3caa544a49)

To support the email setup, the purchased domain `limerock.xyz` also had to be configured. Purchased on Namecheap txt records were made for spf, dkim, and dmarc to give the domain as much trustworthiness as necessary.
![image](https://github.com/user-attachments/assets/27b6a1d2-cbe6-4aee-bace-64dfe1a69fb2)

With this infrastructure being built, we are now able to send emails using this server and domain. Since we are using our own email server,, we can bypass SPF, which checks the send IP address against the sender domain DNS records. Sending an email pretending to be sam@limerock.com results in the below email arriving in the spam folder. The email will arrive in the spam folder since it fails DKIM when the email signature is checked against limerock.com's actual key signature.
![image](https://github.com/user-attachments/assets/998ce0c2-a880-47e2-a0d5-e552a1264029)
A similar result happens when sending as sam@limerock.xyz but spoofing the from header to be sam@limerock.com.
![image](https://github.com/user-attachments/assets/7042993d-873a-46f1-8cb6-80cfaef143ef)

Although sending emails this way makes them look very real, they are still sent to spam and may be overlooked, or the Google warning will raise suspicion. Since a spoofed email will always fail dmarc and dkim, using our look-alike domain may help us stay out of spam, but by passing these checks by ensuring we have all checks for email validity spf, dkim, and dmarc. Despite these additions, all emails sent to .xyz TLDs will be sent to spam by Google and Microsoft despite passing all checks, as shown below.
![image](https://github.com/user-attachments/assets/50a04bcb-4baf-4f23-8d38-886c356e4ab1)
![image](https://github.com/user-attachments/assets/8763f7f2-7d8c-40f5-bd1f-658e1aa1be0b)

It may be possible to find a way out of the spam folder; however, for the time being, we have not been able to do this.

To facilitate the sending of emails, a script was created to send emails based on a template and specific information. This outlines the framework for the mass sending of emails to clients based on templates. The script, while currently in testing, takes in names, emails, and spoofing information and sends an email based on an HTML template with requisite details for the individual added in. The output of the script below shows the raw text of the sent email, and all the above emails were sent using this script.
![image](https://github.com/user-attachments/assets/6288ce6d-97f6-48c2-9a0f-6da5a02f92ec)



