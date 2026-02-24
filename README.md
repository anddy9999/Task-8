# Task 8 -- VPN Setup and Privacy Analysis (Kali Linux GUI)

## Internship Cybersecurity Practical Task

### Objective

To understand the role of a Virtual Private Network (VPN) in protecting
user privacy and securing internet communication using Kali Linux GUI.

------------------------------------------------------------------------

## 🖥️ Environment Used

-   Operating System: Kali Linux (GUI Version)
-   VPN Client: ProtonVPN (Free Tier)
-   Browser: Firefox
-   IP Verification Website: https://whatismyipaddress.com

------------------------------------------------------------------------

## 📌 Task Description

In this task, a VPN connection was configured using Kali Linux GUI. The
VPN functionality was verified by checking IP address changes and
confirming encrypted communication.

------------------------------------------------------------------------

## ⚙️ Implementation Steps

### 1️⃣ VPN Installation (GUI Method)

-   Opened Terminal in Kali Linux.
-   Updated system packages:

    sudo apt update

-   Installed ProtonVPN client:

    sudo apt install protonvpn-cli

### 2️⃣ VPN Configuration

-   Logged into ProtonVPN account.
-   Initialized VPN:


    protonvpn init

-   Connected to VPN server:

    protonvpn connect

### 3️⃣ Verification of VPN Connection

✅ Checked VPN status\
✅ Verified new public IP address\
✅ Confirmed secure HTTPS connection

IP was verified using: https://whatismyipaddress.com

Result: Public IP address successfully changed after VPN connection.

------------------------------------------------------------------------

## 🔐 Technical Analysis

### Encryption Details

-   AES-256 Encryption
-   Secure tunneling protocol
-   DNS leak protection
-   IP address masking

### Observations

-   Internet traffic was encrypted.
-   Public IP changed to VPN server location.
-   Slight reduction in browsing speed observed.
-   After disconnecting VPN, original IP was restored.

------------------------------------------------------------------------

## 🎯 Benefits of VPN

-   Protects privacy
-   Encrypts network traffic
-   Secures public Wi-Fi usage
-   Prevents ISP tracking
-   Hides real IP address

------------------------------------------------------------------------

## ⚠️ Limitations

-   Free version has limited servers.
-   Slight speed reduction.
-   VPN does not guarantee 100% anonymity.

------------------------------------------------------------------------

## 📚 Learning Outcomes

-   Understood practical implementation of VPN.
-   Learned how IP masking works.
-   Verified encryption using real-world testing.
-   Gained hands-on experience with Kali Linux networking tools.
-   Improved understanding of online privacy and secure communication.

------------------------------------------------------------------------

## ✅ Conclusion

This task successfully demonstrated VPN setup and verification using
Kali Linux GUI.\
The VPN encrypted internet traffic, changed the public IP address, and
enhanced online privacy.\
The hands-on implementation improved practical cybersecurity knowledge
and understanding of secure communication mechanisms.

------------------------------------------------------------------------

**Internship Submission -- Task 8 Completed Successfully**

