# Connect Isolated Networks Using VPC Peering

**Date learned:** [DATE]  
**Learning platform:** AWS Cloud Quest  
**Assignment:** Connecting VPCs

## Assignment

The Marketing, Finance, and Development departments needed separate network environments while still allowing approved communication between their resources.

The Finance VPC hosted a Financial Services server required by resources in the Marketing and Developer VPCs.

The solution used two VPC peering connections:

- Marketing VPC ↔ Finance VPC
- Developer VPC ↔ Finance VPC

Marketing and Developer did not need to communicate directly, so no peering connection was created between them.

## Learning Objectives

- Create a VPC peering connection for each required VPC pair.
- Accept each VPC peering request.
- Add routes for traffic between the peered VPCs.
- Confirm that security controls permit the required communication.
- Understand the limitations of VPC peering.

## Architecture Overview

```text
Marketing VPC
      |
      | VPC peering connection
      |
Finance VPC
      |
      | VPC peering connection
      |
Developer VPC
```

This diagram does not mean that Marketing can communicate with Developer through Finance.

The two connections are separate:

```text
Marketing VPC  ←→  Finance VPC
Developer VPC  ←→  Finance VPC
```

Because VPC peering is non-transitive:

```text
Marketing VPC  ✕  Developer VPC
```

If Marketing and Developer later need direct communication, they would need their own connection or a different networking architecture.

## Amazon VPC

Amazon Virtual Private Cloud, or Amazon VPC, is a logically isolated virtual network in AWS.

A VPC allows control over networking components such as:

- IP address ranges
- Subnets
- Route tables
- Network gateways
- Security groups
- Network access control lists

Resources launched in one VPC are isolated from resources in another VPC by default.

### Simple analogy

A VPC is like a private office building.

The Marketing, Finance, and Development departments each have their own building. Every building has its own rooms, internal addresses, security rules, and entrances.

Although all three buildings belong to the same organization, they are not automatically connected.

## What Is VPC Peering?

A VPC peering connection is a private network connection between two VPCs.

It enables resources in the two VPCs to communicate using private IP addresses as if the resources were part of connected private networks.

Peering traffic travels through the AWS network rather than requiring communication through the public internet.

### Simple analogy

VPC peering is like constructing a private bridge between two office buildings.

Employees can cross the bridge without going onto a public road. However, building the bridge alone is not enough. Each building must also provide directions to the bridge and allow authorized people to use it.

In AWS:

- The peering connection is the private bridge.
- Route tables provide the directions.
- Security groups and network ACLs control which traffic may pass.

## Requester and Accepter VPCs

Creating a VPC peering connection involves two sides:

- **Requester VPC:** Initiates the peering request.
- **Accepter VPC:** Receives and accepts the request.

The connection does not become active until the request is accepted.

### Simple analogy

One department proposes building a private bridge. The other department must approve the proposal before the bridge can be used.

When VPCs belong to different AWS accounts, the account owners must coordinate the request and acceptance process.

## Non-Overlapping CIDR Blocks

Peered VPCs must not have overlapping IPv4 CIDR blocks.

Invalid example:

```text
Marketing VPC: 192.168.0.0/28
Finance VPC:   192.168.0.0/28
```

Both VPCs use the same address range, so AWS would not know which network should receive traffic for an address in that range.

A valid design uses distinct ranges:

```text
Marketing VPC:   10.10.0.0/16
Finance VPC:     10.20.0.0/16
Developer VPC:   10.30.0.0/16
```

### Simple analogy

Imagine two office buildings using exactly the same room numbers and the same building address.

If a package is labeled for Room 120 at that address, the delivery service cannot determine which building should receive it.

Unique CIDR blocks give every network a distinct address range.

## Subnets and EC2 Instances

A subnet is a range of IP addresses within a VPC.

Each subnet:

- Belongs to one VPC
- Resides in one Availability Zone
- Uses part of the VPC CIDR block
- Can contain resources such as EC2 instances
- Is associated with a route table

The Marketing and Developer EC2 instances reside in subnets within their corresponding VPCs. The Financial Services server resides in a subnet within the Finance VPC.

## Route Tables

A route table contains rules that determine where network traffic is sent.

Each route includes:

- A destination
- A target

For VPC peering, the destination is the other VPC's CIDR block, while the target is the VPC peering connection.

### Marketing-to-Finance route

The Marketing subnet's route table needs a route similar to:

