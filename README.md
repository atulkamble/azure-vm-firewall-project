# Azure Firewall – Basic Hands-on Lab

## Introduction to Azure Firewall

**Azure Firewall** is a managed network security service that allows or denies traffic routed through it. It is **stateful**, which means it tracks connections and automatically permits replies to allowed requests.

This beginner lab uses the **Standard** tier. Azure Firewall Basic is a separate pricing and feature tier.

### Why use Azure Firewall?

- **Control internet access.** Allow a VM to reach approved websites and deny unmatched requests by default.
- **Manage rules centrally.** Apply a shared firewall policy to traffic from multiple subnets.
- **Investigate connectivity issues.** Enable diagnostic logs to see which connections the firewall allowed or denied.

### Supported protocols and common ports

| Rule type | Protocol | Common destination port | Example use |
|---|---|---|---|
| Network | TCP | 22 | SSH access to a server |
| Network | UDP | 53 | DNS queries |
| Network | ICMP | No ports | Ping between hosts |
| Application | HTTP | 80 | Filter unencrypted web requests by hostname |
| Application | HTTPS | 443 | Filter encrypted web connections by hostname |
| Application | MSSQL | 1433 | Allow connections to a named SQL server |

These are example ports. Network rules can match other ports or use **Any** for the IP protocol. Application rules can match a fully qualified domain name (FQDN) such as `example.com`.

**How this lab works.** The route table sends the VM’s internet traffic to Azure Firewall. An application rule allows `example.com`. The initial request to `www.wikipedia.org` matches no allow rule, so the firewall denies it. You then allow Wikipedia and repeat the test.

> **Why rule order matters** — Azure Firewall evaluates network rules before application rules. A network rule allowing TCP port 443 to every destination would let HTTPS traffic bypass the website restrictions.

