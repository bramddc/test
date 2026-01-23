# K3s Installation Commands

This document contains all commands required to install and verify **K3s** on a Linux system (Ubuntu/Debian).

---

## Installation

```bash
# Update the system
sudo apt update && sudo apt upgrade -y

# Install curl
sudo apt install curl -y

# Install K3s
curl -sfL https://get.k3s.io | sh -

# Check K3s service status
sudo systemctl status k3s

# Configure kubectl
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chmod 600 ~/.kube/config

# Verify the installation
kubectl get nodes
