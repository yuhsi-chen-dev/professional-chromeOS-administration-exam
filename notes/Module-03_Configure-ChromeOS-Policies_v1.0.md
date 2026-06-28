
# Module 03 — Configure ChromeOS Policies v1.0

## Module Goal
Learn how ChromeOS policies are organized, assigned, inherited, overridden, and applied through the Google Admin Console.

## Lesson 1
- Policy Target: OU / Group
- Policy Inheritance
- Policy Override
- chrome://policy for verification

### OU vs Group
| OU | Group |
|---|---|
| Policy boundary | Membership |
| Supports inheritance | No inheritance |
| One User/Device/Browser belongs to one OU | Users can join multiple Groups |
| Best for policies | Best for shared resources |

Best Practices:
- Root OU = common policies
- Child OU = exceptions
- Minimize overrides

## Lesson 2

### Policy Types
- Device Policy
- User Policy
- Browser Policy
- App Policy
- Extension Policy

### Device Policy
Applies to the Chromebook regardless of the signed-in user.

### User Policy
Applies to the managed Google account across devices.

### Browser Policy
Applies to enrolled Chrome browsers.

### App / Extension Policy
Assigned to OUs or Groups. Apps and Extensions themselves do not belong to OUs.

### Managed Guest Session
- Shared Chromebook
- Temporary session
- Dedicated OU recommended

### Kiosk
- Single-purpose device
- Auto-launch application
- Dedicated OU recommended

## Recommended OU Structure

Company
- Employee OU
- Kiosk OU
- Managed Guest OU
- Testing OU

## Exam Notes
- OU is the primary policy boundary.
- Group supplements resource assignment.
- One User → One OU.
- One Device → One OU.
- One Browser → One OU.
- Users can join multiple Groups.
- Device Policy follows the device.
- User Policy follows the user.
- Browser Policy follows the browser.
- Verify with chrome://policy.
