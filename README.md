# Proxmox Home Lab & Security Sandbox 🛡️

My home server setup based on Proxmox VE. I use it mainly to learn server administration, networking, and offensive security.

### Current Setup:
* **Hypervisor:** Proxmox VE 9.x
* **Media & Storage:** Various services running in isolated LXC containers.
* **Networking:** Segmented environment to keep lab traffic separate from home services.

### Cybersecurity Lab (Sandbox):
This is where I spend most of my time learning. I maintain dedicated VMs for practice:
* **Kali Linux:** My main machine for testing and tools.
* **Metasploitable:** Vulnerable target for practicing exploits and analyzing logs.

### Automation:
* Some services are managed via Docker inside LXC/VMs for better portability.
* Custom ESP32 hardware monitor (check my other repo) connected via API to track server stats.
