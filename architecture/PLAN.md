# Profile Upgrade Plan
## Goal
Add a standardized way to update agent profile pictures (avatars) across all supported platforms (Matrix, Discord, etc.) via the OpenClaw gateway.

## Strategy
1. Define a common 'Profile' interface/capability in the OpenClaw plugin SDK.
2. Implement 'setAvatar(url: string)' in the Matrix extension (using existing media upload logic).
4. Add a new tool/command to the Gateway to trigger these updates.

## Status
- [x] Repository Setup
- [ ] Interface Definition
- [ ] Matrix Implementation
- [ ] Discord Implementation
- [ ] PR Submission
