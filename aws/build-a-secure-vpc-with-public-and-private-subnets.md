# Build a Secure VPC with Public and Private Subnets

**Date learned:** August 26, 2026  
**Learning platform:** AWS Cloud Quest  
**Assignment:** Networking Concepts

![AWS Cloud Quest Networking Concepts](../assets/aws/networking-concepts-quest-overview.png)

## Assignment

The bank needed a network architecture that could securely control communication between its internal resources and the internet.

The solution used Amazon VPC networking components to:

- Make a web server accessible from the internet.
- Keep a database server isolated from direct internet access.
- Allow only the required communication between the web server and database.
- Control traffic using route tables, an internet gateway, and security groups.

## Learning Objectives

- Explore the main components of an Amazon VPC.
- Configure a route table associated with a subnet.
- Attach an internet gateway to a VPC.
- Route internet-bound traffic through the internet gateway.
- Configure security-group rules to control access.

## Architecture Overview

The architecture contained two main resources:

- A web server in a public subnet
- A database server in a private subnet

```text
Internet
   |
Internet gateway
   |
Public subnet
   |
Web server
HTTP: TCP port 80
   |
Database connection
TCP port 3306
   |
Private subnet
   |
Database server
```

The web server could receive internet traffic because it was in a public subnet and had a public IP address.

The database server was placed in a private subnet without a direct route to an internet gateway. Its security group permitted database traffic only from the web server's security group.

## Amazon VPC

Amazon Virtual Private Cloud, or Amazon VPC, is a logically isolated virtual network inside AWS.

A VPC allows me to control networking components such as:

- IP address ranges
- Subnets
- Route tables
- Internet connectivity
- Network gateways
- Security groups
- Network access control lists

A VPC belongs to one AWS Region, but it can span multiple Availability Zones within that Region.

### Simple analogy

A VPC is like a private property that belongs to an organization.

The organization decides:

- How the property is divided
- Where each building is located
- Which roads lead outside
- Which visitors can enter
- Which buildings can communicate with one another

AWS provides the underlying land and infrastructure, while the organization designs and controls the network built on it.

## IP Address Range and CIDR

When creating a VPC, an IP address range must be assigned using Classless Inter-Domain Routing, or CIDR, notation.

Example:

```text
10.0.0.0/16
```

The `/16` indicates how much of the address identifies the network. The remaining portion can be used to create smaller subnet ranges.

Another important CIDR value is:

```text
0.0.0.0/0
```

This represents all IPv4 addresses. In a route table, it is commonly used to represent traffic intended for destinations outside the VPC.

In a security rule, `0.0.0.0/0` means any IPv4 address can match the rule. It should only be used when access genuinely needs to be available from anywhere.

### Simple analogy

A CIDR block is like assigning a range of street addresses to a neighborhood.

The VPC receives the complete address range. Smaller groups of addresses are then assigned to different streets, which represent subnets.

## Subnets

A subnet is a smaller section of a VPC's IP address range.

Each subnet:

- Belongs to one VPC
- Resides entirely within one Availability Zone
- Has its own CIDR block
- Must be associated with a route table
- Can contain resources such as EC2 instances

Subnet CIDR blocks within the same VPC must not overlap.

### Simple analogy

If a VPC is a private property, subnets are separate areas within that property.

One area can be placed near the public entrance for resources that receive visitors. Another can be placed deeper inside for protected internal resources.

## Public Subnet

A public subnet has a route to an internet gateway.

A web server in a public subnet can communicate with the internet when the complete configuration supports it, including:

- An internet gateway attached to the VPC
- A route from the subnet to the internet gateway
- A public IPv4 address, Elastic IP address, or suitable IPv6 address
- Security rules that permit the required traffic
- Network ACL rules that do not block the traffic

A common IPv4 route looks like:

```text
Destination: 0.0.0.0/0
Target: Internet gateway
```

The route tells AWS to send internet-bound IPv4 traffic to the internet gateway.

