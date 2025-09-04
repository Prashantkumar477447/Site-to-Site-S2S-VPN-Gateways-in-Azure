# Site-to-Site-S2S-VPN-Gateways-in-Azure
Perfect 👍 Let’s do this *entire Site-to-Site VPN lab in Azure manually* (step-by-step, using only the *Azure Portal UI). I’ll explain **where to click, what to select, and why* for every step so you won’t miss anything.

---

# 🌐 Site-to-Site VPN Lab in Azure (Manual Portal Setup)

We’ll build a *Site-to-Site IPsec VPN tunnel* between two VNets inside Azure (one simulating “On-Premises” and one representing “Azure Cloud”).

---

## 🔹 Step 1: Create Two Virtual Networks (VNets)

### 1. Create Azure-VNet

1. In Azure Portal → Search *Virtual Networks* → Click *Create*.
2. *Basics Tab*:

   * Subscription: Select your subscription.
   * Resource Group: Create a new one → VPN-Lab-RG.
   * Name: Azure-VNet
   * Region: Choose (e.g., East US).
3. *IP Addresses Tab*:

   * Address Space: 10.1.0.0/16
   * Add Subnet → Name: Azure-Subnet → Range: 10.1.1.0/24
4. *Review + Create* → Create.

### 2. Create OnPrem-VNet

1. Again → *Virtual Networks → Create*.
2. *Basics Tab*:

   * Resource Group: Use VPN-Lab-RG
   * Name: OnPrem-VNet
   * Region: Same or different region (doesn’t matter for practice).
3. *IP Addresses Tab*:

   * Address Space: 192.168.0.0/16
   * Add Subnet → Name: OnPrem-Subnet → Range: 192.168.1.0/24
4. *Review + Create* → Create.

✅ Now you have *two VNets* with *non-overlapping IP ranges*.

---

## 🔹 Step 2: Create VPN Gateways (one for each VNet)

⚠ Note: *VPN Gateway deployment takes \~30–40 minutes each.*

### 1. Create Gateway for Azure-VNet

1. In Portal → Search *Virtual Network Gateways* → Click *Create*.
2. *Basics Tab*:

   * Name: Azure-VPN-Gateway
   * Region: Same as Azure-VNet
   * Gateway type: *VPN*
   * VPN type: *Route-based*
   * SKU: VpnGw1 (or Basic if cost is a concern).
   * Virtual Network: Select Azure-VNet
   * Gateway subnet: If not existing, create one:

     * Subnet name: GatewaySubnet
     * Range: 10.1.255.0/27 (required name & size for gateways)
   * Public IP address: Create new → Azure-VPN-PIP
3. Click *Review + Create* → *Create*.

### 2. Create Gateway for OnPrem-VNet

1. Repeat the above, but with:

   * Name: OnPrem-VPN-Gateway
   * Virtual Network: OnPrem-VNet
   * Gateway Subnet: 192.168.255.0/27
   * Public IP: OnPrem-VPN-PIP
2. *Create*.

⏳ Wait until both VPN Gateways finish deployment.

---

## 🔹 Step 3: Create Local Network Gateways (LNGs)

These represent the *“other side” of the tunnel*.

### 1. Create Local Network Gateway for OnPrem

1. In Portal → Search *Local Network Gateways* → *Create*.
2. Name: OnPrem-LNG
3. Region: Same region as gateways (for consistency).
4. IP address: Public IP of OnPrem-VPN-Gateway (copy from Overview).
5. Address space: 192.168.0.0/16 (the OnPrem VNet address space).
6. *Create*.

### 2. Create Local Network Gateway for Azure

1. Create new *Local Network Gateway*.
2. Name: Azure-LNG
3. IP address: Public IP of Azure-VPN-Gateway.
4. Address space: 10.1.0.0/16 (Azure VNet address space).
5. *Create*.

---

## 🔹 Step 4: Create Site-to-Site Connections

Now we link the gateways using a shared key.

### 1. Azure → OnPrem Connection

1. Go to *Azure-VPN-Gateway → Connections → Add*.
2. Name: Azure-to-OnPrem
3. Connection type: *Site-to-Site (IPsec)*
4. Virtual Network Gateway: Azure-VPN-Gateway
5. Local Network Gateway: OnPrem-LNG
6. Shared key (PSK): MySecretKey123 (must match on both sides).
7. *OK*.

### 2. OnPrem → Azure Connection

1. Go to *OnPrem-VPN-Gateway → Connections → Add*.
2. Name: OnPrem-to-Azure
3. Connection type: *Site-to-Site (IPsec)*
4. Virtual Network Gateway: OnPrem-VPN-Gateway
5. Local Network Gateway: Azure-LNG
6. Shared key (PSK): MySecretKey123
7. *OK*.

✅ Now the two gateways are connected.

---

## 🔹 Step 5: Deploy Test VMs in Both VNets

### 1. VM in Azure VNet

1. Search *Virtual Machines → Create*.
2. Basics:

   * Name: Azure-VM
   * Region: Same as Azure-VNet
   * Image: Ubuntu 22.04 LTS (lightweight)
   * Size: Standard B1s (cheap for labs).
   * Username: azureuser
   * Password/SSH: Set your choice.
3. Networking:

   * VNet: Azure-VNet
   * Subnet: Azure-Subnet
   * Public IP: Yes (to SSH in if needed).
4. Create.

### 2. VM in OnPrem VNet

1. Same as above but:

   * Name: OnPrem-VM
   * VNet: OnPrem-VNet
   * Subnet: OnPrem-Subnet

---

## 🔹 Step 6: Configure NSG for ICMP (Ping)

By default, ICMP is blocked. Allow it for testing.

1. Go to *Network Security Group* attached to each VM NIC.
2. In *Inbound Security Rules* → Add:

   * Source: Any
   * Protocol: ICMP
   * Action: Allow
   * Priority: 100
   * Name: Allow-Ping

---

## 🔹 Step 7: Test the VPN Connection

1. SSH into *Azure-VM*.

   bash
   ssh azureuser@<Azure-VM-PublicIP>
   
2. Ping OnPrem VM:

   bash
   ping 192.168.1.4
   
3. SSH into *OnPrem-VM*.

   bash
   ssh azureuser@<OnPrem-VM-PublicIP>
   
4. Ping Azure VM:

   bash
   ping 10.1.1.4
   

✅ If ping works → your *Site-to-Site VPN tunnel is live* 🎉
![WhatsApp Image 2025-09-02 at 14 19 27_914e3678](https://github.com/user-attachments/assets/c2752037-5691-4bf7-acb6-13130c149b23)

---

# 🔹 What You Achieved

* Created *two VNets* simulating OnPrem + Azure.
* Deployed *VPN Gateways* and connected them.
* Established a *Site-to-Site IPsec VPN* in Azure only.
* Verified end-to-end VM connectivity via private IPs.

---

