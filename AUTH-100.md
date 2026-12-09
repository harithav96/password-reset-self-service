# EPIC AUTH-100: Enable self-service password recovery for registered customers

## Problem / Opportunity
Customers who forget their password currently have to contact Support, who reset it manually. In Q3 2026 this produced about 4,200 tickets, roughly 18% of all authentication-related contacts. The average resolution time was 26 hours, and an estimated 12% of affected customers abandoned their session and did not return within 7 days. Support effort and lost engagement are the business impact.

## Objective and Business Value
Let registered customers securely recover account access without Support involvement. This should reduce support cost and recover lost sessions.

## Success Measures
- Indicator: password-reset support tickets per month. Baseline is about 1,400 per month (Q3 2026). Target is a 70% reduction (<= 420 per month) within 60 days of release. Measured from Support desk reports, with a review at 30 and 60 days after go-live.
- Indicator: reset completion rate (reset link requested -> new password set). Target is >= 80%. Measured from authentication service analytics, reviewed at 30 days after go-live.

## In Scope
- Web and mobile-web customer login flows
- Email-based password reset for registered customers
- Reset-link generation, expiry, and single-use handling
- Password policy enforcement during reset
- Security notification emails
- Audit logging of reset events
- Regions: India and EU customer accounts

## Out of Scope
- Native mobile app flows (deferred to a later Epic)
- SMS or authenticator-app-based recovery
- Admin or employee account recovery
- Social-login account recovery
- Replacing the existing Support-assisted reset process (it remains as a fallback)

## High-Level Requirements
- Functional: a customer can request a reset by email, receive a time-limited link, and set a new password that meets policy. The customer is notified when the password changes.
- Non-functional (security): links are single-use and expire in 30 minutes. Responses must not reveal whether an email is registered. Request attempts are rate-limited.
- Non-functional (compliance): reset events are audit-logged and comply with GDPR data-handling rules.
- Non-functional (performance): the reset email is delivered within 60 seconds for 95% of requests.

## Dependencies / Risks
- Dependency: Email Delivery Service (Platform Team). Needs a new transactional template and sender-domain verification. Owner: Platform Team lead.
- Dependency: Security review and penetration test (InfoSec) before release. Owner: InfoSec Manager.
- Dependency: Legal and Privacy sign-off on email content and log retention for EU accounts.
- Risk: email deliverability problems (spam filtering) could lower completion rates. Mitigation: SPF/DKIM/DMARC validation and delivery monitoring.
- Risk: reset-flow abuse (enumeration or brute force). Mitigation: rate limiting and generic responses.
- Sequencing: the email template work must complete before end-to-end testing starts.

## Milestones / Target Horizon
- Phase 1 (provisional): design and security sign-off, by end of January 2027
- Phase 2 (provisional): build and QA, by end of February 2027
- Phase 3 (provisional): production release, targeted for March 2027, subject to the Security review outcome

## Stakeholders / Owner
- Accountable owner: Priya Raman, Product Manager, Customer Identity
- Contributing groups: Engineering (Identity Squad), Platform Team, InfoSec, Legal & Privacy, Customer Support Operations

## Child-Work Readiness
- AUTH-101 (Story): Request a password reset link by email
- AUTH-102 (Story): Set a new password using a valid reset link
- AUTH-103 (Task): Configure transactional reset email template and sender-domain verification
- AUTH-104 (Task): Configure audit-log retention for password-reset events
- AUTH-105 (Story): Notify the customer after a password change
