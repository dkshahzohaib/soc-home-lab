# Windows Setup (Target Machine)

## Step 1: Install Windows VM
- Create new VM in VirtualBox
- Select Windows 10 ISO
- Allocate:
  - RAM: 4GB
  - Disk: 40GB

## Step 2: Complete Installation
- Follow Windows setup steps
- Create user account

## Step 3: Enable Network
- Ensure VM network adapter is enabled

## Step 4: Enable Logging (Important for SOC)
- Open Event Viewer
- Check:
  Windows Logs → Security
  Windows Logs → System

## Step 5: Create Test User (for brute force)
- Go to Control Panel → Users
- Create a test account

## Step 6: Find IP Address
Open Command Prompt:
ipconfig

## Notes:
- Windows acts as victim machine
- Logs will be analyzed here