### Important distinction

A resource does not become publicly accessible only because it is located in a subnet called `public`.

The subnet needs the appropriate route, and the resource needs an internet-routable address and rules permitting the traffic.

## Private Subnet

A private subnet does not have a direct route to an internet gateway.

The database server in the lab was placed in a private subnet because internet users did not need to connect to it directly.

The database could still communicate with authorized resources inside the VPC, such as the web server.

### Simple analogy

The public subnet is like a bank's customer lobby. Customers are allowed to enter the lobby through a controlled entrance.

The private subnet is like the secure records room. Visitors cannot enter the records room from the street. Only authorized employees or systems inside the bank can access it.

## Route Tables

A route table contains rules that determine where network traffic is directed.

Each route contains:

- A destination
- A target

For example:

```text
Destination: 10.0.0.0/16
Target: local
```

The local route allows resources inside the VPC to communicate using their private IP addresses, subject to applicable security controls.

A public subnet can also have:

```text
Destination: 0.0.0.0/0
Target: Internet gateway
```

### Simple analogy

A route table is like a road map containing directions.

One rule says that local addresses remain inside the VPC. Another can direct traffic intended for the internet toward the internet gateway.

Route tables determine **where traffic can go**, but they do not independently grant permission for the traffic. Security groups and network ACLs provide additional traffic controls.

## Internet Gateway

An internet gateway connects a VPC to the internet.

To provide IPv4 internet connectivity to an EC2 instance:

1. Attach an internet gateway to the VPC.
2. Associate the subnet with a route table containing a route to the gateway.
3. Give the instance a public IPv4 address or Elastic IP address.
4. Configure security groups to allow the required traffic.
5. Ensure network ACLs do not block the traffic.

### Simple analogy

An internet gateway is the guarded entrance connecting the private property to the public road.

The route table provides directions to the entrance. The public IP address gives the resource an address reachable through that entrance. Security rules decide which types of visitors are permitted.

## Security Groups

A security group acts as a virtual firewall for associated AWS resources, such as EC2 instances.

Security-group rules can control traffic based on:

- Protocol
- Port
- Source or destination
- Another security group

Security groups contain allow rules rather than separate deny rules. Traffic that is not allowed by a rule is blocked.

Security groups are also stateful. When permitted inbound traffic reaches a resource, the corresponding response traffic is automatically allowed.

## Web Server Security Group

The web server needed to receive HTTP traffic from the internet.

An example inbound rule is:

```text
Type: HTTP
Protocol: TCP
Port: 80
Source: 0.0.0.0/0
```

This permits HTTP traffic from any IPv4 address.

For a real application, encrypted HTTPS traffic on port 443 is generally preferred when sensitive information is transmitted.

### Simple analogy

The web server's security group is like a receptionist with an approved visitor list.

The rule says that visitors may use the public web-service entrance, represented by port 80. Other entrances remain unavailable unless separate rules allow them.

## Database Security Group

The database server needed to accept database connections on TCP port `3306`.

Instead of permitting port `3306` from the entire internet, the database security group can use the web server's security group as its source.

Example:

```text
Type: MySQL/Aurora
Protocol: TCP
Port: 3306
Source: Web server security group
```

This means resources associated with the web server security group can initiate the permitted database traffic. It does not expose the database port to every internet address.

### Simple analogy

The database has a restricted door.

The security rule does not say, "Anyone may enter." It says, "Only someone coming from the approved web-server group may use this specific door."

## Chaining Security Groups

Security groups can reference other security groups as traffic sources.

For example:

```text
Internet
   |
Web security group
Allows HTTP on port 80
   |
Web server
   |
Database security group
Allows MySQL on port 3306
from the web security group
   |
Database server
```

This approach provides more precise control than allowing access from a broad IP address range.

In a larger three-tier application, the traffic path might instead be:

```text
Internet → Web tier → Application tier → Database tier
```

