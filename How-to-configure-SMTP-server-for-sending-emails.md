There are two ways to configure our server:
 1. If you want to use Standard Port
    * Use this method to connect to the SMTP server:
      `client.ConnectAsync(hostName, port, SecureSocketOptions.StartTls);`
      where port = 587
    * before connection write such code:
      `client.CheckCertificateRevocation = false;` <br>
    For testing, you can use a fake SMTP service - https://ethereal.email/ <br>
    Here you can "Create Ethereal Account" and get your email address and password. <br>
    Then set user secrets:<br>
       * Go to the IdentityServer directory<br>
       * Run this code: `dotnet user-secrets set "EmailConfiguration:From" "some text"` <br>
       * Run this code: `dotnet user-secrets set "EmailConfiguration:SmtpServer" "smtp.ethereal.email"`<br>
       * Run this code: `dotnet user-secrets set "EmailConfiguration:Username" "your email"`<br>
       * Run this code: `dotnet user-secrets set "EmailConfiguration:Password" "password by email"`<br>
    
 2. If you want to use an SSL port
    * Use this method to connect to the SMTP server:
      `client.ConnectAsync(hostName, port, SecureSocketOptions.SslOnConnect);`
      where port = 465
    * before connection write such code:
      `client.CheckCertificateRevocation = false;` <br>
    For testing, you can use, for example, Gmail.<br>
    You need to set user secrets: <br>
       * Go to the IdentityServer directory <br>
       * Run this code: `dotnet user-secrets set "EmailConfiguration:From" "some text"` <br>
       * Run this code: `dotnet user-secrets set "EmailConfiguration:SmtpServer" "smtp.gmail.com"`<br>
       * Run this code: `dotnet user-secrets set "EmailConfiguration:Username" "your email"`<br>
       * Run this code: `dotnet user-secrets set "EmailConfiguration:Password" "password by email"`<br>
    Also, you need to allow your Gmail account to send emails using external (less- secure applications). To enable this, go to https://myaccount.google.com/security and turn ON Less Secure App Access. <br>
    **Gmail allows you to send 2,000 emails per day using the Gmail SMTP Server for FREE.** <br>
    Set your email address and password to authenticate:<br>
    `client.AuthenticateAsync(UserName, Password);`

For send an email write such code:<br>
`var message = new Message(new string[] { "recipient mail" }, "Some header", "This is the content from our email.");`<br>
 `   _emailSender.SendEmailAsync(message);`
