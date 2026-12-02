# Secure RDP with a Windows Bastion Host

## Overview

This lab builds a secure remote access setup on Google Cloud. A bastion host with an external IP is the only entry point. From it, you RDP to a secure host that has no external IP and install IIS there.

```
Internet --> [vm-bastionhost] --> [vm-securehost]
              (external IP)        (internal IPs only)
```

## Architecture

| Resource | Details |
|---|---|
| VPC network | `securenetwork` (custom subnet mode) |
| Subnet | `secure-subnet`, `10.0.0.0/24`, `us-east1` |
| Firewall rule | `secure-firewall-rule`, allows `tcp:3389` to instances tagged `secure-rdp` |
| Bastion host | `vm-bastionhost`, Windows Server 2016, 2 NICs (`default` with external IP, `securenetwork`) |
| Secure host | `vm-securehost`, Windows Server 2016, 2 NICs (`securenetwork`, `default`), internal IPs only |

**Region:** `us-east1` | **Zone:** `us-east1-c`

## Steps

### 1. Set region and zone
```bash
gcloud config set compute/region us-east1
gcloud config set compute/zone us-east1-c
```

### 2. Create the VPC network and subnet
```bash
gcloud compute networks create securenetwork --subnet-mode=custom

gcloud compute networks subnets create secure-subnet \
  --network=securenetwork \
  --region=us-east1 \
  --range=10.0.0.0/24
```

### 3. Create the firewall rule
```bash
gcloud compute firewall-rules create secure-firewall-rule \
  --network=securenetwork \
  --direction=INGRESS \
  --action=allow \
  --rules=tcp:3389 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=secure-rdp
```

### 4. Create the bastion host
```bash
gcloud compute instances create vm-bastionhost \
  --zone=us-east1-c \
  --machine-type=n1-standard-2 \
  --image-family=windows-2016 \
  --image-project=windows-cloud \
  --network-interface=network=default \
  --network-interface=network=securenetwork,subnet=secure-subnet \
  --tags=secure-rdp
```

### 5. Create the secure host (two internal-only interfaces)
```bash
gcloud compute instances create vm-securehost \
  --zone=us-east1-c \
  --machine-type=n1-standard-2 \
  --image-family=windows-2016 \
  --image-project=windows-cloud \
  --network-interface=network=securenetwork,subnet=secure-subnet,no-address \
  --network-interface=network=default,no-address \
  --tags=secure-rdp
```

### 6. Reset the Windows passwords
Wait a couple of minutes for the VMs to finish booting, then run:
```bash
gcloud compute reset-windows-password vm-bastionhost --zone=us-east1-c --user=app-admin
gcloud compute reset-windows-password vm-securehost --zone=us-east1-c --user=app-admin
```
Save both passwords. Each VM has its own.

### 7. Connect through the bastion
1. In **Compute Engine > VM instances**, click **RDP** next to `vm-bastionhost` and log in.
2. On the bastion, open **Remote Desktop Connection** (`mstsc`).
3. Enter the internal IP of `vm-securehost` and log in with its credentials.
4. Confirm you're on the right machine by running `hostname` (it should print `vm-securehost`).

### 8. Install IIS on the secure host
In PowerShell on `vm-securehost`:
```powershell
Install-WindowsFeature -name Web-Server -IncludeManagementTools
Get-WindowsFeature Web-Server
```

## Screenshots

[Screenshot 1](https://github.com/user-attachments/assets/f1318cbc-62f6-4584-a749-26991e671ea0)

[Screenshot 2](https://github.com/user-attachments/assets/e9d3808a-e000-4ba5-880c-6eda731af85c)

[Screenshot 3](https://github.com/user-attachments/assets/7c37fad1-fb6a-46fb-9eaa-55786d5e56be)

[Screenshot 4](https://github.com/user-attachments/assets/9d5eb2dd-f7bc-45f9-a9db-64cafe0bed6d)


### Cloud Shell Example Configurations
```
WARNING: Instance [vm-securehost] does not appear to have an external IP
address, so it will not be able to accept external connections.
To add an external IP address to the instance, use
gcloud compute instances add-access-config.
password: PRtn88deJewzFV/
username: app-admin
student_03_679f18a120ba@cloudshell:~ (qwiklabs-gcp-02-93d0bb2be068)$ gcloud compute reset-windows-password vm-bastionhost --zone=us-east1-c --user=app-admin

This command creates an account and sets an initial password for the
user [app-admin] if the account does not already exist.
If the account already exists, resetting the password can cause the
LOSS OF ENCRYPTED DATA secured with the current password, including
files and stored passwords.

For more information, see:
https://cloud.google.com/compute/docs/operating-systems/windows#reset

Would you like to set or reset the password for [app-admin] (Y/n)?  y

Resetting and retrieving password for [app-admin] on [vm-bastionhost]
Updated [https://www.googleapis.com/compute/v1/projects/qwiklabs-gcp-02-93d0bb2be068/zones/us-east1-c/instances/vm-bastionhost].
ip_address: 35.190.168.110
password:   uiKjP_(lTtc5u}U
username:   app-admin
```

## Troubleshooting and lessons learned

- **"Access is denied" on RDP to the secure host:** Clear saved credentials in `mstsc` (`cmdkey /delete:TERMSRV/<IP>`), try `.\app-admin` as the username, and type the password by hand instead of pasting.
- **PowerShell `ParserError` on `<...>`:** Replace placeholders, including the angle brackets, with real values. PowerShell treats `<` as a reserved operator.
- **IIS installed but "Check my progress" still failed:** The secure host must have **two** network interfaces (the VPC subnet first, then `default`), both internal-only. A network interface can't be added to an existing VM, so delete and recreate it, then reset the password and reinstall IIS.
- **Don't select all IIS role services:** The default Web Server (IIS) install is enough.
- **Verify the machine:** Use `hostname` and `ipconfig` to confirm which VM you're on. The bastion shows two adapters, one with an external path, and the secure host has internal addresses only.

## Key concepts

- **Bastion host:** A hardened jump server that is the single public entry point to private resources.
- **Network tags and firewall rules:** The rule applies only to instances carrying the `secure-rdp` tag.
- **Internal-only VMs:** `no-address` removes the external IP, so the secure host is unreachable from the internet.

