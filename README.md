# 🐳 WordPress on OpenShift — Manual Deployment without Helm  
**Individual Project, DevOps 24**  
📍 **Topic:** Manual Deployment of WordPress + MariaDB on OpenShift  
👩‍💻 **Author:** Maria Vulcu  

---

## 🎯 Project Goal

After completing the group project where we deployed WordPress using a **Helm chart**,  
I wanted to take it one step further and **deploy the entire infrastructure manually**,  
using only YAML manifests and OpenShift CLI tools.

My goals were to:
- Understand how components in OpenShift actually communicate with each other;  
- See what Helm does under the hood;  
- Test how complex it is to build a working system *without automation*.  

In other words — *not just to click “Deploy”, but to truly understand why it works.*

---

## 🧱 Architecture Overview

````text
    🌍 Internet
         │
         ▼

╔═════════════════════════╗
║OpenShift Router / Route ║
╚═════════════════════════╝
│
▼
┌──────────────────────┐
│ Service: wordpress   │
└──────────────────────┘
│                   │
▼                   ▼
┌────────────────┐  ┌────────────────┐
│ Pod: WordPress │  │ Pod: MariaDB   │
└────────────────┘  └────────────────┘
│                   │
▼                   ▼
PVC: wp-data        PVC: db-data
`````

---

## ⚙️ Infrastructure Structure

All resources were created **manually** and described as **YAML manifests** —
following the *Infrastructure as Code* (IaC) approach.

| Component     | File                        | Purpose                                                |
| :------------ | :-------------------------- | :----------------------------------------------------- |
| Database      | `mariadb-deployment.yaml`   | Defines the Pod using `bitnami/mariadb:latest`         |
|               | `mariadb-service.yaml`      | Internal Service for WordPress connection              |
|               | `mariadb-pvc.yaml`          | PersistentVolumeClaim for database storage             |
|               | `mariadb-secret.yaml`       | Stores database credentials (user, password, database) |
| Application   | `wordpress-deployment.yaml` | Defines the WordPress Pod                              |
|               | `wordpress-service.yaml`    | Internal Service for WordPress                         |
|               | `wordpress-pvc.yaml`        | PersistentVolumeClaim for uploads and configs          |
| Public access | `wordpress-route.yaml`      | Route exposing WordPress externally                    |

---

## 💡 Why I Didn’t Use Helm

| Approach                    | Pros                                                                                                | Cons                                                              |
| :-------------------------- | :-------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------- |
| **Helm chart**              | Fast setup, auto-generates PVCs, Secrets, Services, and Routes.                                     | Hides logic and dependencies — harder to learn the system itself. |
| **Manual YAML (my choice)** | Full control and transparency; helps to deeply understand Kubernetes concepts; easily customizable. | Requires more effort and precision.                               |

Helm is great for automation,
but it abstracts away the details that define how the system *actually works*.

By writing every YAML manually, I could see the relationships between Deployments, Services, PVCs, and Routes — step by step.

---

## 🧩 Implementation Steps

### 1. Create Namespace

```bash
oc new-project mashav-dev
```

---

### 2. Deploy MariaDB

* Image: `bitnami/mariadb:latest`
* Environment variables:

  ```
  MARIADB_DATABASE=wordpress
  MARIADB_USER=wpuser
  MARIADB_PASSWORD=wppass
  MARIADB_ROOT_PASSWORD=rootpass
  ```
* Service exposed on port `3306`
* PVC attached at `/bitnami/mariadb`

Check pod status:

```bash
oc get pods
```

Result:

```
mariadb-67944c5d6f-tkgsv   1/1   Running
```

---

### 2.5. Create Secret for Database Credentials

Before deploying WordPress, create a Secret for database connection:

```bash
oc apply -f mariadb-secret.yaml
```

or create manually via OpenShift Console:

```
username = wpuser
password = wppass
database = wordpress
```

This Secret is referenced by both MariaDB and WordPress Deployments.

---

### 3. Deploy WordPress

* Image: `bitnami/wordpress:latest`
* Connection environment variables:

  ```
  WORDPRESS_DATABASE_HOST=mariadb
  WORDPRESS_DATABASE_USER=wpuser
  WORDPRESS_DATABASE_PASSWORD=wppass
  WORDPRESS_DATABASE_NAME=wordpress
  ```
* Container listens on port `8080`
* PVC attached at `/bitnami/wordpress`

Pod status:

```
wordpress-6fdf65bc59-rv8qs   1/1   Running
```

---

### 4. Service and Route

Service:

```yaml
ports:
  - port: 80
    targetPort: 8080
type: ClusterIP
```

Route:

```yaml
spec:
  host: wordpress-mashav-dev.apps.rm2.thpm.p1.openshiftapps.com
  to:
    kind: Service
    name: wordpress
  port:
    targetPort: http
