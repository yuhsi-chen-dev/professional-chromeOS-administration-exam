# ChromeOS Administration Domain Model v1.0

> Scope: Module 1 -- Overview of Basic Admin Console Functionality

------------------------------------------------------------------------

# 1. Google Management Environment

    Google Management Environment
    │
    ├── Entry Requirements
    │   ├── Google Workspace
    │   ├── Chrome Enterprise Core
    │   ├── Chrome Enterprise Upgrade Trial
    │   └── Chrome Education Upgrade Trial
    │
    ├── Account Verification
    │   ├── Email-Verified
    │   └── Domain-Verified
    │
    └── Google Admin Console

------------------------------------------------------------------------

# 2. Identity Management

    Google Admin Console
    │
    ├── Users
    ├── Groups
    ├── Organizational Units (OU)
    └── Admin Roles
        ├── Super Admin
        ├── User Management Admin
        ├── Help Desk Admin
        └── Custom Admin Roles

------------------------------------------------------------------------

# 3. ChromeOS Device Management

    Google Admin Console
    │
    └── Device Management Upgrade
        ├── Chrome Enterprise
        │   ├── Bundled → Perpetual
        │   └── Standalone → Annual
        │
        ├── Chrome Education
        │   ├── Bundled → Perpetual
        │   └── Standalone → Perpetual
        │
        ├── Chrome Nonprofit
        │   └── Standalone → Perpetual
        │
        └── Kiosk & Digital Signage
            └── Standalone → Annual

------------------------------------------------------------------------

# 4. Device Lifecycle

    Managed Device
    │
    ├── Purchase
    ├── License Assignment
    ├── Device Onboarding
    │   ├── Enrollment
    │   │   ├── Manual
    │   │   └── Zero-touch
    │   │
    │   ├── Device OU Assignment
    │   │   ├── Keep Current Location
    │   │   └── Place in User Organization
    │   │
    │   ├── Enrollment Controls
    │   │   ├── Asset Identifier
    │   │   └── Enrollment Permissions
    │   │
    │   ├── Forced Re-enrollment
    │   │   ├── Auto Re-enroll
    │   │   ├── Re-enroll with Credentials
    │   │   └── Not Forced
    │   │
    │   └── First-time Setup
    │
    ├── Managed
    ├── Device Operations
    └── Retirement

------------------------------------------------------------------------

# 5. Device Operations

    Managed Device
    │
    ├── Applications
    │   ├── Chrome Apps
    │   ├── Extensions
    │   ├── Auto Install
    │   ├── Force Install
    │   └── Configure Policies
    │
    ├── Troubleshooting
    │   ├── Collect Logs
    │   ├── chrome://network
    │   ├── Debug Logs
    │   ├── Log Analyzer
    │   └── Chrome Remote Desktop
    │
    ├── Device Actions
    │   ├── Move Device OU
    │   ├── Reassign User
    │   ├── Clear User Profiles
    │   ├── Powerwash
    │   ├── Disable
    │   │   ├── Lock Screen
    │   │   └── Factory Reset
    │   └── Re-enable
    │
    └── Device Retirement
        └── Deprovision
            ├── Same Model Replacement
            ├── Different Model Replacement
            ├── Retiring from Fleet
            └── ChromeOS Flex Upgrade Transfer

------------------------------------------------------------------------

# Core Relationship

    Google Management Environment
            │
            ▼
    Google Admin Console
            │
            ├──────────────┐
            ▼              ▼
     Identity        Device Management
    (User/Group/OU)       │
            │              ▼
            │      Device Management Upgrade
            │              │
            │              ▼
            │         Managed Device
            │              │
            └──────────────┤
                           ▼
                     Enrollment
                           │
                           ▼
                     Device Policies
                           │
                           ▼
                    Device Operations
                           │
                           ▼
                     Device Retirement
