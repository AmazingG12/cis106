## Deliverable 2

### 1. What are the server hardware specifications (virtual machine settings)? 
<img src="q.1.png" alt="Images" width="800px; height: auto;">


### 2. What is the Debian Login Screen?
<img src="q2.login.png" alt="Images" width="800px; height: auto;">

### 3. What is the IP address of your Debian Server Virtual Machine? (type the command and show a screenshot of the commands output)

**Command:** `hostname-i`

<img src="q3.ipname.png" alt="Images" width="800px; height: auto;">

### 4. How do you work with the Firewall in Debian? 

**Command Name:** UFC (Uncomplicated Firewall)

* **Description:** UFW is a firewall management tool used in Debian that lets you easily manage those security rule. It allows users to permit or bock network connections to protect the server from unauthorized access.

* **Formula /Syntax** `sudo ufc + option + argument`

* **Examples1:**
  * How do you check if the Firewall is running?

    * By using the command 
`sudo ufw status`

*Description: This command check the current status of firewall. It displays whether the fire wal is active or inactive . You can use `sudo systemctl start ufw.service` to have it active* 

* **Example2:**
  * How do you disable the Firewall?
    * By using the command 
    `sudo ufw disable`

*Description: Turns off the firewall which when it is disable the UFW will no longer enforce its firewall rules.*

* **Example3:**
  * How do you add Apache to the Firewall?
    * By using the command 
`sudo ufw allow apache`

*Description:It allows Apache web server traffic through the firewall. Without this command the firewall blocks incoming web traffic.*

### 5. What different commands do we use to work with Apache?

**1. What is the command you use to check if Apache is running?**
* The command is: `sudo systemctl status apache2`
<img src="q5.1.png" alt="Images" width="800px; height: auto;">


**2.What is the command you use to stop Apache?**
* The command is: `sudo systemctl stop apache2`

<img src="q5.2.png" alt="Images" width="800px; height: auto;">

**3. What is the command you use to restart Apache?**

* The command is: `sudo systemctl restart apache2`
<img src="q5.3.png" alt="Images" width="800px; height: auto;">

**4. What is the command used to test Apache configuration?**

* The command is: `sudo apache2ctl configtest`
<img src="configconfig.png" alt="Images" width="800px; height: auto;">

**5. What is the command used to check the installed version of Apache?**

* The command is: `sudo apache2 -v`

<img src="q5.installedverisonapache.png" alt="Images" width="800px; height: auto;">

**6. What are some common configuration files for Apache?**

* The command is: `cat /etc/apache2/apache2.conf`
<img src="q5.6.png" alt="Images" width="800px; height: auto;">

**7. Where does Apache store logs?**

**Apache stores all of its log files in the `/var/log/apache2/ directory`**
*Apache log files are usually restricted to root permissions*
*  **Access Log-** *This log records requests made to the web server. It is empty because no one came to visit my server yet.*
`sudo tail -n 20 /var/log/apache2/access.log`
<img src="accesslogempty.png" alt="Images" width="800px; height: auto;">

* **List all log file currently in the folder**
`sudo ls -l /var/log/apache2/`

<img src="listalllogfiles.png" alt="Images" width="800px; height: auto;">

**8. What are some basic commands we can use to review logs?**

* **Grep Command-Searches the error log for lines containing the word "error."or you can type specific "word"**
`sudo grep "error" /var/log/apache2/error.log`
<img src="reviewcommands1.png" alt="Images" width="800px; height: auto;">

* **Print the entire file at once**
`sudo cat /var/log/apache2/error.log`
![errolog](reviewcommand2.png)