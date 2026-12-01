# AWS CloudFront – Secure Static Website Delivery

## Overview

This project demonstrates the deployment of a static website using Amazon S3 and Amazon CloudFront, with a focus on secure origin access, content delivery optimization, and cache management.

Amazon S3 is used to store website assets, while Amazon CloudFront distributes content through its global edge network. Origin Access Control (OAC) ensures that the S3 bucket remains private while allowing authorized CloudFront access.

The implementation also includes cache behaviour analysis, website content updates, and CloudFront cache invalidation.


### Request Flow

1. Users access the website through the CloudFront distribution domain.
2. CloudFront receives the incoming request and checks its cache.
3. For a cache hit, CloudFront delivers the cached content directly.
4. For a cache miss, CloudFront retrieves the requested object from the S3 origin.
5. Origin Access Control signs the origin request.
6. The S3 bucket policy validates the requesting CloudFront distribution.
7. S3 returns the requested object to CloudFront.
8. CloudFront delivers the content to the user and caches it according to the configured cache policy.

## AWS Services & Components

| Service / Component | Implementation |
|---|---|
| Amazon S3 | Private storage for static website assets |
| Amazon CloudFront | Global content distribution and caching |
| Origin Access Control (OAC) | Secure authentication between CloudFront and S3 |
| S3 Bucket Policy | Restricts object access to the authorized CloudFront distribution |
| AWS IAM | Access and permission management |

## Technology Stack

- HTML5
- CSS3
- JavaScript
- Amazon S3
- Amazon CloudFront
- AWS IAM
- Origin Access Control (OAC)

## Implementation

### 1. S3 Origin Configuration

- Created an S3 bucket in the Mumbai AWS Region (`ap-south-1`).
- Enabled all Block Public Access settings.
- Configured the bucket to store static website assets.
- Maintained private object access.

### 2. Static Website Deployment

Uploaded the website assets to Amazon S3:

- `index.html`
- `style.css`
- `script.js`

### 3. CloudFront Distribution

- Created a CloudFront distribution.
- Configured the S3 bucket as the origin.
- Set `index.html` as the default root object.
- Configured the distribution to deliver website content through CloudFront.

### 4. Origin Access Control

Configured Origin Access Control (OAC) to secure communication between CloudFront and the private S3 origin.

The OAC uses signed origin requests, ensuring that CloudFront can retrieve objects without requiring public access to the S3 bucket.

### 5. S3 Bucket Policy

Configured a bucket policy with the following permissions:

- Principal: `cloudfront.amazonaws.com`
- Action: `s3:GetObject`
- Resource: Objects within the designated S3 bucket.
- Condition: Restricted using the authorized CloudFront distribution ARN.

This ensures that object retrieval is permitted through the designated CloudFront distribution.

## Security Implementation

The following security controls were implemented:

- S3 Block Public Access enabled.
- Private S3 bucket and object storage.
- Origin Access Control configured.
- Bucket policy restricted to the authorized CloudFront distribution.
- Direct S3 object access tested and verified to return `AccessDenied`.

## Performance & Cache Management

### CloudFront Cache Behaviour

CloudFront caching was validated through browser Developer Tools by inspecting HTTP response headers.

The following headers were examined:

| Header | Purpose |
|---|---|
| `X-Cache` | Identifies cache hits and misses |
| `Age` | Indicates the age of a cached response |
| `Via` | Identifies the CloudFront delivery path |
| `X-Amz-Cf-Pop` | Identifies the serving CloudFront edge location |

A cache hit was observed:

```text
X-Cache: Hit from cloudfront
Age: 259
Via: CloudFront
```

### Cache Invalidation

A practical cache invalidation test was performed:

1. Updated `index.html` in the S3 bucket.
2. Accessed the CloudFront distribution to observe cached content.
3. Verified that the previously cached version was still being served.
4. Created a CloudFront invalidation using the path `/*`.
5. Monitored the invalidation until its status changed to Completed.
6. Re-accessed the distribution and verified delivery of the updated website.

This demonstrates how CloudFront invalidation can be used to remove outdated cached objects after content changes.

## Validation & Testing

| Validation | Result |
|---|---|
| CloudFront distribution access | Successful |
| Default root object configuration | Verified |
| S3 Block Public Access | Enabled |
| OAC configuration | Verified |
| S3 bucket policy | Verified |
| Direct S3 object access | Access Denied |
| CloudFront cache hit | Observed |
| S3 content update | Verified |
| Cache invalidation | Completed |
| Updated website delivery | Successful |

## Key Outcomes

- Deployed a static website using Amazon S3 and CloudFront.
- Implemented secure origin access using Origin Access Control.
- Maintained private S3 storage while enabling CloudFront content delivery.
- Validated CloudFront caching through HTTP response headers.
- Demonstrated cache invalidation and content refresh following website updates.

## Resource Cleanup

After completing implementation and validation, the CloudFront distribution and S3 bucket can be removed to prevent unnecessary ongoing charges.

Recommended cleanup sequence:

1. Disable the CloudFront distribution.
2. Wait for the distribution to become Disabled.
3. Delete the CloudFront distribution.
4. Empty the S3 bucket.
5. Delete the S3 bucket.

---

**Project Domain:** AWS Infrastructure | Content Delivery | Cloud Security

**AWS Region:** Asia Pacific (Mumbai) – `ap-south-1`
