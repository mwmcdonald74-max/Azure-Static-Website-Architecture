# Host a Static Website on Microsoft Azure with Blob Storage

> **Azure Static Website Deployment Video**
https://www.loom.com/share/b4c4582e6f1340479a11487a188950cf

> **Author:** Mathew McDonald
>
> **Service Focus:** Azure Blob Storage — Static Website Hosting
>
> **Deployment Model:** Serverless / Platform-as-a-Service (PaaS)
>
> **Target Environment:** Microsoft Azure (`East US`)

---

## Executive Summary

Organizations frequently over-provision infrastructure for lightweight web workloads—paying for continuous virtual machine compute, operating system patching, and web server maintenance just to serve static HTML, CSS, and JavaScript assets.

This repository provides a **production-aligned reference architecture and step-by-step deployment runbook** for hosting public-facing static web applications natively on **Microsoft Azure Blob Storage**. By shifting from traditional Infrastructure-as-a-Service (IaaS) servers to a serverless, storage-backed delivery model, businesses achieve:

- **Zero Server Maintenance:** No operating systems, IIS/Nginx runtimes, or security patches to manage.
- **Sub-Dollar Operating Costs:** Pay strictly for consumed storage (pennies per gigabyte) and read transactions rather than idle 24/7 compute capacity.
- **Built-In TLS & High Availability:** Automatic HTTPS encryption via Azure-managed certificates and enterprise-grade storage replication.

---

## Solution Architecture

![Solution Architecture](Image.jpeg)

### Request & Data Flow

1. **Client Ingress (HTTPS):** End users navigate to the dedicated Azure Static Website endpoint (`https://<account-name>.z13.web.core.windows.net/`).
2. **Routing & Request Resolution:** Azure's storage web-serving layer intercepts incoming `GET` requests, automatically resolving root path traffic (`/`) to `index.html` and gracefully routing invalid paths to `404.html`.
3. **Isolated Content Delivery:** Static assets are served directly from the reserved `$web` system container while keeping the primary Blob API endpoint (`*.blob.core.windows.net`) isolated from anonymous public enumeration.

---

## Architectural Decisions & Design Rationale (The "Why")

Every configuration parameter in this blueprint is selected to balance security, operational simplicity, and cost efficiency:

| **Component / Setting**      | **Selected Configuration**                             | **Architectural Rationale ("Why")**                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Compute / Hosting Layer**  | **Azure Blob Storage (Static Website)**                | **Eliminates Compute Overhead:** Traditional web servers (Azure VMs or App Service Plans) incur fixed hourly costs regardless of traffic. Static website hosting on Blob Storage scales elastically on demand with zero idle compute spend.                                                                                                                                                                              |
| **Governance Boundary**      | **Dedicated Resource Group (`rg-lab01-<identifier>`)** | **Lifecycle & Blast Radius Control:** Isolating resources within a dedicated Resource Group establishes clear Role-Based Access Control (RBAC) boundaries, simplifies cost attribution, and enables clean single-action environment teardown.                                                                                                                                                                            |
| **Storage Performance Tier** | **Standard (General-Purpose v2)**                      | **Cost-Optimized I/O:** Static web assets are read-heavy and lightweight. The *Standard* tier delivers high throughput at a fraction of the cost of *Premium* all-SSD storage, which is reserved for ultra-low-latency transactional workloads.                                                                                                                                                                          |
| **Data Redundancy**          | **Locally-Redundant Storage (`LRS`)**                  | **Predictable Baseline Economics:** `LRS` maintains three synchronous copies of data within a single Azure data center in `East US`. For static code artifacts backed by Git version control, `LRS` avoids unnecessary cross-region replication fees while protecting against local hardware failure. *(Mission-critical production environments requiring regional failover can upgrade seamlessly to `ZRS` or `GRS`.)* |
| **Storage Container**        | **System-Managed `$web` Container**                    | **Principle of Least Privilege:** Activating static hosting provisions the `$web` container automatically. Public read access is scoped strictly to web requests through the web endpoint without exposing administrative storage containers.                                                                                                                                                                            |

---

## Repository Structure

```other
├── images/
│   └── lab01-architecture-diagram.jpg   # Solution architecture & traffic flow diagram
├── src/
│   └── index.html                       # Sample static web application payload
└── README.md                            # Client-facing architecture & deployment runbook
```

---

## Prerequisites & Governance Standards

### Environment Requirements

- **Azure Subscription:** Active Microsoft Azure subscription with `Contributor` or `Owner` RBAC permissions.
- **Workstation Tooling:** Modern web browser and a code/text editor (e.g., VS Code).

### Resource Naming Convention

To maintain enterprise hygiene and avoid global DNS collisions across Azure, adhere to the following naming standard (replace `<identifier>` with your lowercase project or client identifier):

| **Azure Resource**    | **Naming Standard**     | **Example**       | **Validation Constraints**                                                                                                    |
| --------------------- | ----------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Resource Group**    | `rg-lab01-<identifier>` | `rg-lab01-mathew` | Alphanumeric, hyphens, and underscores permitted.                                                                             |
| **Deployment Region** | `East US`               | `(US) East US`    | Co-locates governance metadata and storage resources to eliminate cross-region latency.                                       |
| **Storage Account**   | `stlab01<identifier>`   | `stlab01mathew`   | **Globally unique across Azure.** 3–24 characters; **lowercase letters and numbers only** (no hyphens or special characters). |

---

## Deployment Runbook

### Phase 1: Provision the Governance Boundary (Resource Group)

