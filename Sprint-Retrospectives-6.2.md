# Sprint 1 Retrospective

## Overview

During sprint 1, we were able to achieve some of our goals, namely converting the frontend to React, streamlining the interface of the pricing breakdown and adding Docker for containerization, as well as Terraform for infrastructure management. We did not, however, finalize the migration from gRPC to Google Pub/Sub, which proved to be more complex than expected, and the cloud deployment still has errors that need fixing. The scale and number of these architectural changes prevented us from fully completing the payment distribution feature, and the lack of available resources related to these tools hindered our efforts. Therefore, we are delaying integrations to the next sprint.

## What went well

### 1. Successful Architectural Foundation Work

The frontend migration to React was completed, laying the groundwork for faster UI iteration and component re-use.

The pricing breakdown interface was simplified and streamlined, improving clarity and internal consistency.

We introduced Docker for containerization and adopted Terraform for infrastructure as code, positioning us for better deployment reliability and environment parity.

These are significant infrastructure and architectural investments that move the project forward long-term, even if delivery of features slowed short-term.

### 2. Team Capability Expansion

The team demonstrated adaptability and willingness to adopt new technologies rapidly.

Despite limited prior exposure to parts of the new stack, foundational work was completed without blocking the sprint entirely.

### 3. Honest Scope Re-evaluation

The team identified early that the scale of architectural rework exceeded original capacity estimates.

A conscious decision was made to defer cross-page integration and payment distribution rollout, preventing rushed or unstable merges.

## What went wrong

### 1. Over-ambitious Scope of Change

The sprint contained multiple deep architectural migrations at once (React, Docker, Terraform, Pub/Sub, cloud deployment), which created context switching overhead and extended ramp-up time.

Because of this expansion in technical surface area, the payment distribution feature and integration with mip.s pages could not be completed.

### 2. gRPC → Google Pub/Sub Migration Blocked

The migration was not completed due to unexpected complexity.

This also contributed to persistent cloud deployment errors that remain unresolved.

### 3. Knowledge & Resource Gaps

Lack of accessible documentation, examples, and internal familiarity with Pub/Sub, Docker deployment debugging, and Terraform configuration slowed progress.

Onboarding time was implicitly absorbed into the sprint without buffer.

### 4. Commit Format

Commits lacked standardization, making sprint progress harder to trace and review.

## Verifiable Action Points (VAP)

- **Fix cloud deployment errors**
  - *Verified by:* One **successful cloud deployment to staging** with **zero blocking errors**, validated by logs or monitoring dashboard  
  - *Owner:* Dev Team
  - *Deadline:* End of Sprint 2

- **Complete gRPC to Google Pub/Sub migration**
  - *Verified by:* Confirmed message delivery through Pub/Sub in **both dev and staging**, validated in application logs
  - *Owner:* Dev Team
  - *Deadline:* End of Sprint 2

- **Adopt standardized commit message format**
  - *Verified by:* 90% of commits follow the shared template  
  - *Owner:* Entire Team

- **Backlog integration work with mip.s pages**
  - *Verified by:* New backlog items created with integration with other mip.s pages in mind for future sprint (targeting Sprint 3)  
  - *Owner:* PO
  - *Deadline:* Sprint Planning Two

- **Weekly meetings outside class to monitor progress**
  - *Verified by:* Attendance by all team members
  - *Owner*: SM
