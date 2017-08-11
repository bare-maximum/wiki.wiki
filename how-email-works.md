[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

1. sender composes message using the email client on their computer.
2. When user sends the message, email text and attachments are uploaded to **SMTP (Simple Mail Transfer Protocol) server** as outgoing mail.
3. All outgoing messages wait in the outgoing mail queue while the **SMTP server communicates with the DNS (Domain Name Server)** to **find out where the recipient’s email server is located**. 
4. If the SMTP server finds the recipient’s email server, it will transfer the message and attachments. If the recipient’s server can’t be found, the sender will get a **“Mail Failure”** notification in their inbox.
5. The next time the recipient clicks “Send & Receive,” their **email client will download all new messages from their own email server**. 

## Helpful Diagram
<img src="https://i2.wp.com/www.visiondesign.com/wp-content/uploads/2010/02/illustration-how-email-works.jpg?ssl=1" />



## See also
* DNS
* SMTP Server

