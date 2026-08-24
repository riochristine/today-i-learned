# Scale an EC2 Instance to Improve Performance

**Date learned:** August 24, 2026  
**Learning platform:** AWS Cloud Quest

## Quest Overview

![AWS Cloud Quest Scale EC2 Instance](../assets/aws/scale-ec2-instance-overview.png)

The application needed more computing resources to improve its performance. The solution was to scale up the Amazon EC2 instance by selecting a larger instance type.

For example, an instance could be resized to an instance type such as `m4.large`, depending on the application requirements and the options provided by the lab.

## Lab Goals

- Filter and identify EC2 instance types based on workload requirements.
- Connect to an EC2 instance using Session Manager.
- View the instance's metadata.
- Start and stop an EC2 instance from the Amazon EC2 console.
- Change the instance to a larger instance type.

## Scaling an EC2 Instance

Amazon EC2 offers different instance families and sizes. Each option provides a different combination of resources, including:

- Virtual CPUs
- Memory
- Storage capabilities
- Network performance

An instance can be scaled vertically by changing its instance type.

### Simple analogy

An EC2 instance is like a computer assigned to run an application.

If the computer does not have enough processing power or memory, the application may run slowly. Scaling up is like replacing that computer with a more powerful model that has a faster processor and more memory.

```text
Smaller instance → fewer resources
Larger instance  → more resources
```

Scaling up can improve performance, but a larger instance usually costs more. The instance type should therefore match the actual needs of the workload.

## Instance Families

EC2 instance families are designed for different computing needs.

### General purpose

Balances computing power, memory, and networking.

**Analogy:** An everyday laptop that handles a mixture of common tasks.

### Compute optimized

Provides more processing power for compute-heavy workloads.

**Analogy:** A powerful calculator that processes complex calculations quickly.

### Memory optimized

Provides more memory for applications that keep large amounts of data readily available.

**Analogy:** A large desk that can hold many open documents at the same time.

### Storage optimized

Designed for workloads that frequently read and write large amounts of data.

**Analogy:** A warehouse designed to store and retrieve items quickly.

### Accelerated computing

Uses specialized hardware, such as GPUs, for demanding workloads.

**Analogy:** A specialist using purpose-built equipment instead of general tools.

Each family offers multiple sizes, allowing resources to be matched to the workload.

## Connecting with Session Manager

Session Manager is a capability of AWS Systems Manager that provides browser-based or command-line access to managed instances.

It can provide access without requiring:

- Open inbound SSH ports
- A bastion host
- Direct management of SSH key pairs

### Simple analogy

Traditional SSH access is like entering a building through a locked outside door with a physical key.

Session Manager is more like entering through a managed reception desk. Access is checked through AWS permissions, and an outside SSH entrance does not need to be left open.

Session Manager can therefore simplify secure instance management when the required AWS Systems Manager configuration and permissions are in place.

## Connecting with SSH

SSH is a traditional method for securely connecting to a Linux server from a local terminal.

SSH access generally requires:

- An SSH client
- A key pair
- A security-group rule permitting SSH traffic
- Network connectivity to the instance
- Secure storage and distribution of the private key

### Simple analogy

An SSH key pair works like a lock and its matching key.

The public key is placed on the server, while the private key remains with the authorized user. Anyone responsible for the private key must keep it secure.

SSH provides direct access, but its keys and network rules must be managed carefully.

## EC2 Instance Connect

EC2 Instance Connect provides another way to connect to supported Linux instances. It uses AWS Identity and Access Management policies and principals to control who can initiate a connection.

### Simple analogy

Instead of permanently handing someone a physical key, EC2 Instance Connect checks the person's current AWS identity and permissions before allowing access.

This reduces the need to manually distribute long-lived SSH keys. The instance must still meet the relevant network and configuration requirements for the selected connection method.

## Comparing the Connection Methods

### Session Manager

- Uses AWS Systems Manager.
- Can avoid opening inbound SSH ports.
- Does not require direct SSH key management.
- Requires the instance and its permissions to be configured for Systems Manager.

### Traditional SSH

- Uses terminal software on the local computer.
- Requires SSH key-pair management.
- Usually requires permitted inbound network access to the instance.
- Provides a familiar connection method for Linux administrators.

### EC2 Instance Connect

- Uses IAM permissions to control connection access.
- Reduces manual distribution of long-lived SSH keys.
- Requires a supported operating system and appropriate configuration.
- May still require suitable network access, depending on how the connection is established.

