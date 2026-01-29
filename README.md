# AWS Task-4: EC2 and EBS Implementation

## Task Description
This task demonstrates launching Linux and Windows EC2 instances, configuring web servers, working with EBS volumes, creating snapshots, and restoring volumes from snapshots.

---

## Services Used
- AWS EC2
- AWS EBS

---

## Architecture Overview
- Linux EC2 instance with Apache web server
- Windows EC2 instance with IIS web server
- 5 GB EBS volume attached to Linux and Windows EC2
- Snapshot created from EBS volume
- New EBS volume created from snapshot

---

## Steps Performed

### 1. Launch Linux EC2 Instance
- Amazon Linux 2 instance launched
- Security Group allowed SSH (22) and HTTP (80)
- Apache web server installed and started
- Verified web server using public IP (`It works!` page)

---

### 2. Launch Windows EC2 Instance
- Windows Server EC2 instance launched
- Security Group allowed RDP (3389) and HTTP (80)
- IIS web server installed
- Verified access via public IP and RDP login

---

### 3. Create EBS Volume
- Created a **5 GB gp3 EBS volume**
- Availability Zone matched with EC2 instance

---

### 4. Attach and Mount EBS on Linux
- Attached EBS volume to Linux EC2
- Detected disk as NVMe device
- Formatted volume with ext4 filesystem
- Mounted volume at `/data`
- Verified using `df -h`

---

### 5. Attach and Configure EBS on Windows
- Detached EBS from Linux EC2
- Attached EBS volume to Windows EC2
- Initialized disk using Disk Management
- Created NTFS partition and assigned drive letter

---

### 6. Create Snapshot
- Created snapshot of the 5 GB EBS volume
- Verified snapshot status as **Completed**

---

### 7. Create Volume from Snapshot
- Created a new 5 GB EBS volume from the snapshot
- Verified volume creation and availability

---

## Screenshots Proof
All required screenshots are available in the `screenshots/` directory, including:
- Linux Apache web page
- Linux EBS mounted output
- Windows EC2 desktop
- Windows Disk Management
- EBS volume creation and attachment
- Snapshot creation
- Volume created from snapshot

---

## Conclusion
This task successfully demonstrates end-to-end usage of AWS EC2 and EBS services, including storage lifecycle management through snapshots and restoration.

---

## Author
**Junaid**