```text
Destination: Finance VPC CIDR
Target: Marketing-Finance peering connection
```

### Finance-to-Marketing route

The Finance subnet's route table needs a return route:

```text
Destination: Marketing VPC CIDR
Target: Marketing-Finance peering connection
```

Both routes are required for successful two-way communication.

### Simple analogy

A bridge may connect two buildings, but the people inside each building still need signs showing how to reach it.

If only Marketing has directions to Finance, Finance may not have a valid route for returning traffic. Route tables on both sides provide directions for the complete journey.

## Developer-to-Finance Routing

The Developer and Finance VPCs need a separate peering connection and separate routes.

### Developer route table

```text
Destination: Finance VPC CIDR
Target: Developer-Finance peering connection
```

### Finance route table

```text
Destination: Developer VPC CIDR
Target: Developer-Finance peering connection
```

The Finance VPC therefore has routes for both departmental networks:

```text
Finance route table
├── Marketing VPC CIDR → Marketing-Finance peering
└── Developer VPC CIDR → Developer-Finance peering
```

## Why Routing Must Be Configured on Both Sides

Creating and accepting a peering connection does not automatically update every required subnet route table.

The appropriate route tables must explicitly direct traffic to the peering connection.

Communication requires:

1. An active VPC peering connection.
2. A route from the source subnet to the destination VPC.
3. A return route from the destination subnet to the source VPC.
4. Security groups that permit the required traffic.
5. Network ACLs that do not block the traffic.
6. A service listening on the expected protocol and port.

If any one of these is missing, communication may fail.

## Security Groups

A security group acts as a stateful virtual firewall for associated resources.

Even when the peering connection and routes are correctly configured, a destination resource's security group must permit the required inbound traffic.

A rule may specify:

- Protocol
- Port or port range
- Source CIDR block
- An eligible security-group reference, depending on the peering configuration

Example:

```text
Protocol: TCP
Port: 443
Source: Marketing VPC CIDR
```

This rule allows HTTPS traffic from the specified Marketing network range.

### Simple analogy

The private bridge and road signs can bring a visitor to the Finance building, but the security guard at the door still decides whether the visitor may enter.

VPC peering provides connectivity. It does not automatically grant access to every resource or port.

## Network ACLs

A network access control list, or network ACL, controls traffic at the subnet boundary.

Network ACLs are stateless, which means the appropriate inbound and outbound traffic must both be permitted.

Traffic between peered VPCs can therefore be affected by:

- The source resource's security group
- The source subnet's network ACL
- Route tables
- The VPC peering connection
- The destination subnet's network ACL
- The destination resource's security group

## VPC Peering Is Non-Transitive

VPC peering does not support transitive routing.

In this architecture:

```text
Marketing ←→ Finance
Finance   ←→ Developer
```

Marketing cannot use the Finance VPC as a pathway to reach Developer:

```text
Marketing → Finance → Developer
```

That path is not permitted simply because both VPCs are peered with Finance.

### Simple analogy

Marketing has permission to enter the Finance building, and Developer also has permission to enter the Finance building.

This does not mean Marketing automatically has permission to enter the Developer building through Finance.

Every required pair needs an appropriate direct connection or another supported network-routing solution.

## Why Marketing and Developer Are Not Directly Peered

The lab did not create a connection between Marketing and Developer because the two departments did not require direct communication.

Avoiding unnecessary connections supports network segmentation.

Benefits include:

- A smaller communication surface
- Fewer routes to manage
- Clearer access boundaries
- Less unnecessary connectivity
- Easier troubleshooting

A network should provide the connectivity required by the application without automatically connecting every environment to every other environment.

## Full-Mesh Peering

If three VPCs all require direct communication with one another, each pair requires its own peering connection.

```text
Marketing ←→ Finance
Marketing ←→ Developer
Finance   ←→ Developer
```

For three VPCs, this produces three connections.

As the number of VPCs grows, the number of point-to-point peering connections and routes can become difficult to manage.

For larger network environments, a centralized service such as AWS Transit Gateway may be more suitable.

### Simple analogy

VPC peering is like constructing a direct road between every pair of offices.

This is manageable with a few offices. With dozens of offices, building and maintaining a separate road for every pair becomes complicated. A central transportation hub may be easier to manage.

## Same-Region and Inter-Region Peering

VPC peering can connect supported VPCs:

- In the same AWS account
- In different AWS accounts
- In the same Region
- In different Regions

