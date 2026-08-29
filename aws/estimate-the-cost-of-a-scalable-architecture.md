# Estimate the Cost of a Scalable AWS Architecture

**Date learned:** August 29, 2026  
**Learning platform:** AWS Cloud Quest  
**Assignment:** Cloud Economics

## Assignment

The surf shop needed a cost estimate for a scalable cloud architecture supporting its online store.

Because the number of customers changes throughout the day, the estimate needed to account for both normal activity and peak demand.

## Learning Objectives

- Create an estimate using AWS Pricing Calculator.
- Calculate the estimated cost of Amazon EC2 web servers.
- Model different levels of EC2 usage.
- Organize the estimate using pricing groups.
- Save and share the estimate.

## Quest Overview

![Estimate the Cost of a Scalable AWS Architecture](../assets/aws/cloud-economics-quest-overview.png)

## AWS Pricing Calculator

AWS Pricing Calculator is a planning tool for estimating the cost of AWS services before deploying them.

An estimate can model details such as:

- AWS Region
- EC2 instance type
- Operating system
- Number of instances
- Expected usage
- Pricing model
- EBS storage
- Data transfer
- AWS Support

The calculator produces an estimate, not a final bill. Actual charges can differ because real usage, service configuration, taxes, pricing changes, and data transfer may not exactly match the assumptions in the estimate.

### Simple analogy

AWS Pricing Calculator is like estimating the cost of groceries before going to the checkout.

The estimate depends on what is placed in the cart, how much is needed, and which options are selected. The final amount may differ if the quantities or choices change.

## Pay-As-You-Go Pricing

Many AWS services use a pay-as-you-go pricing approach. Instead of purchasing physical infrastructure in advance, an organization provisions resources when needed and pays according to the applicable service pricing.

This can turn a large fixed expense into a variable operating expense.

### Traditional infrastructure

An organization may purchase enough servers to support its busiest period, even when that capacity is not needed most of the time.

```text
Purchased capacity: ██████████

Normal demand:      ████
Peak demand:        ██████████
```

During normal periods, much of the purchased capacity may remain unused.

### Elastic cloud infrastructure

Cloud resources can be adjusted to better match changing demand.

```text
Low demand:   fewer resources
High demand:  more resources
Lower demand: reduce resources
```

### Simple analogy

A fixed infrastructure is like permanently hiring enough workers for the busiest shopping day of the year.

Elastic infrastructure is like adjusting the number of workers according to the number of customers. More workers are available during busy periods, while fewer are scheduled during quiet periods.

## Baseline and Peak Usage

A workload describes how computing demand changes over time.

### Baseline usage

Baseline usage is the minimum amount of capacity normally required to keep an application operating.

For example:

```text
Normal demand → 2 EC2 instances
```

### Peak usage

Peak usage is the higher capacity required when demand increases.

For example:

```text
Peak demand → 6 EC2 instances
```

An estimate should account for how long the architecture operates at each level.

### Simple analogy

A surf shop may need two employees during ordinary hours but six employees during a holiday sale.

Planning only for two could result in poor service during the sale. Keeping six employees working all the time could create unnecessary cost. The better plan adjusts capacity according to demand.

## Elasticity and Scaling

Elasticity means increasing or decreasing resources as demand changes.

### Scaling out

Scaling out adds more resources.

```text
Before peak demand:

EC2 instance
EC2 instance

During peak demand:

EC2 instance
EC2 instance
EC2 instance
EC2 instance
```

For the online store, additional EC2 instances could be added when more customers visit the website.

### Scaling in

Scaling in removes resources when demand decreases.

```text
After peak demand:

EC2 instance
EC2 instance
```

This reduces unused capacity.

### Scaling up

Scaling up changes one resource to a larger size.

```text
Smaller EC2 instance → Larger EC2 instance
```

The Cloud Economics assignment mainly focused on estimating an architecture whose required EC2 capacity varies with demand.

## Rightsizing

Rightsizing means selecting resources that match the actual workload requirements.

An undersized instance may cause:

- Slow response times
- Resource exhaustion
- Poor customer experience
- Application instability

An oversized instance may cause:

- Unnecessary spending
- Low resource utilization
- Wasted computing capacity

### Simple analogy

Choosing an EC2 instance is like selecting a vehicle.

A motorcycle may be too small for transporting furniture, while a large truck may be unnecessarily expensive for delivering one small package. Rightsizing means selecting a vehicle appropriate for the job.

Rightsizing should be based on observed workload data and performance requirements rather than guessing.

## EC2 Pricing Models

Amazon EC2 provides different pricing options for different workload patterns.

### On-Demand Instances

On-Demand pricing allows computing capacity to be used without a long-term usage commitment.

It can be suitable for:

- New applications with uncertain demand
- Short-term workloads
- Testing and development
- Workloads that cannot yet be predicted

**Analogy:** Paying for a hotel room only on the nights it is needed.

### Reserved Instances

Reserved Instances provide billing discounts in exchange for a one-year or three-year commitment to specified attributes.

The billing benefit applies according to the reservation terms. A Reserved Instance is primarily a pricing benefit, not a virtual server that is permanently assigned a reserved label.

It may be suitable for predictable, steady EC2 usage.

**Analogy:** Agreeing to a longer rental term in exchange for a lower effective price.

### Savings Plans

Savings Plans offer lower prices in exchange for committing to a consistent amount of eligible usage, measured in dollars per hour, for a one-year or three-year term.

Depending on the type of Savings Plan, they can provide more flexibility than Reserved Instances.

**Analogy:** Committing to a minimum monthly utility purchase in exchange for discounted rates.