**Microsoft Learn** · [Features by tier](https://learn.microsoft.com/en-us/azure/firewall/features-by-sku) · [Rule processing](https://learn.microsoft.com/en-us/azure/firewall/rule-processing)

## 1. Objective

- Create an Ubuntu Virtual Machine.
- Deploy Azure Firewall.
- Allow access to `example.com`.
- Block access to `www.wikipedia.org`.
- Test using the `curl` command.

**Duration:** 30–45 minutes  
**Mode:** Azure Portal or Azure CLI (Bash)  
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

<a id="azure-cli-walkthrough"></a>

**Choose one method** and follow it through steps 3–10. Each step shows the portal instructions first, followed by the equivalent CLI commands. Both methods share cleanup in step 11.

For CLI, open Azure Cloud Shell in Bash, or run `az login` locally first. Keep the same session and stop if any command fails. Azure Firewall Standard, the public IP and the VM incur charges. Use a fresh resource group and complete step 11 even if the lab fails.

## 3. Create the resource group

### Azure Portal

Navigate to **Azure Portal → Resource Groups → Create**.

| Setting | Value |
|---|---|
| Resource Group | `rg-firewall` |
| Region | Central India |

Use a new group dedicated to this lab.

### Azure CLI (Bash)

```bash
az account show --query '{subscription:name,id:id}' -o table
# To switch subscriptions, run az account set --subscription "<subscription-id>"
az extension add --name azure-firewall --upgrade

rg=rg-firewall
loc=centralindia
vnet=vnet-firewall
vm=vm-linux
fw=myfirewall
policy=mypolicy
src=10.0.2.0/24
az group exists --name "$rg"
```

Continue only if the result is **false**. Otherwise change `rg` to an unused name and check again.

```bash
az group create -n "$rg" -l "$loc"
```

## 4. Create the virtual network and subnets

### Azure Portal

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

### Azure CLI (Bash)

```bash
az network vnet create -g "$rg" -n "$vnet" -l "$loc" \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name AzureFirewallSubnet --subnet-prefixes 10.0.1.0/26
az network vnet subnet create -g "$rg" --vnet-name "$vnet" \
  -n WorkloadSubnet --address-prefixes "$src"
```

## 5. Create the firewall policy and rules

### Azure Portal

Go to **Firewall Policies → Create**. Select `rg-firewall`, Central India and the Standard tier. Name the policy `mypolicy` and complete deployment.

Navigate to **Firewall Policies → mypolicy → Rule collection groups**.

#### Rule 1 – Allow Website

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

#### Rule 2 – Allow VM Run Command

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

### Azure CLI (Bash)

Use one custom group for both collections. The AzureCloud rule permits HTTPS to a broad range of Azure addresses for VM management. Keep it scoped to this lab.

```bash
az network firewall policy create -g "$rg" -n "$policy" -l "$loc" --sku Standard
az network firewall policy rule-collection-group create \
  -g "$rg" --policy-name "$policy" -n LabRules --priority 300

collection=(-g "$rg" --policy-name "$policy" --rule-collection-group-name LabRules)
az network firewall policy rule-collection-group collection add-filter-collection \
  "${collection[@]}" -n Allow-Azure --collection-priority 100 \
  --action Allow --rule-name Allow-Management --rule-type NetworkRule \
  --source-addresses "$src" --ip-protocols TCP \
  --destination-addresses AzureCloud --destination-ports 443

az network firewall policy rule-collection-group collection add-filter-collection \
  "${collection[@]}" -n Allow-Websites --collection-priority 200 \
  --action Allow --rule-name Allow-Example --rule-type ApplicationRule \
  --source-addresses "$src" --protocols Http=80 Https=443 --target-fqdns example.com
```

## 6. Deploy Azure Firewall

### Azure Portal

Navigate to **Firewalls → Create**.

| Setting | Value |
|---|---|
| Name | `myfirewall` |
| Region | Central India |
| Firewall SKU | Standard |
| Management | Firewall Policy |
| Firewall Policy | Select existing – `mypolicy` |
| Virtual Network | vnet-firewall |
| Public IP | Create new – `firewall-pip` |

Click **Review + Create → Create**.

After deployment, open **Firewall → Overview** and copy the private IP address.

Example:

```text
10.0.1.4
```

### Azure CLI (Bash)

```bash
az network public-ip create -g "$rg" -n firewall-pip -l "$loc" \
  --sku Standard --allocation-method Static
policy_id=$(az network firewall policy show -g "$rg" -n "$policy" --query id -o tsv)
az network firewall create -g "$rg" -n "$fw" -l "$loc" \
  --sku AZFW_VNet --tier Standard --firewall-policy "$policy_id" \
  --vnet-name "$vnet" --conf-name fw-config --public-ip firewall-pip

fw_ip=$(az network firewall show -g "$rg" -n "$fw" \
  --query 'ipConfigurations[0].privateIPAddress' -o tsv)
echo "$fw_ip"
```

Confirm the address belongs to `10.0.1.0/26` before continuing.

## 7. Route workload traffic through the firewall

### Azure Portal

Navigate to **Route Tables → Create**.

| Setting | Value |
|---|---|
| Name | `rt-firewall` |
| Region | Central India |

#### Add Route


## 2. Check Route Table

Navigate to **Route Tables → Your Route Table → Routes**.

| Parameter | Required value |
|---|---|
| Route name | Default-Internet |
| Address prefix | `0.0.0.0/0` |
| Next hop type | Virtual appliance |
| Next hop address | Actual Azure Firewall private IP |

Under **Subnets**, verify that `10.0.2.0/24` is associated.

Do not associate this route table with `AzureFirewallSubnet`.


Open **rt-firewall → Routes → Add**.

| Setting | Value |
|---|---|
| Route Name | Internet-Route |
| Destination Type | IP Addresses |
| Destination CIDR | `0.0.0.0/0` |
| Next Hop Type | Virtual Appliance |
| Next Hop Address | Actual firewall private IP |

#### Associate Subnet

Navigate to **Subnets → Associate**.

- Virtual Network – `vnet-firewall`
- Subnet – `WorkloadSubnet`

Click **OK**.

### Azure CLI (Bash)

```bash
az network route-table create -g "$rg" -n rt-firewall -l "$loc"
az network route-table route create -g "$rg" --route-table-name rt-firewall \
  -n Internet-Route --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance --next-hop-ip-address "$fw_ip"
az network vnet subnet update -g "$rg" --vnet-name "$vnet" \
  -n WorkloadSubnet --route-table rt-firewall
```

## 8. Create the private Ubuntu VM

### Azure Portal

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

### Azure CLI (Bash)

```bash
az vm create -g "$rg" -n "$vm" -l "$loc" --image Ubuntu2204 \
  --size Standard_B2s --admin-username azureuser --generate-ssh-keys \
  --vnet-name "$vnet" --subnet WorkloadSubnet --public-ip-address "" --nsg-rule NONE
```

## 9. Verify routing and test website access

### Azure Portal

Navigate to **VM → Operations → Run command → RunShellScript**.

#### Check Private IP

```bash
hostname -I
```

#### Test Allowed Website

```bash
curl -I --max-time 15 https://example.com
```

Expected output:

```text
HTTP/2 200
```

#### Test Blocked Website

```bash
curl --max-time 15 http://www.wikipedia.org
```

Expected output:

```text
Action: Deny. Reason: No rule matched.
```

#### Test Results

| Website | Expected Status |
|---|---|
| example.com | ✅ Allowed |
| www.wikipedia.org | ❌ Blocked |

### Azure CLI (Bash)

```bash
nic=$(az vm show -g "$rg" -n "$vm" --query 'networkProfile.networkInterfaces[0].id' -o tsv)
az network nic show-effective-route-table --ids "$nic" -o table

test_firewall() {
  az vm run-command invoke -g "$rg" -n "$vm" --command-id RunShellScript \
    --scripts 'hostname -I
curl -sSI --max-time 15 https://example.com
curl -siS --max-time 15 http://www.wikipedia.org' \
    --query 'value[].message' -o tsv
}
test_firewall
```

Look for an **active** default route via the firewall, an HTTP success response from example.com and a firewall denial for Wikipedia. A timeout or DNS error alone does not prove the firewall blocked the request.

## 10. Allow Wikipedia and test again

### Azure Portal

Modify the existing application rule to include `www.wikipedia.org` as an additional destination.

Run again:

```bash
curl -I --max-time 15 https://www.wikipedia.org
```

Now Wikipedia should be accessible.

### Azure CLI (Bash)

To keep the original rule intact, add a separate collection so you can compare the same HTTP request before and after the change.

```bash
az network firewall policy rule-collection-group collection add-filter-collection \
  "${collection[@]}" -n Allow-Wikipedia --collection-priority 210 \
  --action Allow --rule-name Allow-Wiki --rule-type ApplicationRule \
  --source-addresses "$src" --protocols Http=80 Https=443 --target-fqdns www.wikipedia.org
test_firewall
```

After the policy propagates, expect a website response, often a redirect to HTTPS. Continue to cleanup.

## 11. Cleanup

In Bash, verify the group contains only lab resources before confirming deletion. For the portal method, open **Resource groups → rg-firewall → Delete resource group** and confirm the group name. Alternatively, use the following commands in Azure Cloud Shell.

```bash
rg=${rg:-rg-firewall}
az resource list -g "$rg" -o table
az group delete --name "$rg"
az group exists --name "$rg"  # Expect false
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
