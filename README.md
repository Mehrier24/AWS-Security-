AWS Web Application Security Project
Project By: Mehrier B. Touhid

Date: September 15, 2025

1. Project Objective
The goal of this project was to deploy a web application within the AWS cloud and implement a multi-layered security strategy using native AWS services. This demonstrates a practical understanding of deploying infrastructure, protecting it from common web threats, and establishing detective controls for monitoring and alerting on high-privilege account activity.

2. Phase 1: Infrastructure Deployment and Configuration
The initial phase involved setting up the core infrastructure, including the virtual server, networking rules, and a load balancer to manage traffic.

2.1. Web Application Deployment
An EC2 instance was launched to host the OWASP Juice Shop, an intentionally vulnerable web application ideal for security testing. The application was successfully deployed and made accessible on its designated port.


Evidence: The following screenshot confirms the Juice Shop application is running and accessible on the EC2 instance. *
![unnamed](https://github.com/user-attachments/assets/edecbdfc-3e77-48a6-858c-6a7ef2f9d846)

2.2. Network Firewall Configuration
An AWS Security Group (JuiceshopSG) was configured to act as a stateful firewall for the EC2 instance. The inbound rules were configured with security best practices in mind:

SSH (Port 22): Access is restricted to a specific IP address for secure administrative access.

HTTP (Port 80): Access is open to the public (0.0.0.0/0) to allow traffic to the Application Load Balancer.

Custom TCP (Port 3000): Access is restricted to the Security Group of the Application Load Balancer, ensuring that the application can only be reached through the load balancer and not directly.

Evidence: This screenshot details the inbound rules for the JuiceshopSG Security Group.
**<img width="1631" height="506" alt="scgrp" src="https://github.com/user-attachments/assets/c7333b32-afae-4b55-9448-e70fd0a3f248" />


2.3. Application Load Balancer (ALB) Setup
An Application Load Balancer (JuiceShopLB) was deployed to distribute incoming HTTP traffic. The ALB listens on port 80 and forwards requests to the EC2 instance on port 3000. This architecture enhances scalability and is a prerequisite for integrating the AWS Web Application Firewall.

Evidence: The screenshot below shows the active and configured JuiceShopLB.
**<img width="1773" height="710" alt="loadbl" src="https://github.com/user-attachments/assets/dc193de9-966c-4f53-87ea-36398b9ca67d" />


3. Phase 2: Threat Prevention with AWS WAF
With the infrastructure in place, the focus shifted to proactively protecting the web application from common exploits using the AWS Web Application Firewall (WAF).

3.1. WAF Web ACL Configuration
A Web Access Control List (ACL) named JuiceShopACL was created and associated with the JuiceShopLB. Several AWS Managed Rule Sets were applied to provide comprehensive, out-of-the-box protection against a wide range of threats:

Amazon IP Reputation List: Blocks requests from IP addresses with poor reputations (known bots, malware hosts).

Common Rule Set: Protects against common vulnerabilities like Cross-Site Scripting (XSS) and Local File Inclusion (LFI).

Anonymous IP List: Blocks requests from sources that obscure their identity, such as TOR nodes and certain VPNs.

SQL Rule Set: Specifically inspects for and blocks SQL Injection (SQLi) attack patterns.

Evidence: This screenshot shows the JuiceShopACL with its associated AWS Managed Rule Sets.
**<img width="1844" height="458" alt="acl" src="https://github.com/user-attachments/assets/b840206a-034c-471f-bbba-3fe7ba77f6ae" />



3.2. WAF Effectiveness Testing and Validation
To validate that the WAF was working correctly, a simulated SQL Injection attack was performed on the application's login page using the payload ' OR 1=1--. The WAF successfully identified the malicious pattern and blocked the request, returning a 403 Forbidden error instead of allowing the request to reach the application.

Evidence: The following screenshot captures the 403 Forbidden error, proving the WAF blocked the SQLi attempt.
**<img width="1904" height="794" alt="sqlattack" src="https://github.com/user-attachments/assets/abf8be51-935e-4a77-a60d-88b97ac6e80a" />


The WAF dashboard provided further confirmation, showing that out of 83 total requests within the time frame, 8 were successfully blocked.

Evidence: This analytics view from the WAF & Shield console confirms blocked requests.
**<img width="1841" height="479" alt="waf logs" src="https://github.com/user-attachments/assets/03592991-ca4f-4c3f-b8f9-9bf37707ab63" />



4. Phase 3: Detective Controls with Amazon CloudWatch
The final phase involved setting up a detective control to monitor for and alert on a critical security event: the use of the root user account.

4.1. Setup and Event Logging
All actions taken to configure the security infrastructure, including creating security groups, metric filters, and notification topics, were logged in AWS CloudTrail for audit and governance purposes.

Evidence: The screenshot shows the event history in CloudTrail, documenting the setup process.

**<img width="1855" height="578" alt="logs" src="https://github.com/user-attachments/assets/103ebcbc-4d7f-4e63-8cab-804c3d056784" />



4.2. CloudWatch Metric Filter Creation
A Metric Filter was created in CloudWatch to continuously scan CloudTrail logs. A specific filter pattern was defined to find any API call where the identity type is "Root," effectively isolating all root user activity.

Evidence: This screenshot shows the configuration of the metric filter and its specific pattern.
**<img width="1868" height="719" alt="cloud watchh" src="https://github.com/user-attachments/assets/ae0402aa-28ff-44c7-a6c7-28c1dfb678c5" />



4.3. CloudWatch Alarm Configuration
An alarm was configured based on the custom metric generated by the filter. The alarm is set to trigger if the sum of RootUserAPICalls is greater than or equal to 1 over a 5-minute period. Upon triggering, the alarm is configured to send a notification via an SNS topic (e.g., to an email address), ensuring that security personnel are immediately alerted to this high-privilege activity.

Evidence: The alarm conditions are detailed in the screenshot below.
**<img width="1843" height="765" alt="cloud watch" src="https://github.com/user-attachments/assets/ad70efb3-5901-4197-888d-2eaa19a51665" />




5. Project Conclusion
This project successfully demonstrated an end-to-end process for securing a web application in AWS. By layering preventative controls (Security Groups, WAF) with detective controls (CloudWatch Metric Filters and Alarms), a robust security posture was established that both protects the application from external threats and provides critical visibility into internal account activity.