```

Site became available at:
👉 **[https://wordpress-mashav-dev.apps.rm2.thpm.p1.openshiftapps.com](https://wordpress-mashav-dev.apps.rm2.thpm.p1.openshiftapps.com)**
*(TLS optional if Route configuration includes a certificate.)*

---

## 🧠 Troubleshooting and Solutions

| Issue                             | Cause                                              | Solution                                     |
| :-------------------------------- | :------------------------------------------------- | :------------------------------------------- |
| `CrashLoopBackOff` for WordPress  | Missing `WORDPRESS_DATABASE_PASSWORD` env variable | Added it manually to the YAML.               |
| Route “Application not available” | Mismatched targetPort (`8080` vs `80`)             | Fixed to `targetPort: http`.                 |
| Mobile site not loading           | TLS not enabled                                    | Added optional Route with TLS configuration. |

All issues were resolved by editing YAML manifests directly —
demonstrating the **Infrastructure as Code** principle in action.

---

## 🧭 Working in OpenShift Developer Sandbox

I really enjoyed working in **Red Hat OpenShift Developer Sandbox**.
It combines both the **intuitive graphical interface** and a **powerful built-in terminal** — perfect for real DevOps practice.

* In the GUI, I could clearly see all **Pods, PVCs, Routes, and Services**, their status, and relationships.
* In the terminal, I could execute commands like `oc get pods`, `oc logs`, `kubectl describe`, check live logs, and inspect configurations.
* This dual environment (GUI + CLI) made it possible to *experiment, debug, and learn in real time*.

Even without deploying a local cluster, it felt like a genuine hands-on Kubernetes setup —
I could watch pods starting, routes being created, and see where configuration issues appeared.

> 🧩 The Sandbox proved to be an **excellent environment** for learning, debugging, and testing infrastructure behavior safely.

---

## ✅ Results

| Component                      | Status        |
| :----------------------------- | :------------ |
| Pod: MariaDB                   | 🟢 Running    |
| Pod: WordPress                 | 🟢 Running    |
| PVCs                           | 💾 Bound      |
| Services                       | 🔗 Active     |
| Route                          | 🌐 Accessible |
| Data persistence after restart | ✅ Verified    |

After deleting and recreating the WordPress Pod,
all content remained intact — confirming that persistence worked correctly.

---

## 📚 What I Learned

* How **Pods, Services, PVCs, and Routes** interconnect in OpenShift.
* How to diagnose and resolve `CrashLoopBackOff` and `Pending` errors.
* Why Bitnami images are Kubernetes-friendly (non-root, configurable, environment-ready).
* How Routes expose internal services externally.
* The importance of YAML documentation for reproducibility.
* And how valuable it is to have both **visual tools and terminal access** — learning becomes much deeper and more dynamic.

---

## ⚖️ Reflection

Helm is perfect for automation and CI/CD,
but manual setup teaches how the **DevOps architecture truly works**.

By building it manually, I saw:

* What exactly a Helm chart generates under the hood;
* How dependencies between components are configured;
* How OpenShift behaves under restarts and configuration changes.

Now I not only know *how to deploy*, but I also understand *why it works* —
and the OpenShift Developer Sandbox became the ideal environment
for experimenting, observing, and gaining practical insight into Kubernetes.

---

## 🌐 Demo

📄 **URL:** [https://wordpress-mashav-dev.apps.rm2.thpm.p1.openshiftapps.com](https://wordpress-mashav-dev.apps.rm2.thpm.p1.openshiftapps.com)
📂 **Repository:** [GitHub – WordPressOpenShift](https://github.com/mvulcu/WordPressOpenShift)

💾 **Project Files:**

* mariadb-deployment.yaml
* mariadb-service.yaml
* mariadb-pvc.yaml
* mariadb-secret.yaml
* wordpress-deployment.yaml
* wordpress-service.yaml
* wordpress-pvc.yaml
* wordpress-route.yaml

---

## 📸 Screenshots

Below are key stages of deployment and verification in OpenShift:


<img width="1587" height="286" alt="image" src="https://github.com/user-attachments/assets/92e5b96b-dcbf-4e96-b972-33810c1af74d" />

<img width="1591" height="302" alt="image" src="https://github.com/user-attachments/assets/45433f9d-fd65-4600-8ab0-20042c4acd83" />

<img width="1593" height="343" alt="image" src="https://github.com/user-attachments/assets/da627b41-3635-443f-aab3-44ed1456effa" />

<img width="1366" height="261" alt="image" src="https://github.com/user-attachments/assets/a084ccd2-dfcb-4f8b-aa55-ccbe8c1dd898" />

<img width="1429" height="969" alt="image" src="https://github.com/user-attachments/assets/7a6ea3ba-5ac7-4220-8e68-f01d7ffaa659" />

<img width="1918" height="425" alt="image" src="https://github.com/user-attachments/assets/4336f028-bad0-49d7-964e-e01cd3a383d9" />

<img width="776" height="160" alt="image" src="https://github.com/user-attachments/assets/0a0754f8-4572-4ba3-834d-a3c580930795" />

<img width="1106" height="161" alt="image" src="https://github.com/user-attachments/assets/a0648c5e-b36c-4fa5-a2f9-8277f0424916" />

<img width="1094" height="96" alt="image" src="https://github.com/user-attachments/assets/ab276dbc-3060-44d5-b80b-390d608561ce" />

<img width="1246" height="113" alt="image" src="https://github.com/user-attachments/assets/d17d8288-e5c1-4424-bf73-4868d96538f2" />

<img width="959" height="167" alt="image" src="https://github.com/user-attachments/assets/fb2f206d-3cd9-4ccb-b5a8-a85dee226a04" />

<img width="921" height="78" alt="image" src="https://github.com/user-attachments/assets/163d496e-4f56-4931-be58-67832abfc893" />



---

🖊️ *Maria Vulcu — DevOps 24, Lernia YH*
📅 *November 2025*
