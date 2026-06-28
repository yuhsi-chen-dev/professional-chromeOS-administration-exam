# Module-04_Identity-Management_v1.0

## Module Objective

Understand Identity Management, IdP, Authentication, SSO, and Google
best practices.

## Identity Architecture

``` text
User
  ↓
ChromeOS Sign-in
  ↓
Identity Provider (Google / Third-party)
  ↓
SAML / SSO
  ↓
Authentication
  ↓
Google Workspace & SaaS Apps
```

## Lesson 1

### Google as IdP

-   Google performs authentication.
-   One account accesses approved applications.
-   Supports automatic provisioning.

### Third-party IdP

-   Supports Okta, Microsoft Entra ID, Ping, OneLogin.
-   Uses SAML SSO Profiles.
-   Profiles can be assigned to different OUs or Groups.

## Google SSO Best Practices

1.  Pilot deployment with a Test OU.
2.  Validate in a Test Domain before production.
3.  Keep local and IdP passwords synchronized.
4.  Maintain at least one Break Glass Super Admin that does NOT use SSO.

## Exam Focus

-   IdP vs SAML
-   Google vs Third-party IdP
-   SSO Profile
-   OU/Group assignment
-   Break Glass Account
-   Test OU and Test Domain
