# Launch an EC2 Instance and Improve Reliability

**Date learned:** August 23, 2026  
**Learning platform:** AWS Cloud Quest  
**Course:** Cloud First Steps

## Quest Overview

![AWS Cloud Quest EC2 assignment overview](../assets/aws/ec2-cloud-first-steps.png)

## Solution Request

The assignment was to move the island's stabilization system from on-premises infrastructure to AWS.

The system needed to run on two Amazon EC2 instances located in separate Availability Zones. This design improves reliability and availability because the system does not depend on only one instance or one location.

## Lab Objectives

- Launch an Amazon EC2 instance.
- Use a user data script to automate the instance setup.
- Display the instance details in a web browser.
- Understand how separate Availability Zones improve reliability.

## Amazon EC2

Amazon Elastic Compute Cloud, or Amazon EC2, provides virtual servers in the AWS Cloud. An EC2 virtual server is called an **instance**.

Instead of purchasing and maintaining a physical computer, I can launch an EC2 instance when I need computing resources. I can select its operating system, processing power, memory, storage, networking, and security settings.

### Simple analogy

EC2 is like renting a computer.

Buying a physical server is similar to buying a house. It requires a larger upfront investment, and I am responsible for maintaining it.

Launching an EC2 instance is more like renting a room. I select the type and size I need, use it for as long as necessary, and can change or stop it as my needs change.

## EC2 Instance Types

Instance types determine the hardware resources available to an EC2 instance. Different instance families are designed for different types of work.

### General purpose

Provides a balance of computing power, memory, and networking.

**Analogy:** A general-purpose laptop that can perform many everyday tasks.

### Compute optimized

Provides more processing power for compute-intensive applications.

**Analogy:** A powerful calculator designed to perform large numbers of calculations quickly.

### Memory optimized

Provides more memory for applications that need to process large amounts of data in memory.

**Analogy:** A large desk that lets someone keep many documents open and accessible at the same time.

### Storage optimized

Designed for applications that frequently read or write large amounts of data.

**Analogy:** A warehouse organized for quickly storing and retrieving many items.

### Accelerated computing

Uses hardware accelerators, such as GPUs, for specialized workloads.

**Analogy:** Hiring a specialist with equipment designed for one demanding type of job.

Each instance family includes different sizes. This allows computing resources to be adjusted to match the workload.

## AWS Regions and Availability Zones

An AWS Region is a geographic area where AWS operates infrastructure. A Region contains multiple isolated locations called Availability Zones.

### Simple analogy

A **Region** is like a city.

An **Availability Zone** is like a separate building within that city. Each building has independent systems, but the buildings are connected.

If an application runs in only one building and that building becomes unavailable, the application may stop working. Placing the application in two separate buildings reduces that risk.

In this assignment, the stabilization system used two EC2 instances in separate Availability Zones:

```text
AWS Region
├── Availability Zone A
│   └── EC2 instance 1
└── Availability Zone B
    └── EC2 instance 2
```

If one Availability Zone encounters a problem, the instance in the other Availability Zone can help keep the system available.

This approach reduces the risk of having a **single point of failure**.

## Amazon Machine Image

An Amazon Machine Image, or AMI, is a template used to launch an EC2 instance.

An AMI can contain:

- An operating system
- Software
- Configuration settings
- Information needed to create the instance's storage

Every EC2 instance requires an AMI.

### Simple analogy

An AMI is like a blueprint or a preconfigured computer image.

If I use the same blueprint multiple times, I can create multiple EC2 instances with consistent starting configurations.

## EC2 User Data

User data allows setup instructions or scripts to run automatically when an EC2 instance launches.

In the lab, a user data script was used to configure the instance and display instance information in a web browser.

### Simple analogy

User data is like leaving a setup checklist for a new computer.

Instead of manually installing and configuring everything after the computer starts, the computer follows the checklist automatically during startup.

A user data script may be used to:

- Install software
- Download application files
- Start a web server
- Create configuration files
- Display information on a webpage

## Virtual Private Cloud

A Virtual Private Cloud, or VPC, is a virtual network dedicated to resources in an AWS account.

A VPC exists within one AWS Region. It can contain multiple subnets, and each subnet belongs to one Availability Zone.

### Simple analogy

A VPC is like a private neighborhood.

The subnets are different streets within the neighborhood. An EC2 instance is like a house located on one of those streets.

```text
VPC
├── Subnet in Availability Zone A
│   └── EC2 instance 1
└── Subnet in Availability Zone B
    └── EC2 instance 2
```

## Security Groups

A security group acts as a virtual firewall for an EC2 instance. Its rules determine which network traffic is allowed to enter or leave the instance.

For a web server, a security-group rule may allow web traffic while preventing unnecessary access.

