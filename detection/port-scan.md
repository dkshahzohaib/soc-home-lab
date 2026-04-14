# Network Configuration

## Goal:
Allow Kali (attacker) and Windows (target) to communicate

## Step 1: Set Network Mode
In VirtualBox:

- Go to Settings → Network
- Select:
  "Internal Network" OR "Host-Only Adapter"

Apply SAME setting to both:
- Kali VM
- Windows VM

## Step 2: Start Both Machines

## Step 3: Check IPs

### On Kali:
ip a

### On Windows:
ipconfig

Example:
Kali: 192.168.56.101
Windows: 192.168.56.102

## Step 4: Test Connectivity

From Kali:
ping <Windows-IP>

Example:
ping 192.168.56.102

## Expected Result:
- Ping should be successful

## Notes:
- This confirms both machines are connected
- Required for attack simulation