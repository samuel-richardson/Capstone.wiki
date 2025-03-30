# Campaign Ideas
We are going to be running 2 campaigns for Generator and 1 for Limerock. We brainstormed ideas catered to the companies internal. Generator uses Google products, while Limerock uses Microsoft. Generator is more artistic and uses tools like laser printers and popular software, which is what we are targeting. Limerock occasionally gives out merchandise accordingly with other companies, which is what we are targeting. Our second campaign for Generator is what we are considering as a wildcard and more of a "will people actually click this??" type of phishing email. 

# Email Templates
We have decided to do three different topics in order for users to click our phishing campaigns. Our campaigns consist of faking policy changes that requires the user to take action, a company-arranged sponsorship, and a really fake campaign. We wanted to stray away from the typical templates uses because they're so overly done and are hoping to take more of a human interaction approach to our phishing emails.

Linked below are rough ideas of what our company-arranged sponsorship will look like. This will be edited to be more professional and appealing for users to click on. We have sender information, but will put it in when we go to send emails out. 
![image](https://github.com/user-attachments/assets/0e1d4f03-da56-4898-a652-4c05be718aad)
![image](https://github.com/user-attachments/assets/1452b2fb-82ac-4127-8790-f0e330add482)

# Email sending application
The email sending application has reached 99% completion with some improvements to be made as it is used. The application sends emails with an email id specified in the email via templating. This email id is tied to information about who it was sent to and how it was sent which allows for further analytics as shown in the sent email logs below.

![image](https://github.com/user-attachments/assets/dc59f376-b426-4cd3-8c32-034b4efea491)

This email ID is included as part of the request to our phishing pages. On the user's first click/request to the website, the database table is populated with an entry if they have clicked the link. Should the user submit any form on the page, it will set the Boolean value of data submitted to true, which means we can identify those who may have submitted their username and password. An example of some of these received clicks is shown below.

![image](https://github.com/user-attachments/assets/ed2d619a-8903-47c6-8c70-0ec0b5c8a690)

From this data, we can gain some info on the browser and IP that clicked on it and eventually use it, along with joining queries to the database to combine it with recipient data for future analytics.

This application brings together our email templates, phishing web pages, and different email campaigns into a centralized database to collect data for analysis.

Additionally, this database has been configured to be automatically backed up to a GitHub repository every day. This ensures that if, for any reason, we lose access to our server, we will have a record of the majority of our collected data.

![image](https://github.com/user-attachments/assets/f5654081-800d-4449-a2db-ab280012127e)

# New Webpages


![image](https://github.com/user-attachments/assets/2d2b363a-882e-42d3-9852-47057aa5eab3)



