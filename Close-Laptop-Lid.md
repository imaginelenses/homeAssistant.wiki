# Disable Suspend on Laptop Lid Close in Ubuntu

## Editing the Configuration File
Open the file
```bash
sudo nano /etc/systemd/logind.conf
```

Uncomment the following by removing the `#` at the start of the line and change it's values to `ignore`.
```yaml
HandleSuspendKey=ignore
HandleLidSwitch=ignore
HandleLidSwitchDocked=ignore
```
Press `Ctrl+S` to save and `Ctrl+X` to exit.

## Restarting the Service
```bash
sudo systemctl restart systemd-logind
```