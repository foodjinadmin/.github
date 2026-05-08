# Foodjin — Engineering Organization

> A food delivery platform built on a Node.js microservices backend, Azure infrastructure, and native Android & iOS apps.

---

## Repository Index

### 1. Infrastructure

| Repository | Tech | Purpose |
|---|---|---|
| [infra-azure](https://github.com/Foodjin/infra-azure) | Terraform | Azure cloud provisioning — AKS, ACR, MySQL, VNet, Storage |
| [nodejs_gateway](https://github.com/Foodjin/nodejs_gateway) | Node.js | API Gateway / reverse proxy routing all services |
| [nodejs_customer](https://github.com/Foodjin/nodejs_customer) | Node.js | Customer REST API backend |
| [nodejs_chef](https://github.com/Foodjin/nodejs_chef) | Node.js | Chef / Restaurant REST API backend |
| [nodejs_admin](https://github.com/Foodjin/nodejs_admin) | Node.js | Admin REST API backend |
| [foodjin-nodejs_delivery-partner](https://github.com/Foodjin/foodjin-nodejs_delivery-partner) | Node.js | Delivery partner REST API backend |
| [foodjin-nodejs_kitchen-partner](https://github.com/Foodjin/foodjin-nodejs_kitchen-partner) | Node.js | Kitchen partner REST API backend |
| [nodejs_socket](https://github.com/Foodjin/nodejs_socket) | Node.js + Socket.IO | Real-time events — order updates, live tracking |
| [nodejs_cron](https://github.com/Foodjin/nodejs_cron) | Node.js | Scheduled background jobs / cron tasks |
| [angularjs_admin](https://github.com/Foodjin/angularjs_admin) | Angular (TypeScript) | Admin web dashboard frontend |
| [database](https://github.com/Foodjin/database) | MySQL | Database backup archive |

---

### 2. WordPress Website

| Repository | Tech | Purpose |
|---|---|---|
| [wordpress](https://github.com/Foodjin/wordpress) | PHP / WordPress | Marketing and corporate website |

---

### 3. Foodjin App — Android (Customer)

| Repository | Tech | Purpose |
|---|---|---|
| [android_customer](https://github.com/Foodjin/android_customer) | Kotlin / Java (Gradle) | Customer-facing food ordering Android app |

---

### 4. Foodjin Partner App — Android

| Repository | Tech | Purpose |
|---|---|---|
| [android_partner](https://github.com/Foodjin/android_partner) | Kotlin / Java (Gradle) | Partner / restaurant-facing Android app |

---

### 5. Foodjin App — iOS (Customer)

| Repository | Tech | Purpose |
|---|---|---|
| [ios_customer](https://github.com/Foodjin/ios_customer) | Swift / CocoaPods | Customer-facing food ordering iOS app |

---

### 6. Foodjin Partner App — iOS

| Repository | Tech | Purpose |
|---|---|---|
| [ios_partner](https://github.com/Foodjin/ios_partner) | Swift / CocoaPods | Partner-facing iOS app |

---

### Design Assets

| Repository | Purpose |
|---|---|
| [ui-ux-design](https://github.com/Foodjin/ui-ux-design) | Figma mobile app design assets |

---

## Architecture

```
Azure (AKS · ACR · MySQL · VNet · Storage)
          |
    nodejs_gateway  <-- API Gateway
    |-- nodejs_customer
    |-- nodejs_chef
    |-- nodejs_admin
    |-- nodejs_delivery-partner
    +-- nodejs_kitchen-partner

nodejs_socket   <-- Real-time (Socket.IO)
nodejs_cron     <-- Background jobs

Clients:
  angularjs_admin  |  wordpress
  android_customer |  android_partner
  ios_customer     |  ios_partner
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Cloud | Microsoft Azure (AKS, ACR, MySQL, Blob Storage) |
| IaC | Terraform |
| Backend | Node.js (Express) |
| Real-time | Socket.IO |
| Admin UI | Angular (TypeScript) |
| Website | WordPress (PHP) |
| Android | Kotlin / Java (Gradle) |
| iOS | Swift (CocoaPods, Xcode) |
| CI/CD | GitLab CI |
| Code Quality | SonarQube |
| Containers | Docker |
| Orchestration | Kubernetes |

---

*Last updated: May 2026*
