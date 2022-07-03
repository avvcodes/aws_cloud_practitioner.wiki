![image](https://user-images.githubusercontent.com/96523990/177029671-478686ab-6946-45f9-a22a-b24923955d07.png)
* default commands while starting ec2 instance (userdata option)
 * `#!/bin/bash`
*  `#use this your user data (script from top to bottom)`
*  `#install httpd (Linux 2 version)`
*  yum update -y
*  yum install -y httpd
*  systemctl start httpd
*  systemctl enable httpd
*  echo "`<h1>Hell avvcodes from $(hostname -f)</h1>`" > /var/www/html/index.html