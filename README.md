cat > README.md << 'EOF'
# 🚀 OpenShift Local (CRC) Production Setup Guide (Rocky Linux 9)

A production-grade guide for installing and fixing Red Hat CRC on Linux systems with limited storage.

---

## 🎯 Problem Solved

- /home partition too small (1GB)
- CRC bundle is 6.7GB
- systemd daemon issues
- cache re-download problems
- KVM + libvirt setup

---

## 🏗️ Final Working Architecture

/home/tal3at/.crc → symlink → /opt/crc-home/.crc

---

## ⚠️ IMPORTANT RULE

DO NOT DO:
export HOME=/opt/crc-home

KEEP HOME NORMAL.

---

## 🚀 Install Flow

crc setup
crc start

---

## 💾 Storage Fix

sudo mkdir -p /opt/crc-home
sudo chown -R $USER:$USER /opt/crc-home

rm -rf ~/.crc
ln -s /opt/crc-home/.crc ~/.crc

---

## 🧪 Daily Commands

crc start
crc stop
crc status
oc get pods -A

---

## ⚙️ Systemd Fix

systemctl --user daemon-reexec
systemctl --user start crc-daemon

---

## 🎯 Result

- OpenShift Local running
- No re-download issues
- Stable VM
- Working oc CLI
EOF
