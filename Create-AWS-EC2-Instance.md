
## **About EC2(Elastic Compute Cloud)**

Amazon Elastic Compute Cloud (Amazon EC2) provides scalable computing capacity in the Amazon Web Services (AWS) cloud. Using Amazon EC2 eliminates your need to invest in hardware up front, so you can develop and deploy applications faster. You can use Amazon EC2 to launch as many or as few virtual servers as you need, configure security and networking, and manage storage. Amazon EC2 enables you to scale up or down to handle changes in requirements or spikes in popularity, reducing your need to forecast traffic.

## **Features of EC2**

1.	Virtual computing environments, known as instances

2.	Secure login information for your instances using key pairs

3.	Storage volumes for temporary data that's deleted when you stop or terminate your instance, known as instance 
        store volumes

4.	Persistent storage volumes for your data using Amazon Elastic Block Store (Amazon EBS), known as Amazon EBS 
        volumes

5.	Static IPv4 addresses for dynamic cloud computing, known as Elastic IP addresses

6.	Various configurations of CPU, memory, storage, and networking capacity for your instances, known as instance 
        types




## **Practical**

**Step1**-Create EC2 Instance

* Login to the AWS account.

* Click on services you will get following window.

<kbd>![ec2-1](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-1.jpg)</kbd>
        
* Click on EC2 from Compute services.

<kbd>![ec2-2](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-2.jpg)</kbd>
    	    
* Now launch your new Instance. Click on “Launch Instance”.

<kbd>![ec2-3](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-3.jpg)</kbd>
 
* Select your amazon machine image as per your requirement. It will give you following window.

<kbd>![ec2-4](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-4.jpg)</kbd>

 
* Select the instance type as per requirement.(t2.nano and t2.micro instances are comes under free to tier.) Click on “Next” for further configuration.

* It will give you following window.

<kbd>![ec2-5](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-5.jpg)</kbd>

* You can choose number of instances, VPC where you want launch your instance, Subnet. Also make “Auto-assign Public IP: 
  Enable”. Click on “Next” to add storage.

<kbd>![ec2-6](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-6.jpg)</kbd>

* You can add new storage to your instance by clicking on “Add New Volume”. 

* Click on “Next” to tag your instance.

<kbd>![ec2-7](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-7.jpg)</kbd>

 
* Click on “add tag” to tag your instance. Now click on “Next” to configure security group as follow.

<kbd>![ec2-8](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-8.jpg)</kbd>

 
* Create your new security or select existing security group. You can also add different rule to your security group. Click on “Review and Launch” to launch your instance.

* It will ask to review your instance as follow

<kbd>![ec2-9](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-9.jpg)</kbd>

 
* Click on “Launch”

<kbd>![ec2-10](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-10.jpg)</kbd>


* Create your new key pair and download it. Click on “Launch Instance”

**NOTE: Download the key pair which you created, because if you want to login from SSH then you will need that key. If you lost that key then you have to create new key.**

* You will get the following window.

<kbd>![ec2-11](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-11.jpg)</kbd>

* Click on “View Instance”. Now your instance is ready.

<kbd>![ec2-12](https://github.com/N-CP/AWS-PPTs/blob/master/ec2/ec2-12.jpg)</kbd>



**Step2-** Create volume for ec2 instance

Amazon Elastic Block Store (Amazon EBS) provides persistent block storage volumes for use with Amazon EC2 instances in the AWS Cloud. Each Amazon EBS volume is automatically replicated within its Availability Zone to protect you from component failure, offering high availability and durability.

* [AWS volume for ec2 instance](https://github.com/N-CP/AWS-PPTs/wiki/Create-Volume-for-EC2-Instance)

**Step3**- Create Snapshots

When a snapshot is created from a volume with an AWS Marketplace product code, the product code is propagated to the snapshot. You can take a snapshot of an attached volume that is in use. However, snapshots only capture data that has been written to your Amazon EBS volume at the time the snapshot command is issued.

* [AWS Snapshot](https://github.com/N-CP/AWS-PPTs/wiki/Create-AWS-Snapshot)


**Step4 **– Create Security group

[security Group](https://github.com/N-CP/AWS-PPTs/wiki/AWS-Security-Group)

**Step5** – Create Load Balancer

Elastic Load Balancing distributes incoming application traffic across multiple EC2 instances, in multiple Availability Zones. This increases the fault tolerance of your applications. The load balancer serves as a single point of contact for clients, which increases the availability of your application. You can add and remove instances from your load balancer as your needs change, without disrupting the overall flow of requests to your application.  

[AWS Load Balancer](https://github.com/N-CP/AWS-PPTs/wiki/AWS-Load-Balancer)