### Spot Instances

Spot Instances use spare EC2 capacity at discounted prices, but AWS can interrupt them when the capacity is required elsewhere.

They can be suitable for:

- Fault-tolerant workloads
- Batch processing
- Distributed jobs
- Flexible background tasks
- Work that can be resumed or restarted

They are not ideal for a workload that cannot tolerate interruption unless the architecture is specifically designed to handle it.

**Analogy:** Buying a heavily discounted standby ticket. The price is lower, but availability is not guaranteed.

## Amazon EBS Costs

Amazon Elastic Block Store provides persistent block storage for EC2 instances.

An estimate may need to include:

- Volume type
- Storage capacity
- Provisioned performance
- Snapshot storage
- Additional capabilities associated with the selected volume

General Purpose SSD volumes are often suitable for common workloads, including basic web servers. Specialized workloads may need storage optimized for higher throughput or input/output performance.

### Simple analogy

EC2 is the computer, while EBS is the computer's storage drive.

The cost of renting the computer and the cost of its storage are calculated separately.

## EBS Snapshots

An EBS snapshot is a point-in-time backup of an EBS volume.

Snapshots are incremental. After the first snapshot, AWS stores the changed blocks required for subsequent snapshots rather than creating an entirely independent full copy each time.

### Simple analogy

Instead of photocopying an entire notebook every day, an incremental backup records the pages that changed while preserving enough information to reconstruct the notebook at each backup point.

Snapshots still create storage costs, so backup frequency and retention should be planned carefully.

## Data Transfer Costs

Data transfer charges depend on several factors, including:

- Source and destination
- AWS Region
- Availability Zone
- AWS service
- Direction of transfer
- Public or private networking path
- Amount of data transferred

Inbound data transfer is often free for many AWS services, while outbound or cross-Region traffic may carry charges. However, the exact pricing rules vary by service and network path.

Data transfer should therefore be modeled using the specific architecture rather than assuming all traffic inside a Region or Availability Zone is free.

## Organizing an Estimate

AWS Pricing Calculator supports groups that can represent parts of a solution.

For example:

```text
Surf Shop Online Store
├── Web tier
│   ├── EC2 instances
│   └── EBS storage
├── Database tier
├── Networking
└── Support
```

Groups can also represent:

- Cost centers
- Environments
- Product stacks
- Departments
- Development, testing, and production
- Alternative architecture options

### Simple analogy

Pricing groups are like separating household expenses into categories such as food, electricity, transportation, and entertainment.

The categories make it easier to understand where the total cost comes from.

## Choosing an AWS Region

Service pricing can vary by AWS Region.

A Region should not be selected based only on price. Other considerations include:

- Proximity to customers
- Application latency
- Service availability
- Data residency requirements
- Business continuity needs
- Compliance requirements

The selected Region should match the planned deployment so the estimate is useful.

## Sharing an Estimate

AWS Pricing Calculator can generate a shareable link for an estimate.

The link can be used to:

- Review the estimate later
- Share assumptions with stakeholders
- Compare architecture options
- Support planning and budgeting discussions

A shared estimate should still document important assumptions, such as the Region, expected usage, instance type, and pricing model.

Avoid placing confidential business details in an estimate that will be shared through a public link.

## AWS Cloud Adoption Framework

The AWS Cloud Adoption Framework, or AWS CAF, provides guidance for organizations planning and managing cloud adoption.

AWS CAF groups organizational capabilities into six perspectives:

- Business
- People
- Governance
- Platform
- Security
- Operations

Cloud economics is not only about finding the lowest service price. It also involves aligning cloud investments with organizational goals, managing risk, improving operational efficiency, and establishing responsibilities for cost management.

## A Simple Cost-Planning Process

A basic estimation process can follow these steps:

1. Define the application and its requirements.
2. Select the intended AWS Region.
3. Identify the minimum baseline capacity.
4. Estimate the capacity required during peak demand.
5. Determine how long each usage level lasts.
6. Select appropriate EC2 instance types.
7. Choose suitable pricing models.
8. Include EBS storage and snapshots.
9. Include relevant data transfer and support costs.
10. Organize the services into logical groups.
11. Review the assumptions and estimated totals.
12. Save and share the estimate.
13. Revisit the estimate when the workload changes.

## How the Concepts Work Together

The surf shop's customer demand changes over time.

During normal periods, the online store needs only its baseline EC2 capacity. During busy periods, it can scale out by adding more instances. When demand decreases, excess instances can be removed.

The Pricing Calculator models these usage patterns so the surf shop can estimate the cost before deploying the architecture.

Rightsizing helps select suitable instance sizes, while an appropriate pricing model helps balance flexibility and potential savings.

```text
Expected demand
      ↓
Baseline and peak capacity
      ↓
EC2 instance type and quantity
      ↓
Pricing model
      ↓
Storage and data transfer
      ↓
Estimated monthly cost
```

## Key Takeaways

- AWS Pricing Calculator estimates costs before resources are deployed.
- Estimates depend on assumptions and do not guarantee the final AWS bill.
- Baseline usage represents the minimum capacity required during quieter periods.
- Peak usage represents capacity required during periods of greater demand.
- Elasticity allows infrastructure capacity to follow changing demand.
- Scaling out adds resources, while scaling in removes them.
- Rightsizing helps avoid both performance problems and unnecessary spending.
- On-Demand pricing provides flexibility without a long-term usage commitment.
- Reserved Instances and Savings Plans can reduce costs for suitable committed usage.
- Spot Instances offer discounted spare capacity but can be interrupted.
- EC2, EBS, 