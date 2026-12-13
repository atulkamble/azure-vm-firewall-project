# Azure Firewall – Basic Hands-on Lab

## 1. Objective

- Create an Ubuntu Virtual Machine.
- Deploy Azure Firewall.
- Allow access to `example.com`.
- Block access to `www.wikipedia.org`.
- Test using the `curl` command.

**Duration:** 30–45 minutes  
**Mode:** Azure Portal  
**Difficulty:** Beginner

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[Ubuntu VM<br/>10.0.2.4] --> B[Route Table<br/>0.0.0.0/0]
    B --> C[Azure Firewall<br/>10.0.1.4]
    C -->|Allow| D[example.com]
    C -->|Deny| E[www.wikipedia.org]

    style A fill:#bfdbfe,color:#111
    style C fill:#fbbf24,color:#111
    style D fill:#bbf7d0,color:#111
    style E fill:#fecaca,color:#111
```

*IP addresses are illustrative.*

## 3. Create Resource Group

Navigate to **Azure Portal → Resource Groups → Create**.

| Setting | Value |
|---|---|
| Resource Group | `rg-firewall` |
| Region | Central India |

## 4. Create Virtual Network

Navigate to **Virtual Networks → Create**.

| Setting | Value |
|---|---|
| Name | `vnet-firewall` |
| Address Space | `10.0.0.0/16` |

Create two subnets.

| Subnet Name | Address Range |
|---|---|
| AzureFirewallSubnet | `10.0.1.0/26` |
| WorkloadSubnet | `10.0.2.0/24` |

**Note:** The name `AzureFirewallSubnet` is mandatory.

## 5. Create Virtual Machine

Navigate to **Virtual Machines → Create**.

| Setting | Value |
|---|---|
| VM Name | `vm-linux` |
| Image | Ubuntu 22.04 LTS |
| Size | Standard_B2s |
| Username | azureuser |
| Authentication | SSH Public Key |
| Virtual Network | vnet-firewall |
| Subnet | WorkloadSubnet |
| Public IP | None |
| Inbound Ports | None |

Click **Review + Create → Create**.

## 6. Create Azure Firewall

Navigate to **Firewalls → Create**.

| Setting | Value |
|---|---|
| Name | `myfirewall` |
| Region | Central India |
| Firewall SKU | Standard |
| Management | Firewall Policy |
| Firewall Policy | Create new – `mypolicy` |
| Virtual Network | vnet-firewall |
| Public IP | Create new – `firewall-pip` |

Click **Review + Create → Create**.

After deployment, open **Firewall → Overview** and copy the private IP address.

Example:

```text
10.0.1.4
```

## 7. Create Firewall Rules

Navigate to **Firewall Policies → mypolicy → Rule collection groups**.

### Rule 1 – Allow Website

Add an **Application Rule Collection**.

| Setting | Value |
|---|---|
| Collection Name | Allow-Websites |
| Priority | 200 |
| Action | Allow |
| Rule Collection Group | DefaultApplicationRuleCollectionGroup |
| Rule Name | Allow-Example |
| Source Type | IP Address |
| Source | `10.0.2.0/24` |
| Protocol | HTTP:80, HTTPS:443 |
| Destination Type | FQDN |
| Destination | `example.com` |

### Rule 2 – Allow VM Run Command

Add a **Network Rule Collection** so that Azure VM Run Command can return its results.

| Setting | Value |
|---|---|
| Collection Name | Allow-Azure |
| Priority | 100 |
| Action | Allow |
| Rule Collection Group | DefaultNetworkRuleCollectionGroup |
| Rule Name | Allow-Management |
| Source | `10.0.2.0/24` |
| Protocol | TCP |
| Destination Type | Service Tag |
| Destination | AzureCloud |
| Destination Port | 443 |

For this basic lab, Wikipedia will be blocked automatically by the default deny behavior because no matching allow rule exists.

## 8. Create Route Table

Navigate to **Route Tables → Create**.

| Setting | Value |
|---|---|
| Name | `rt-firewall` |
| Region | Central India |

### Add Route

Open **rt-firewall → Routes → Add**.

| Setting | Value |
|---|---|
| Route Name | Internet-Route |
| Destination Type | IP Addresses |
| Destination CIDR | `0.0.0.0/0` |
| Next Hop Type | Virtual Appliance |
| Next Hop Address | Actual firewall private IP |

### Associate Subnet

Navigate to **Subnets → Associate**.

- Virtual Network – `vnet-firewall`
- Subnet – `WorkloadSubnet`

Click **OK**.

## 9. Test Azure Firewall

Navigate to **VM → Operations → Run command → RunShellScript**.

### Check Private IP

```bash
hostname -I
```

### Test Allowed Website

```bash
curl -I --max-time 15 https://example.com
```

Expected output:

```text
HTTP/2 200
```

### Test Blocked Website

```bash
curl --max-time 15 http://www.wikipedia.org
```

Expected output:

```text
Action: Deny. Reason: No rule matched.
```

### Test Results

| Website | Expected Status |
|---|---|
| example.com | ✅ Allowed |
| www.wikipedia.org | ❌ Blocked |

## 10. Practice Task

Modify the existing application rule to include `www.wikipedia.org` as an additional destination.

Run again:

```bash
curl -I --max-time 15 https://www.wikipedia.org
```

Now Wikipedia should be accessible.

## 11. Cleanup

Open Azure Cloud Shell and execute:

```bash
az group delete --name rg-firewall --yes --no-wait
```

⚠️ **Azure Firewall is a chargeable service. Delete the dedicated lab resource group after practice.**

## Points to Remember

| Component | Purpose |
|---|---|
| Azure Firewall | Filters network traffic |
| Application Rule | Allows or blocks websites |
| Network Rule | Allows or blocks IPs and ports |
| Route Table | Directs traffic through firewall |
| `0.0.0.0/0` | Default IPv4 route |
| Port 80 | HTTP |
| Port 443 | HTTPS |
| Default Deny | Blocks unmatched traffic |
