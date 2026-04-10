# Storage Fix

Problem:
- /home too small

Solution:
- move ~/.crc to /opt

Commands:

sudo mkdir -p /opt/crc-home
sudo chown -R $USER:$USER /opt/crc-home

rm -rf ~/.crc
ln -s /opt/crc-home/.crc ~/.crc
