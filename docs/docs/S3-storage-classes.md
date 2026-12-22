# Amazon S3 Storage Classes

## 1. Introduction
Amazon S3 provides different storage classes based on data access frequency, availability and cost.

## 2. Main Storage Classes

### S3 Standard
For frequently accessed data.

### S3 Intelligent-Tiering
Automatically moves data between access tiers based on usage.

### S3 Standard-IA
For infrequently accessed data that needs rapid access.

### S3 One Zone-IA
For infrequently accessed data stored in a single Availability Zone.

### S3 Glacier Instant Retrieval
For archive data that needs instant retrieval.

### S3 Glacier Flexible Retrieval
For archive data that can tolerate retrieval delays.

### S3 Glacier Deep Archive
For long-term data archiving.

## 3. Choosing a Storage Class
Consider:
- How often data is accessed.
- How quickly data must be retrieved.
- Storage cost.
- Availability requirements.
- Minimum storage duration and retrieval charges.

## 4. Best Practices
- Choose a class based on actual usage.
- Review storage costs regularly.
- Use lifecycle rules to transition older objects.
- Check retrieval charges before archiving.

## 5. Practical Status
This document explains Amazon S3 storage classes.

Actual storage class configuration in AWS is pending practical verification.
