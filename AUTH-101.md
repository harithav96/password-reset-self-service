# STORY AUTH-101: Allow registered customers to request a password reset link by email

**Epic:** AUTH-100

## User Story
As a registered customer who has forgotten my password,
I want to request a password reset link sent to my registered email address,
So that I can regain access to my account without contacting Support.

## Business Context / Value
Customers who forget their password currently have to raise a Support ticket. This is slow (about 26 hours on average) and costly (about 1,400 tickets per month). This story delivers the first half of the self-service flow, the reset request. It lets customers start recovery on their own and is a prerequisite for AUTH-102, which handles setting the new password. It supports the Epic's target of a 70% reduction in reset-related tickets.

## Scope
**In Scope**
- A "Forgot password?" link on the login page
- A form to enter an email address
- Generation of a single-use reset link that expires after 30 minutes
- Sending the reset email to registered addresses
- A generic confirmation message regardless of whether the email is registered
- Rate limiting of reset requests

**Out of Scope**
- The page where the new password is set (AUTH-102)
- The password-changed notification (AUTH-105)
- SMS or authenticator-based recovery
- Native mobile app screens

## Acceptance Criteria
1. Given I am on the login page, when I select "Forgot password?", then I am taken to a reset request page with an email input and a "Send reset link" button.
2. Given I enter the email of a registered account, when I submit the form, then a reset email containing a unique link is sent within 60 seconds, and I see the message "If an account exists for this email, a reset link has been sent."
3. Given I enter an email that is not registered, when I submit the form, then no email is sent, and I see the same confirmation message as in criterion 2.
4. Given a reset link has been generated, when 30 minutes have elapsed, then the link is rejected as expired.
5. Given I submit a reset request, when I have already made 5 requests for the same email in the last hour, then no further email is sent, and the generic confirmation message is still shown.
6. Given I submit the form with an empty or badly formatted email, when I select "Send reset link", then an inline validation error is shown, and no request is sent.
7. Given a reset request is processed, when the request completes, then an audit-log entry is recorded with timestamp, hashed identifier, and outcome, and no email address or token appears in plain text in the logs.

## Dependencies / Assumptions
- Dependency: Email Delivery Service with the new reset template (AUTH-103, Platform Team)
- Dependency: audit-log configuration (AUTH-104)
- Dependency: feature flag `password_reset_self_service`, off by default in production until the Security review (InfoSec) is complete
- Assumption: all registered customers have a verified email address on their account
- Assumption: the existing Support-assisted reset remains available as a fallback

## Design / References
- UX mockups: "Password Reset - Request Page v3", approved by Design on 25 Nov 2026 (dummy link: https://confluence.example.com/AUTH/reset-request-ux). Describes the page layout, validation messages, and confirmation text.
- Security requirements: "Customer Identity Security Standard 4.2 - Recovery Flows" (dummy link: https://confluence.example.com/SEC/identity-standard). Defines link expiry, rate limits, and non-disclosure behavior.
- Email template copy: approved by Legal & Privacy (dummy link: https://confluence.example.com/AUTH/reset-email-copy).

## Definition of Ready Evidence
- Refinement held on 2 Dec 2026 with the Identity Squad. The story was estimated, and the estimate is recorded in the Story Points field.
- Dependencies (AUTH-103, AUTH-104, the feature flag, and InfoSec review) are identified above and have named owners.
- Acceptance criteria were reviewed in refinement, and the Product Owner (Priya Raman) and QA lead confirmed they are understood and testable.
- UX and security references are approved and linked.
