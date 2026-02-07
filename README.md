# Linux Server Hardening Lab (Ubuntu Server)

This project demonstrates the hardening of an Ubuntu Server system following real-world security best practices.  
The goal was to reduce attack surface, secure remote access, and implement defensive controls commonly used in production environments.

All steps were performed manually and verified through command-line evidence.

---

## Security Objectives

- Enable automatic security updates
- Harden SSH access
- Restrict network access using a firewall
- Protect against brute-force attacks
- Verify that only essential services are exposed

---

## Environment

- Operating System: Ubuntu Server LTS (ARM64)
- Virtualisation: VMware Fusion (macOS)
- Access Method: SSH
- Architecture: ARM64 (aarch64)

---

## Hardening Steps

### 1. Automatic Security Updates
- Installed and enabled unattended-upgrades
- Verified service status and configuration

### 2. SSH Hardening
- Disabled root login
- Disabled password authentication
- Enforced key-based authentication
- Restricted SSH access to a specific user
- Ensured SSH service starts on boot

### 3. Firewall (UFW)
- Enabled UFW with deny-by-default inbound policy
- Allowed only SSH traffic
- Verified open ports after firewall activation

### 4. Brute-Force Protection (Fail2ban)
- Installed and enabled Fail2ban
- Activated SSH jail
- Verified jail status and ban configuration

---

## Evidence

All command outputs used to verify each hardening step are stored in:

evidence/command-output/

---

These files include:
- Service status checks
- Firewall configuration output
- Open port verification
- Fail2ban jail status
- Final security audit snapshot

The evidence files are provided as raw terminal output to preserve authenticity.

---

## Final Result

After hardening:
- SSH access is secured using key-only authentication
- Firewall blocks all unnecessary inbound traffic
- Brute-force attempts against SSH are automatically mitigated
- Automatic security updates are enabled
- Only required services are exposed

This lab reflects entry-level system hardening practices aligned with real production environments.

