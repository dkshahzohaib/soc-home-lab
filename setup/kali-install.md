# Kali Linux Setup (Attacker Machine)

## Step 1: Download Kali Linux
- Go to official Kali Linux website
- Download VirtualBox/VMware image (recommended)

## Step 2: Install in VirtualBox / VMware
- Open VirtualBox
- Click "Import Appliance" OR "New VM"
- Select downloaded Kali image
- Allocate:
  - RAM: 4GB (minimum 2GB)
  - CPU: 2 cores

## Step 3: Start Kali Machine
- Start VM
- Default login:
  Username: kali
  Password: kali

## Step 4: Update System
Run:
sudo apt update && sudo apt upgrade -y

## Step 5: Check IP Address
Run:
ip a

## Notes:
- Kali is used as attacker machine
- Tools like Nmap, Hydra, Netcat will be used

Issue if mouse or other device don't work make sure to update you VM according to you image 