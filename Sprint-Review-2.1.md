# Sprint 1

The feature ([AI Suggested Smart Bundles](https://github.com/orgs/FEUP-MEIC-DS-2025-26/projects/16/views/1?filterQuery=2.1&pane=issue&itemId=137134517&issue=FEUP-MEIC-DS-2025-26%7Cmadeinportugal.store%7C285)) was not completed because it still relies on products that only exist in our local database and are not yet connected to Jumpseller. Without this integration, we could not validate the feature within MIPS. <br>
On the positive side, our internal suggestion logic is stable, and the service is technically ready once the product data integration is resolved.

# Sprint 2

[AI Suggested Smart Bundles](https://github.com/orgs/FEUP-MEIC-DS-2025-26/projects/16/views/1?filterQuery=2.1&pane=issue&itemId=137134517&issue=FEUP-MEIC-DS-2025-26%7Cmadeinportugal.store%7C285) is fully implemented and working with live Jumpseller products. The bundle module is already integrated in MadeInPortugal.store, which was the main goal of this sprint, although it is not yet mounted on the product page. <br>
[“Not Interested” Button for AI Bundle Recommendations](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/462) button logic is implemented, but the behaviour is not stable and occasionally causes refresh loops. This feature will be refined in the next sprint before being considered complete.

# Sprint 3

The [AI Suggested Smart Bundles](https://github.com/orgs/FEUP-MEIC-DS-2025-26/projects/16/views/1?filterQuery=2.1&pane=issue&itemId=137134517&issue=FEUP-MEIC-DS-2025-26%7Cmadeinportugal.store%7C285) feature was consolidated and fully integrated into the product page, completing the end-to-end flow within frontend.madeinportugal.store. This allowed the feature to be validated in its real usage context inside MIPS, rather than as an isolated module.

The [“Not Interested” Button for AI Bundle Recommendations](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/462) behaviour was stabilized, resolving the refresh loop issues observed in Sprint 2 and ensuring consistent filtering of previously rejected suggestions.

In parallel, [Product Report Moderation](https://github.com/orgs/FEUP-MEIC-DS-2025-26/projects/16/views/1?filterQuery=2.1&pane=issue&itemId=139413196&issue=FEUP-MEIC-DS-2025-26%7Creport_product%7C2) functionality was almost finalized. The admin page allows viewing a list of reported products with the information currently available in the system, namely the product identifier, the report reason, and the current moderation status. Administrators can update the status of a report (e.g., archive, warning, ban), and these actions are logged internally as moderation metadata, supporting traceability and auditing.

Some acceptance criteria are not yet met. There is no detailed report view and access to the report list is not restricted to administrators, as role-based separation is not enforced, so report management is not exclusive to admins at this stage.