# Create an Internal Load Balancer

Overview
Google Cloud offers Internal Load Balancing for your TCP/UDP-based traffic. Internal Load Balancing enables you to run and scale your services behind a private load balancing IP address that is accessible only to your internal virtual machine instances.

In this lab you create two managed instance groups in the same region. Then, you configure and test an Internal Load Balancer with the instances groups as the backends, as shown in this network diagram:## 

![image](https://github.com/user-attachments/assets/472065b2-9a17-42b2-bf68-4dcf07f8d93e)

Objectives
In this lab you learn how to perform the following tasks:

* Create HTTP and health check firewall rules
* Configure two instance templates
* Create two managed instance groups
* Configure and test an internal load balancer

## Task 1. Configure HTTP and health check firewall rules

Configure firewall rules to allow HTTP traffic to the backends and TCP traffic from the Google Cloud health checker.

Explore the my-internal-app network
The network my-internal-app with subnet-a and subnet-b along with firewall rules for RDP, SSH, and ICMP traffic have been configured for you.

In the console, navigate to Navigation menu > VPC network > VPC networks.

Scroll down and notice the my-internal-app network with its subnets: subnet-a and subnet-b

Each Google Cloud project starts with the default network. In addition, the my-internal-app network has been created for you, as part of your network diagram.

You will create the managed instance groups in subnet-a and subnet-b. Both subnets are in the REGION region because an Internal Load Balancer is a regional service. The managed instance groups will be in different zones, making your service immune to zonal failures.

# Create the HTTP firewall rule
Create a firewall rule to allow HTTP traffic to the backends from the Load Balancer and the internet (to install Apache on the backends).

* . Still in VPC network, in the left pane click Firewall.

* . Notice the app-allow-icmp and app-allow-ssh-rdp firewall rules.

* . These firewall rules have been created for you.

* . Click Create Firewall Rule.

Set the following values, leave all other values at their defaults:
![image](https://github.com/user-attachments/assets/65b384eb-e8f8-4d13-96d0-071f9439eb3a)

Click Create.


## Task 2. Configure instance templates and create instance groups
A managed instance group uses an instance template to create a group of identical instances. Use these to create the backends of the Internal Load Balancer.

Configure the instance templates
An instance template is an API resource that you can use to create VM instances and managed instance groups. Instance templates define the machine type, boot disk image, subnet, labels, and other instance properties. Create an instance template for both subnets of the my-internal-app network.

In the Console, navigate to Navigation menu > Compute Engine > Instance templates.

* Click Create instance template.

* For Name, type instance-template-1.

* For Location, Select Global.

* For Series, select E2.

* Click Advanced options.

* Click Networking.

* For Network tags, **specify lb-backend**

