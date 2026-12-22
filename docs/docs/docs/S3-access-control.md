# Amazon S3 Access Control

## 1. Introduction
Access control determines who can access S3 buckets and objects.

## 2. Main Security Features

### IAM Policies
IAM policies control which AWS users and roles can perform actions.

### Bucket Policies
Bucket policies define access permissions for an S3 bucket.

### Block Public Access
This feature helps prevent unwanted public access to buckets and objects.

### Access Control Lists (ACLs)
ACLs provide basic permissions for individual buckets and objects. Bucket owner enforced settings are recommended for most modern use cases.

## 3. Security Best Practices
- Keep Block Public Access enabled by default.
- Follow least-privilege access.
- Avoid sharing AWS credentials.
- Use encryption for sensitive data.
- Review bucket policies regularly.

## 4. Practical Status
This document explains S3 access control concepts.

Actual AWS permissions and policies are pending practical verification.
