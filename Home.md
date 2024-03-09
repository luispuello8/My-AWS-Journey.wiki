Created My First EC2 Instance and I am super excited. 
OS: Linux2
EBS:30GB
CPU:1
Key Pair Enabled 
3.147.103.97 - Public IPv4: 3.147.103.97

User Data:
#!/bin/bash
# Use this for your user data (script from top to bottom)
# install httpd (Linux 2 version)
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html

Script Explained:
#!/bin/bash: This line tells the computer that the script should be run using Bash, which is a type of program that can run commands in Linux.

# Use this for your user data (script from top to bottom): This is a comment, not a command. Comments start with # and are just notes for humans to read. They don't do anything on the computer.

yum update -y: This command updates the list of available software and upgrades the software to the latest versions. yum is a tool that helps you install and manage software on Linux. The -y option automatically says "yes" to any prompts that come up.

yum install -y httpd: This command installs a program called httpd, which is a web server software. The -y option is used again to automatically say "yes" to prompts.

systemctl start httpd: This command starts the httpd service you just installed, basically turning on the web server.

systemctl enable httpd: This makes sure the httpd service will start automatically whenever the computer starts up, so you don't have to start it manually every time.

echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html: This command creates a simple webpage. It puts the words "Hello World from [your computer's full hostname]" inside a big header on the page. echo is a command that repeats whatever you tell it to, and > directs that output to a file. In this case, it's creating or overwriting a file at /var/www/html/index.html with the "Hello World" message.

After this script runs, if you go to the computer's web address in a web browser, you should see a webpage that says "Hello World" followed by the computer's name.

Output:
![image](https://github.com/luispuello8/My-AWS-Journey/assets/49883059/48426b65-8f90-4761-aeac-95dbdb4c1dcb)

Improvement: I want Secure the page, and add more to this


