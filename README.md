# Troubleshooting a Broken AWS Website (S3 + CloudFront + Cloudflare)

This project documents how I simulated and resolved real-world AWS website issues on my portfolio site hosted with Amazon S3, Amazon CloudFront, and Cloudflare DNS.

## Architecture Overview

My portfolio is hosted using:

- **Amazon S3** as the origin for static website files
- **Amazon CloudFront** as the CDN for global content delivery
- **Origin Access Control (OAC)** so the S3 bucket stays private
- **Cloudflare DNS** for domain management

## Incident 1: DNS Misconfiguration

### Problem

My website stopped resolving correctly and returned the wrong destination.

### Cause

I intentionally changed the Cloudflare CNAME record from the correct CloudFront target to the wrong destination. This routed traffic away from my website.

### What I observed

- The site did not appear broken immediately in every browser
- Incognito mode and testing on a different network revealed the actual issue
- I saw a **404 error** from the wrong destination

### Fix

- Restored both `naomiansah.blog` and `www.naomiansah.blog` to the correct CloudFront target
- Verified the fix across different networks and browsers

### Key lesson

DNS changes are not always immediate because of **DNS propagation** and **local/browser caching**.

---

## Incident 2: 403 Access Denied from S3/CloudFront

### Problem

My site returned:

- `AccessDenied`
- `403 Forbidden`

### Cause

I modified the S3 bucket policy so CloudFront was denied access to the bucket objects.

### What I observed

- The site initially continued working because CloudFront was still serving cached content
- After creating a CloudFront invalidation for `/*`, CloudFront fetched from S3 again
- Since S3 access was denied, the site returned **403 Access Denied**

### Fix

- Restored the original S3 bucket policy allowing CloudFront access
- Created another CloudFront invalidation to clear the cached error response
- Verified the site loaded successfully again

### Key lesson

CloudFront can cache both **successful responses** and **error responses**, so invalidation may be needed after fixing origin issues.

---

## What I Learned

Through this project, I practiced troubleshooting:

- DNS misconfiguration
- DNS propagation delays
- Browser/network caching
- CloudFront caching behavior
- Cache invalidation
- S3 bucket policy permissions
- CloudFront origin access troubleshooting

## Why This Project Matters

This project helped me move beyond deployment into real troubleshooting.

Instead of only building cloud projects, I intentionally broke a working AWS setup and fixed it step by step, just like a Cloud Support or Junior Cloud Engineer would do in a real environment.

## Tools and Services Used

- Amazon S3
- Amazon CloudFront
- Cloudflare DNS
- AWS Management Console
- GitHub

  
## Screenshots

### DNS Misconfiguration (404 Error)
![DNS Error](./dns-error.png)

### Access Denied (403 Error)
![403 Error](./access-denied-403.png)

### Cloudflare DNS Configuration
![Cloudflare DNS](./cloudflare-dns.png)

### CloudFront Cache Invalidation
![Invalidation](./cloudfront-invalidation.png)

### Website Working After Fix
![Working Site](./site-working.png)



## Author

**Naomi Ansah**  
Junior Cloud Engineer (AWS)  
Portfolio: https://naomiansah.blog  
GitHub: https://github.com/Naomiansah