1. Authenticate to the [Microsoft Azure Portal](https://portal.azure.com).
2. Search for **Resource groups** in the global search bar and select **+ Create**.
3. Configure the **Basics** blade:
    - **Subscription:** Select your target Azure subscription.
    - **Resource group:** `rg-lab01-<identifier>`
    - **Region:** `(US) East US`
1. Select **Review + create**, confirm validation succeeds, and click **Create**.

> **Why:** Azure Resource Manager (ARM) enforces Resource Group containment for all resources to guarantee unified tagging, policy enforcement, and single-step lifecycle management.

---

### Phase 2: Provision the Storage Infrastructure

1. Search for **Storage accounts** in the global search bar and select **+ Create**.
2. Configure the **Basics** blade:
    - **Subscription:** Select your target Azure subscription.
    - **Resource group:** `rg-lab01-<identifier>`
    - **Storage account name:** `stlab01<identifier>` *(e.g., `stlab01mathew`)*
    - **Region:** `(US) East US`
    - **Performance:** `Standard`
    - **Redundancy:** `Locally-redundant storage (LRS)`
1. Select **Review + create**, wait for ARM validation to pass, and click **Create**.
2. Once deployment completes (~30 seconds), select **Go to resource**.

> **Why:** Because the storage account name forms the public DNS subdomain (`<account-name>.web.core.windows.net`), Azure enforces strict DNS-compliant naming and global uniqueness.

---

### Phase 3: Enable Static Website Hosting

1. Within the Storage Account navigation menu, locate the **Data management** section and select **Static website**.
2. Switch **Static website** from `Disabled` to **Enabled**.
3. Define the routing configuration:
    - **Index document name:** `index.html` *(case-sensitive)*
    - **Error document path:** `404.html`
1. Click **Save**.
2. **Record the Primary Endpoint:** Copy the generated **Primary endpoint** URL (e.g., `https://stlab01mathew.z13.web.core.windows.net/`). This is the live public URL for the application.

> **Why:** Enabling this feature activates Azure's managed web-serving front end (`.web.core.windows.net`) and automatically creates the reserved `$web` blob container.

---

### Phase 4: Prepare & Deploy the Web Payload

1. Create a local file at `src/index.html` using the baseline markup below:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cloud Hosted Static Site</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            text-align: center;
            margin-top: 50px;
            background-color: #f0f0f0;
            color: #333333;
        }
        h1 {
            color: #0078d4;
        }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: Mathew McDonald</p>
</body>
</html>
```

1. Return to your Storage Account in the Azure Portal.
2. Under **Data storage**, select **Containers** and open the **`$web`** container.
3. Select **Upload**, choose your local `index.html` file, and click **Upload**.

> **Why:** Only objects stored inside `$web` are exposed through the static website endpoint. Any other containers in the storage account remain private by default.

---

## Operational Verification

Validate end-to-end availability and TLS termination:

1. Open an incognito/private browser session to ensure a clean cache state.
2. Navigate to the **Primary endpoint** URL captured in Phase 3.
3. **Acceptance Criteria:**
    - Browser confirms a valid HTTPS connection (Azure-managed TLS certificate).
    - The page renders the styled **"Hello from the Cloud!"** landing page with zero `404` or `403` errors.

*(Optional CLI Smoke Test)*:

```bash
curl -I https://stlab01<identifier>.z13.web.core.windows.net/
# Expected: HTTP/1.1 200 OK | Content-Type: text/html
```

---

## Operations & Troubleshooting Matrix

| **Observed Issue**                               | **Underlying Cause**                                                                                   | **Corrective Action**                                                                                                                   |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| **`404 - The requested content does not exist`** | Case-sensitivity mismatch or incorrect target container. Azure Blob paths are strictly case-sensitive. | Confirm the file is uploaded directly into **`$web`** and named strictly lowercase `index.html` (not `Index.html` or `index.html.txt`). |
| **`Storage account name is already taken`**      | Global DNS namespace collision across Azure tenants.                                                   | Append a unique numeric suffix to the storage account name (e.g., `stlab01mathew01`).                                                   |
| **Browser renders raw HTML source code**         | Incorrect MIME type (`Content-Type`) assigned during upload.                                           | Open `$web` → select `index.html` → **Properties** → update **Content-Type** to `text/html` and click **Save**.                         |

---

## Environment Decommissioning (Cleanup)

To eliminate ongoing storage costs once evaluation or client demonstration is complete:

1. Navigate to **Resource groups** in the Azure Portal.
2. Select **`rg-lab01-<identifier>`**.
3. Click **Delete resource group**, type the Resource Group name to confirm deletion, and select **Delete**.

> **Why:** Deleting the parent Resource Group cascades deletion across the Storage Account, `$web` container, and all hosted assets, ensuring zero orphaned cloud resources remain.  ---
>
> ### Production Enhancement Roadmap (Next Steps for Clients)  When transitioning this reference pattern into a high-traffic enterprise production workload, consider layering on the following Azure services:
>
> * **Custom Domain & Managed SSL:** Map a corporate domain (`www.yourdomain.com`) via `CNAME` record with free Azure-managed TLS certificates.
> * **Azure Front Door / CDN:** Place **Azure Front Door** in front of the storage endpoint to cache assets at global edge locations, enforce Web Application Firewall (WAF) rules, and enable automatic HTTP-to-HTTPS redirection.
> * **CI/CD Automation:** Automate deployments to the `$web` container using **GitHub Actions** (`azure/cli` or `az storage blob upload-batch`) on every push to `main`.

