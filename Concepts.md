
### Templates 

All messages can be created as templates. SMS templates for example can be text only. Email templates can be HTML templates. 
We will be using HBS as templating language. 


### Medium 

Mediums are means via which we correspond. Some examples are 

- SMS
- Email
- Push Notification

### Transports 

Different services that we use to send messages over a medium are transports for example 

- SMS
  - Way2Sms API
  - SMS Gateway
  - Amazon SNS
  - .... and other 3rd party services

- Email
  - SendGrid
  - Mailchimp
  - Amazon SES 
  - ... and other 3rd party services 

- Push Notifications
  - Firebase FCM 
  - OneSignal 

### Recipient

A recipient is someone who gets a correspondence. A recipient **has to be** a Coding Blocks oneauth user. 

We can send communication to single recipient or array of recipients. 

### Communication 

A communication is an email or a message or a push sent (or to be sent in future) to one or more recipients. 
A communication consists of the following 

- communication_id
- recipients - Array<Recipient>
- medium
- template (template_id) 
- timestamp
- status (sent, failed, pending etc) 