### Simple analogy

A security group is like a security guard at a building entrance.

The security guard has a list of permitted visitors and activities. Anything that is not allowed by the rules is turned away.

For example:

- Allow HTTP traffic so visitors can view a webpage.
- Allow HTTPS traffic for secure web access.
- Restrict administrative access to trusted sources.

## Key Pairs

Amazon EC2 uses public key cryptography to help secure instance login information.

A key pair consists of:

- A public key stored by AWS
- A private key kept by the user

### Simple analogy

The public key is like a lock placed on a door. The private key is the matching key that opens the lock.

The private key must be stored securely. Someone who obtains the private key may be able to access the associated instance if the instance's network and login settings permit it.

## Amazon EBS

Amazon Elastic Block Store, or Amazon EBS, provides block storage volumes for EC2 instances.

An EBS volume can hold:

- The operating system
- Applications
- Configuration files
- Application data

The root device volume contains the image used to start the instance. General Purpose SSD volume types, including `gp2` and `gp3`, provide a balance between price and performance.

### Simple analogy

An EC2 instance is like a computer, while an EBS volume is like its attached hard drive.

The EC2 instance performs the computing work. The EBS volume stores the files and data required by the instance.

EBS volumes are separate resources from EC2 instances. Whether a volume is preserved when an instance is terminated depends on the volume's **Delete on termination** setting. A root volume is commonly configured to be deleted by default when its instance is terminated, while additional data volumes can be configured differently.

## EC2 Instance States

A newly launched EC2 instance passes through different states.

```text
pending → running
```

- **Pending:** AWS is preparing and starting the instance.
- **Running:** The instance is ready to use.

Other possible states include:

- **Stopping**
- **Stopped**
- **Shutting-down**
- **Terminated**

Stopping an instance is different from terminating it. A stopped instance can normally be started again, while a terminated instance cannot be restarted.

## Domain Name System and Route 53

Computers communicate using IP addresses, but people usually prefer readable names such as `example.com`.

The Domain Name System, or DNS, translates a domain name into the corresponding IP address.

Amazon Route 53 is an AWS service that provides DNS management and helps route users to applications.

### Simple analogy

DNS works like a phone contact list.

A person selects a contact's name instead of memorizing the telephone number. Similarly, a user enters a domain name, and DNS finds the IP address needed to reach the application.

## How the Concepts Work Together

When an EC2 instance is launched:

1. A **Region** is selected.
2. A **VPC** provides the virtual network.
3. A **subnet** places the instance in a specific Availability Zone.
4. An **AMI** provides the starting operating system and configuration.
5. An **instance type** determines the available computing resources.
6. A **security group** controls allowed network traffic.
7. A **key pair** can help secure administrative login access.
8. An **EBS volume** provides storage.
9. A **user data script** can automate the initial setup.
10. **Route 53** can connect a readable domain name to the application.

## Why Two Availability Zones Improve Reliability

Running two EC2 instances in separate Availability Zones is more reliable than running everything on one instance in one Availability Zone.

```text
Less reliable:

Availability Zone A
└── EC2 instance
    └── Entire application depends on this instance


More reliable:

Availability Zone A          Availability Zone B
└── EC2 instance 1           └── EC2 instance 2
```

The second design provides redundancy. If one instance or Availability Zone becomes unavailable, another instance in a separate Availability Zone can continue supporting the system.

However, simply creating two instances does not automatically distribute users between them. A complete architecture may also require a service such as a load balancer to direct traffic to healthy instances.

## Support and Documentation

AWS provides documentation and support resources for planning, building, and troubleshooting cloud environments.

Resources introduced in the lesson included:

- AWS Documentation
- AWS Support plans
- AWS Prescriptive Guidance
- AWS Trusted Advisor

AWS Trusted Advisor checks supported AWS configurations and provides recommendations related to areas such as cost, performance, security, and service limits.

## Key Takeaways

- An EC2 instance is a virtual server running in AWS.
- An AMI is the template used to create an instance.
- The instance type determines the instance's computing resources.
- User data automates setup tasks when an instance launches.
- A VPC is a virtual network, and a subnet belongs to one Availability Zone.
- A security group controls allowed traffic for associated resources.
- EBS provides block storage for EC2 instances.
- DNS translates domain names into IP addresses.
- Route 53 provides DNS and routing capabilities.
- Deploying instances across separate Availability Zones improves reliability by reducing reliance on one location.

## Questions to Explore

- How does an Elastic Load Balancer distribute traffic between EC2 instances?
- How can an Auto Scaling group replace an unhealthy instance?
- What is the difference between stopping and terminating an EC2 instance?
- How should EC2 instance types be selected for different workloads?
- What is the difference between public and private subnets?
- When should an Elastic IP address be used?