## Instance Metadata

Instance metadata provides information about the EC2 instance from the instance itself.

Metadata can include details such as:

- Instance ID
- Instance type
- Availability Zone
- Network information
- Security-related details

In the lab, user-data commands and the instance metadata service made selected instance details viewable through a web browser.

### Simple analogy

Instance metadata is like the information label attached to a computer.

The label answers questions such as:

- Which computer is this?
- What model is it?
- Where is it running?
- What network information does it have?

Applications and scripts can use metadata to learn about the environment in which they are running.

Metadata access should be configured securely because some metadata may be sensitive.

## AWS CLI Commands

After connecting to an instance, commands can be entered through the terminal.

Two broad types of commands may be used:

- **Linux commands** manage or inspect the operating system.
- **AWS CLI commands** interact with supported AWS services and resources.

### Simple analogy

The AWS Management Console is a graphical control panel with menus and buttons.

The AWS CLI is a text-based control panel. Instead of clicking buttons, instructions are typed as commands.

## Starting and Stopping an Instance

The **Instance state** menu in the EC2 console provides actions such as starting and stopping an instance.

### Stopping an instance

Stopping an EBS-backed instance shuts down its computing capacity without permanently deleting the instance.

While it is stopped:

- The instance does not perform computing work.
- Attached EBS volumes can continue storing data.
- Charges can still apply to resources such as EBS volumes.
- Some instance-related values, such as an automatically assigned public IPv4 address, may change after the next start.

### Starting an instance

Starting the instance makes computing capacity available again. The instance moves through its startup process before returning to the running state.

### Simple analogy

Stopping an instance is like turning off a computer without throwing away its storage drive.

The computer is not running, but the files on its retained storage can remain available for the next startup.

## Changing the Instance Type

An EBS-backed EC2 instance normally needs to be stopped before its instance type can be changed.

The basic process is:

1. Review the workload's CPU, memory, storage, and networking needs.
2. Identify a suitable instance family and size.
3. Stop the EC2 instance.
4. Change the instance type.
5. Start the instance again.
6. Confirm that the instance and application operate correctly.
7. Evaluate whether performance improved.

```text
Running instance
       ↓
Stop the instance
       ↓
Select a larger instance type
       ↓
Start the instance
       ↓
Test the application
```

The application is unavailable while the instance is stopped and restarted unless the architecture includes other resources that continue serving users.

The startup time may also depend on operating-system services and application startup scripts.

## Vertical Scaling vs. Horizontal Scaling

Changing an EC2 instance to a larger type is called **vertical scaling**, or scaling up.

```text
Before: One smaller instance
After:  One larger instance
```

Another approach is **horizontal scaling**, which adds more instances instead of making one instance larger.

```text
Before: One instance
After:  Multiple instances
```

### Simple analogy

Vertical scaling is like replacing a small delivery truck with a larger truck.

Horizontal scaling is like adding more delivery trucks.

This lab focused on vertical scaling by changing the EC2 instance type.

## Cost Considerations

Instance pricing varies based on factors such as:

- Instance family and size
- Number of virtual CPUs
- Amount of memory
- Network capabilities
- Region
- Operating-system licensing
- Purchasing option

A larger instance may improve performance, but it can also increase cost. The goal is to choose a size that provides sufficient resources without paying for capacity the application does not need.

## Key Takeaways

- EC2 instance families are optimized for different types of workloads.
- Instance sizes make it possible to adjust resources within an instance family.
- A larger instance type can provide more CPU, memory, or network capacity.
- Session Manager provides managed access without requiring inbound SSH ports or direct SSH key management.
- Traditional SSH requires careful management of network access and key pairs.
- EC2 Instance Connect uses IAM permissions to help control SSH access.
- Instance metadata describes the environment of the running EC2 instance.
- An EBS-backed instance must normally be stopped before changing its instance type.
- Stopped instances can still generate charges for attached resources such as EBS volumes.
- A larger instance can improve performance, but its increased cost should be considered.
- The application should be tested after resizing to verify that the change solved the performance problem.

## Questions to Explore

- How can CloudWatch metrics help determine whether an instance needs to be resized?
- What happens to an instance's public IP address after it is stopped and started?
- When is horizontal scaling better than vertical scaling?
- How does an Auto Scaling group adjust the number of EC2 instances?
- How does a load balancer distribute requests across multiple instances?
- What configuration does an instance need before Session Manager can connect to it?