Cross-account and cross-Region connections require appropriate ownership, acceptance, route, security, and service configurations.

Inter-Region peering can also introduce additional considerations such as:

- Latency
- Data-transfer pricing
- Regional service requirements
- Compliance and data-residency requirements

## VPC Peering Does Not Share Every Network Resource

A peered VPC cannot automatically use another VPC's network resources as though the resources belonged to the local VPC.

VPC peering is intended to provide private connectivity between the specified VPC networks. It is not a general-purpose transit mechanism.

For example, a VPC cannot use another peered VPC merely as an indirect route to a third VPC.

The architecture should therefore be designed around the exact communication paths required.

## Connecting to EC2 Instances

The lab also introduced multiple ways to connect to an EC2 instance:

- EC2 Instance Connect
- AWS Systems Manager Session Manager
- SSH client
- EC2 Serial Console

The appropriate option depends on factors such as:

- Operating system
- Network accessibility
- IAM permissions
- Systems Manager configuration
- Security requirements
- Troubleshooting needs

Session Manager can provide managed shell access without requiring an inbound SSH port or direct SSH key management, provided the instance and permissions are configured correctly.

These access methods are separate from VPC peering. Peering provides network reachability between VPCs, while the instance access method controls how an administrator opens and manages a session.

## Basic Peering Process

The complete workflow is:

1. Identify the VPCs that need direct communication.
2. Verify that their CIDR blocks do not overlap.
3. Create a VPC peering request.
4. Accept the peering request.
5. Add a route in the requester VPC's relevant route table.
6. Add a return route in the accepter VPC's relevant route table.
7. Configure security groups for the required protocols and ports.
8. Confirm that network ACLs permit the traffic.
9. Test communication between the resources.
10. Repeat the process for each additional VPC pair that requires direct communication.

## Troubleshooting Checklist

If resources cannot communicate through a peering connection, check:

### Peering connection

- Is the connection in the active state?
- Was the request accepted?
- Are the correct VPC IDs connected?

### Address ranges

- Are the VPC CIDR blocks non-overlapping?
- Does the destination route use the correct CIDR block?

### Route tables

- Does the source subnet have a route to the destination VPC?
- Does the destination subnet have a return route?
- Do both routes target the correct peering connection?

### Security controls

- Does the destination security group allow the required protocol and port?
- Is the source correctly specified?
- Do the network ACLs allow both directions of traffic?

### Destination service

- Is the destination instance running?
- Is the application listening on the expected port?
- Is the operating-system firewall permitting the traffic?

### Network design

- Is the attempted route transitive?
- Are the resources actually in the subnets associated with the updated route tables?

## How the Architecture Works

The Marketing EC2 instance accesses the Financial Services server through the Marketing-Finance peering connection.

```text
Marketing EC2 instance
        |
Marketing subnet route table
        |
Marketing-Finance peering connection
        |
Finance subnet route table
        |
Financial Services server
```

The Developer EC2 instance uses a separate connection:

```text
Developer EC2 instance
        |
Developer subnet route table
        |
Developer-Finance peering connection
        |
Finance subnet route table
        |
Financial Services server
```

Marketing and Developer remain isolated from each other because no direct connection or alternative routing service exists between them.

## Key Takeaways

- VPCs are isolated from one another by default.
- VPC peering provides private IP connectivity between two VPCs.
- A peering request must be accepted before the connection becomes active.
- Peered VPCs must not have overlapping CIDR blocks.
- A route must be added on both sides of the peering connection.
- Security groups and network ACLs continue to control traffic.
- Peering provides reachability but does not automatically authorize every connection.
- VPC peering is non-transitive.
- Marketing cannot reach Developer through Finance.
- Each VPC pair that requires direct communication needs its own peering connection or another suitable routing architecture.
- Avoiding unnecessary connections supports network segmentation.
- Larger multi-VPC environments may benefit from centralized connectivity such as AWS Transit Gateway.

## Questions to Explore

- When should AWS Transit Gateway be used instead of VPC peering?
- How does inter-Region VPC peering affect latency and cost?
- Can security groups reference other security groups across a peering connection?
- How can VPC Flow Logs help troubleshoot peering traffic?
- What happens when a route table contains multiple matching routes?
- How should CIDR blocks be planned to prevent overlap as an organization grows?
- How does AWS PrivateLink differ from VPC peering?
- When is a site-to-site VPN more appropriate than VPC peering?