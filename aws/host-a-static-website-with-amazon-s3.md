# Host a Static Website with Amazon S3

**Date learned:** August 22, 2026  
**Learning platform:** AWS Cloud Quest  
**Course:** Cloud Computing Essentials  
**Assignment resource:** `website-bucket-05bfab40-9e22`

## Assignment

The web team needed a solution to improve the reliability of a webpage that displays beach wave conditions.

The assignment involved hosting the webpage as a static website using Amazon Simple Storage Service, or Amazon S3.

## Learning Objectives

- Use a bucket policy to secure and control access to an S3 bucket.
- Enable static website hosting on an S3 bucket.
- Test access to a webpage hosted on Amazon S3.

## What I Learned

### Amazon S3 Overview

Amazon S3 is an object storage service. It stores data as objects inside containers called buckets.

An S3 object consists of:

- The file or data
- A unique key
- Metadata stored as name-value pairs

Amazon S3 can be used for different purposes, including:

- Static websites
- Application data
- Backups and restoration
- Archives
- Primary storage
- Disaster recovery
- Data analytics

The course overview also highlighted S3 capabilities such as scalability, data availability, security, and performance.

### S3 Access Management

Access to an S3 bucket and its objects must be managed carefully.

The assignment introduced the following access concepts:

- S3 Block Public Access
- Bucket policies
- Access permissions
- Protection against unauthorized access

A bucket policy is a JSON-based policy attached to an S3 bucket. It defines which principals can perform specific actions on the bucket or its objects.

For a public static website, the bucket policy can allow visitors to retrieve website files while limiting the actions they are permitted to perform.

Example structure:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicReadAccess",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET-NAME/*"
    }
  ]
}
```

> Replace `BUCKET-NAME` with the actual bucket name before using the policy.

The important permission in this example is:

```text
s3:GetObject
```

This allows website visitors to retrieve and view the objects used by the static website. It does not give visitors permission to upload, modify, or delete objects.

### Static Website Hosting

An S3 bucket can be configured to host static website content such as:

- HTML
- CSS
- JavaScript
- Images

Static website hosting must be enabled in the bucket properties. An index document, such as `index.html`, must also be specified.

After configuring the bucket, uploading the website files, and applying the required access policy, the webpage can be tested through the S3 static website endpoint.

## Basic Process

1. Open the Amazon S3 console.
2. Select the bucket used for the assignment.
3. Upload the static website files.
4. Enable static website hosting in the bucket properties.
5. Specify the index document.
6. Configure the required bucket access settings.
7. Add a bucket policy that allows the website files to be retrieved.
8. Open the generated website endpoint.
9. Confirm that the beach wave conditions page loads correctly.

## Key Takeaways

- Amazon S3 stores files as objects inside buckets.
- Every object is uniquely identified by its key.
- S3 can host a static website without requiring a traditional web server.
- A bucket policy controls which actions users or services can perform.
- Public read access should be limited to the permissions required for the website.
- The website endpoint can be used to test whether the configuration works.

## Topics Covered

- Amazon S3 overview
- S3 buckets and objects
- Object keys and metadata
- Amazon S3 access management
- Bucket policies
- S3 Block Public Access
- Static website hosting
- Testing an S3-hosted webpage

## Questions to Explore

- How is an S3 website endpoint different from a regular S3 object URL?
- Why does Amazon S3 static website hosting use an HTTP endpoint?
- How can Amazon CloudFront add HTTPS to an S3-hosted website?
- When should a website use a public bucket versus a private bucket behind CloudFront?
- How should error pages be configured for an S3 static website?