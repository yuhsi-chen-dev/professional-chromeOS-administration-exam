# ChromeOS Administration Domain Model

## Module 2 -- ChromeOS Security Processes v1.0

### 1. Device Trust

-   Titan C (TPM): Hardware Root of Trust, Secure Key Storage,
    Credential Protection
-   Verified Boot: Verify Firmware, Kernel, ChromeOS, Self Recovery
-   Sandboxing
-   Automatic Updates
-   Data Encryption
-   Safe Browsing
-   Forced Re-enrollment

### 2. Identity Trust

-   Password Policy
-   2-Step Verification (2SV)
-   Passkey / Security Key / Google Authenticator
-   Google Workspace / Cloud Identity
-   SAML SSO
-   Certificate Management
    -   User Certificate
    -   Device Certificate
    -   SCEP Profile
    -   SCEP
    -   Google Cloud Certificate Connector
    -   Certificate Authority (CA)
    -   Lifecycle: Enroll → Install → Authenticate → Renew → Revoke

### 3. Network Trust

-   Wi-Fi (SSID Policy, Auto Connect, Password Policy, 802.1X)
-   Ethernet
-   VPN
-   DHCP
    -   Dynamic IP Assignment
    -   DHCP Reservation
    -   DHCP is NOT Authentication
-   Supported Platforms
    -   Wi-Fi: Android / iOS / ChromeOS / Google Meet
    -   Ethernet: ChromeOS / Google Meet
    -   VPN: Managed ChromeOS

### 4. Security Policy Management

-   Password Policy
-   2SV
-   SAML SSO
-   Safe Browsing
-   Download Restriction
-   Idle Lock
-   Privacy Policy
-   OU / Domain Policies

### 5. Device Attestation

-   Verified Access
-   Titan C Attestation
-   Google Verified Access API
-   Managed Device Verification

### 6. Zero Trust

-   Context-Aware Access
    -   User
    -   Managed Device
    -   Device Status
    -   Location
    -   IP Address
    -   Time
-   Chrome Enterprise Premium
-   Secure Access
-   Threat Protection
-   Data Protection

## Security Architecture

Device Trust → Identity Trust → Network Trust → Context Trust →
Context-Aware Access → Access Decision → Enterprise Data

## Lesson Mapping

  Lesson   Topic               Core Concept
  -------- ------------------- -----------------------------------
  1        ChromeOS Security   Trusted Device
  2        Certificates        Trusted Identity
  3        Networks            Trusted Network
  4        Security Settings   Security Policy + Verified Access

## Exam Cheat Sheet

-   Titan C = Hardware Root of Trust
-   Verified Boot = Boot Integrity
-   SCEP Profile = Certificate enrollment configuration
-   SCEP = Automatic certificate enrollment
-   DHCP = IP assignment, not authentication
-   2SV = User identity protection
-   Verified Access = Device attestation
-   Context-Aware Access = Context-based access control
-   Chrome Enterprise Premium = Zero Trust
