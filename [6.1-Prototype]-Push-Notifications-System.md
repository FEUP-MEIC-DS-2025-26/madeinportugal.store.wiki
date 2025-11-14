## 🌐 Overview

Our team is responsible for developing and testing the Push Notifications System for the Made in Portugal Store's platform.

The goal is to ensure that users (sellers, admins, and buyers) receive timely, relevant, and configurable notifications based on platform activity, even when they are outside the browser, through reliable and secure real-time and email updates.

The system must integrate with Jumpseller’s existing webhooks and other Microservices.

Repository: [https://github.com/FEUP-MEIC-DS-2025-26/prototype-push-notifications-6-1](https://github.com/FEUP-MEIC-DS-2025-26/prototype-6.1-push-notifications)

## 🛠️ Functionalities Overview

Our push notification system , in more detail , will cover the following points :

- [Push Notification System](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/44)
- [Email Notifications & Newsletter](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/29)
- [Website notifications for new messages](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/132)
- [Notification Delivery and Read Status](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/322)
- [Notification Delivery via WebSockets](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/329)
- [Notification Preferences Management](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/319)
- [Notification UI](https://github.com/FEUP-MEIC-DS-2025-26/madeinportugal.store/issues/331)

## ⛩️ System Architecture

The system is composed of four main services, each containerized and deployed via Docker Compose:

| Service | Description | Tech Stack | Dockerfile Path |
|----------|--------------|-------------|-----------------|
| **Backend** | Core API handling push notifications. | Go | `./backend/Dockerfile` |
| **Broker** | Routes messages to subscribers based on topics. | Go | `./middleware/Dockerfile` |
| **Frontend** | Web dashboard for monitoring notification delivery. | React | `./frontend/Dockerfile` |
| **Database** | Persistent storage for notifications. | PostgreSQL / CloudSQL | `./db/Dockerfile` |
| **IaC** | Each service is built and deployed using GC Artifact Registry, Docker Compose and Terraform.| Google Cloud Platform | `----------`|

<img width="700" height="371" alt="DS" src="https://github.com/user-attachments/assets/43355b80-1281-4d19-abc4-8b58b39b61dd" />



## 🔌 API Endpoints (Overview)

| Method | Endpoint | Handler Function | Description |
|--------|-----------|------------------|--------------|
| `GET` | `/:user_id/notifications` | `GetAllNotifications` | Retrieve all notifications for a user |
| `GET` | `/:user_id/notifications/unseen` | `GetUnseenNotifications` | Retrieve notifications which haven't been marked as seen |
| `PATCH` | `/:user_id/notifications/:notification_id/seen` | `MarkNotificationSeen` | Retrieve notifications which have been marked as seen |
| `GET` | `/:user_id/preferences` | `GetPreferences` | Retrieve user's notifications preferences |
| `PATCH` | `/:user_id/preferences` | `UpdatePreferences` | Update user's notifications preferences |

### Example Notification Object:

```json
[
    {
        "id": 3,
        "title": "Wishlist item is now available",
        "date": "2025-11-01",
        "user_id": 1
    }
]
```

## 🚀 Getting Started

### Prerequisites
- Docker
- Docker Compose
- Go ≥ 1.25.3
- Google Cloud (When not using locally)

---

### 1️⃣ Run Locally

To build and start all containers:

```bash
./rebuild.sh
```

### 2️⃣ Run on Google Cloud Run

**TODO**

## ℹ️ Additional Information:

**Group:** 61

**Members:**

- Ângelo Oliveira (up202207798)
- José Lopes (up202208288)
- Mário Araújo (up202208374)
- Pedro Marinho (up202206854)
- Sérgio Nossa (up202206856)

## ᯓ🏃🏻‍♀️‍➡️ Sprint 1

### ✍️ Review

### 🔄 Retrospective
#### What went well ?
#### What went wrong ?
#### What puzzles us ?
#### What are we going to do to improve?


