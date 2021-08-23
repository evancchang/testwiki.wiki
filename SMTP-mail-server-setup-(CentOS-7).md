
### [Setup relay] our mail server IP = 10.245.28.206
**/etc/postfix/main.cf**

```
#relayhost = [an.ip.add.ress]
relayhost = [smtpinternal.lenovo.com]:25
	
smtp_use_tls = yes
smtp_always_send_ehlo = yes
	
inet_interfaces = all
	
#mydestination = // comment out all mydestination
relay_domains = $mydestination
```

# systemctl stop postfix
# systemctl start postfix

### SMTP test command
```
$ telnet localhost smtp
> HELO test.com
> mail from:sender@test.com
> rcpt to: recv@test.com
> data
```
