# 🧾 Admin Review Workflow

## 1. Purpose

The **Admin Review Workflow** governs how vendor applications are reviewed, verified, and approved (or rejected) by administrators.
It ensures transparent, auditable decisions while maintaining a smooth user experience for both producers and admins.

Admins are the key validators of authenticity, compliance, and Fairtrade certification integrity.

---

## 2. Objectives

* Provide admins with a **clear overview** of all pending vendor applications.
* Enable efficient **review, approval, or rejection** with supporting context.
* Ensure **all actions trigger notifications** to producers automatically.
* Maintain a secure and auditable **verification trail**.
* Facilitate faster, consistent decision-making with fewer manual steps.

---

## 3. User Roles

| Role         | Responsibilities                                             |
| ------------ | ------------------------------------------------------------ |
| **Admin**    | Reviews vendor applications, updates statuses, adds comments |
| **Producer** | Receives status updates and feedback                         |
| **System**   | Sends notifications and logs all admin actions               |

---

## 4. Workflow Diagram

```text
[Admin Dashboard]
       ↓
Views all Pending Applications
       ↓
Clicks on one Application
       ↓
Reads Business Info + Certification Documents
       ↓
Checks Fairtrade Certificate (download or verify link)
       ↓
Chooses Action:
   → Approve
   → Reject
   → Request More Info
       ↓
System updates status in DB
       ↓
Email notification sent to Producer
```

---

## 5. Application Review States

| State                    | Description               | Admin Action                        |
| ------------------------ | ------------------------- | ----------------------------------- |
| **Pending Verification** | Awaiting admin review     | Application appears in review queue |
| **Under Review**         | Actively being reviewed   | Admin marks as in progress          |
| **Approved**             | Verified and accepted     | Admin approves application          |
| **Rejected**             | Declined after review     | Admin rejects and adds reason       |
| **Info Requested**       | Admin needs clarification | Admin sends feedback request        |

---

## 6. Admin Interface Components

| Component                 | Description                                                          |
| ------------------------- | -------------------------------------------------------------------- |
| **ApplicationList.tsx**   | Displays all applications with filters (Pending, Under Review, etc.) |
| **ApplicationDetail.tsx** | Shows full profile info, impact story, and uploaded files            |
| **DocumentViewer.tsx**    | Preview or download uploaded certifications                          |
| **ActionButtons.tsx**     | Approve, Reject, or Request More Info                                |
| **CommentsPanel.tsx**     | Admin internal notes and messages to producer                        |
| **StatusBadge.tsx**       | Visual indicator of application status                               |
| **TimelineView.tsx**      | Shows history of changes and actions                                 |

---

## 7. Review Actions

| Action           | Description                | Outcome                   |
| ---------------- | -------------------------- | ------------------------- |
| **Approve**      | Vendor passes verification | Status → “Approved”       |
| **Reject**       | Vendor fails verification  | Status → “Rejected”       |
| **Request Info** | More documentation needed  | Status → “Info Requested” |
| **Reassign**     | Assign to another admin    | Internal admin action     |

---

## 8. Notifications & Emails

| Trigger                 | Subject                                       | Recipient | Message Summary       |
| ----------------------- | --------------------------------------------- | --------- | --------------------- |
| Status = Under Review   | “Your application is under review”            | Producer  | Review has started    |
| Status = Approved       | “Welcome! You’re now a verified vendor”       | Producer  | Approved, next steps  |
| Status = Rejected       | “Update on your vendor application”           | Producer  | Rejection with reason |
| Status = Info Requested | “Additional info needed for your application” | Producer  | Follow-up request     |

