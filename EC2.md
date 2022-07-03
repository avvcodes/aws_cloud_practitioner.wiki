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
![image](https://user-images.githubusercontent.com/96523990/177040024-25307c5d-d805-4491-aaf2-0c332d6eb51a.png)
![image](https://user-images.githubusercontent.com/96523990/177040540-d43400c9-45b1-473c-9926-47a11b644850.png)
### EC2 instance connect , you can use this to connect to ec2
![image](https://user-images.githubusercontent.com/96523990/177041628-ccfe9df3-89ae-4c0b-b315-98ac8b73fb7a.png)
![image](https://user-images.githubusercontent.com/96523990/177041687-7cb5f89f-8ab2-4390-b90f-c74aa751ccbb.png)
![image](https://user-images.githubusercontent.com/96523990/177041799-3d5dab3d-048f-4208-8ef5-4745cfeab270.png)
![image](https://user-images.githubusercontent.com/96523990/177041898-908afe01-1863-4b7f-8150-b4113012c8d5.png)
![image](https://user-images.githubusercontent.com/96523990/177041940-af4a20af-3e3e-49d0-948c-0dee52f7b10f.png)


