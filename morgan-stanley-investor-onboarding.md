# Morgan Stanley — Digital Investor Onboarding \& Payment Readiness

### Product Owner · Full 0-to-1 ownership · TCS

## Product

A digital onboarding capability for **individual and institutional investors**. It covered KYC validation and the **capture and validation of payment information for downstream payment systems**.

## Problem

Investor onboarding relied on manual document collection and review, identity and KYC checks, and compliance coordination across teams. That meant manual effort and long turnaround times. The objective was to **reduce onboarding turnaround time and manual KYC effort**, digitising parts of the journey.

## What 0-to-1 meant here

I took the product from discovery to launch and then iterated:

1. **Discovery and requirements** with business, operations, compliance and technology stakeholders.
2. **Roadmap, MVP prioritisation and first-release scope.**
3. **Journey design** with UX and engineering for the investor onboarding screens.
4. **KYC rules**, defined and prioritised with compliance and business owners: mandatory documents, identity checks, data completeness, mismatches and exception handling.
5. **Payment-information validation**: bank name, bank country, account number or IBAN, SWIFT/BIC and beneficiary/account-holder details.
6. **Acceptance criteria**, and SIT/UAT with QA across positive, negative and exception scenarios.
7. **Production releases** and post-release monitoring.

## The key product decision: block or review?

Not every validation failure should be handled the same way. With compliance and business owners, we defined:

* **Blocking validation:** the investor can't proceed until it's fixed (for example, a missing mandatory field or a malformed payment identifier).
* **Review-based exceptions:** the application can be submitted, but a discrepancy is flagged for authorised review.

The product team defined the behaviour; regulatory policy stayed with compliance.

## What I tracked

Onboarding turnaround time · KYC exceptions · manual intervention · application rejection and rework · payment-detail validation failures.

## Outcome

We reviewed these indicators after each release and prioritised the next enhancements from them. **Improvement was directional and sustained across successive releases.** I don't quote percentages without the original data.

## Scope boundary

The product captured and validated payment information for downstream payment systems. It did not create SWIFT messages, initiate payments or handle settlement. A valid IBAN or BIC format confirms the format, not account ownership or a successful payment.

## Reference design (how such a platform typically works — not Morgan Stanley's actual implementation)

```
Investor channel → onboarding application/API → workflow/case orchestration
→ document / identity / KYC validation → compliance review
→ banking and beneficiary data validation → downstream investor/account systems
→ downstream payment systems
Cross-cutting: audit, security, monitoring, notifications, analytics
```

[← Overview](README.md)


