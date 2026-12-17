# Final Project Deliverable 2

## Question submission

### Question 1
* What are the server hardware specifications(virtual machine settings)? 
* ![deliverable1](deliverable1.png)

### Question 2 
* What is the Debian login screen?
* ![deliverable2](deliverable2.png)
### Question 3
* What is the IP address of your Debian Server Virtual Machine?
* ![deliverable3](deliverable3.png)

### Question 4 
* How do you work with the Firewall in Debian?
  * a. How do you check if the Firewall is running?
    * systemctl status ufw or sudo status ufw, both of these commands check for the status of ufw to make sure the Firewall is running. 
  * b. How do you disable the Firewall?
    * sudo ufw disable this allows to fully disable the firewall services on the system.
  * c. How do you add Apache to the Firewall?
    * With sudo ufw 'WWW Full' it will add Apache servers onto the firewall. 

### Question 5
* What different commands do we use to work with Apache?
  * a. What is the command you use to check if Apache is running?
    * Command: systemctl status apache2
    * ![deliverable4](deliverable4.png)

  * b. What is the command you use to stop Apache?
    * Command: sudo systemctl stop apache2
    * ![deliverable5](deliverable5.png)

  * c. What is the command you use to test Apache configuration?
    * Command: sudo apachectl configtest
    * ![deliverable7](deliverable7.png)

  * d. What is the command you use to restart Apache?
    * Command: sudo systemctl restart apache2
    * ![deliverable6](deliverable6.png)

  * e. What is the commands used to check the installed version of Apache?
    * Command: apache2 -v
    * ![deliverable8](deliverable8.png)

  * f. What are some common configuration files for Apache?
    * CommandL: Customlog log_file format [condition]
    * ![deliverable9](deliverable9.png)
  * g. Where does Apache store logs?
    * Apache store logs in two places , one in the access log and the other in the error log. 
      * Access log include information about client request.
      * Error logs include information about server and application issues. 
  * h. What are some basic commands we can use to review logs?
    * Command: sudo tail -20 /var/log/apache2/access.log
    * ![deliverable9](deliverable9.png)