Each tier can have a security group that permits traffic only from the tier immediately before it.

## Network ACLs

A network access control list, or network ACL, controls traffic at the subnet boundary.

A custom network ACL can contain both allow and deny rules. Its numbered rules are evaluated from the lowest rule number upward, and the first matching rule decides whether the traffic is permitted.

Network ACLs are stateless. Inbound and outbound traffic must be permitted separately.

## Security Groups vs. Network ACLs

### Security groups

- Operate at the associated resource or network-interface level.
- Contain allow rules.
- Are stateful.
- Automatically allow response traffic for a permitted connection.
- Evaluate all applicable rules together.

### Network ACLs

- Operate at the subnet boundary.
- Support allow and deny rules.
- Are stateless.
- Require appropriate inbound and outbound rules.
- Evaluate numbered rules in order and stop at the first match.

### Simple analogy

A network ACL is like security at the entrance to an entire neighborhood.

A security group is like security at the entrance to a specific building inside that neighborhood.

Traffic may need to pass both layers successfully.

## NAT Gateway

A NAT gateway allows resources in a private subnet to initiate IPv4 connections to the internet without accepting unsolicited inbound connections directly from the internet.

A common setup is:

```text
Private instance
      |
Private subnet route table
      |
NAT gateway in public subnet
      |
Internet gateway
      |
Internet
```

This can allow a private instance to retrieve software updates or contact an external service while remaining unreachable through direct inbound internet connections.

A public NAT gateway requires:

- Placement in a public subnet
- An Elastic IP address
- A route from the public subnet to an internet gateway
- A private-subnet route directing internet-bound IPv4 traffic to the NAT gateway

### Simple analogy

A NAT gateway is like an employee who leaves a secure office to collect supplies.

The employee can go outside and return with the requested supplies, but an unknown person outside cannot use that trip to walk directly into the secure office.

## IPv6 Internet Connectivity

A NAT gateway is used for IPv4 translation and does not provide the equivalent NAT behavior for IPv6.

For outbound-only IPv6 connectivity, a private subnet can use an egress-only internet gateway. This allows resources to initiate IPv6 communication while preventing the internet from initiating new connections through that gateway.

## How the Components Work Together

For the public web server:

1. The VPC provides the virtual network.
2. The public subnet provides an IP address range in one Availability Zone.
3. The route table sends internet-bound traffic to the internet gateway.
4. The web server has a public IP address.
5. Its security group permits HTTP traffic on port 80.
6. The applicable network ACL must not block the traffic.

For the private database server:

1. The database is placed in a private subnet.
2. The private subnet has no direct route to an internet gateway.
3. The database does not need a public IP address.
4. Its security group permits port `3306` only from the approved web-server security group.
5. Other inbound database access remains blocked unless separately allowed.

## Key Takeaways

- A VPC is an isolated virtual network within an AWS account.
- A VPC spans a Region, while each subnet belongs to one Availability Zone.
- CIDR blocks define the IP address ranges available to VPCs and subnets.
- A route table determines where traffic is directed.
- A public subnet has a route to an internet gateway.
- A public route alone does not make every resource publicly reachable.
- Internet connectivity also depends on public addressing and applicable security controls.
- A private subnet has no direct route to an internet gateway.
- Security groups are stateful firewalls associated with resources.
- Network ACLs are stateless controls applied at subnet boundaries.
- Referencing another security group can restrict access to an approved resource tier.
- A NAT gateway can provide outbound IPv4 internet access for private resources.
- The database should accept only the traffic required by the application.

## Questions to Explore

- What is the difference between a route table and a security group?
- How are usable IP addresses calculated from a CIDR block?
- When should a custom network ACL be used?
- How does a NAT gateway differ from an internet gateway?
- Why does a NAT gateway need to reside in a public subnet?
- How would this architecture be deployed across multiple Availability Zones?
- How would a load balancer affect the public web tier?
- When should HTTPS on port 443 replace HTTP on port 80?