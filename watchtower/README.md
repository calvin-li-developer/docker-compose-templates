# Usage
Watchtower might stop after server reboot

Use command `crontab -e`

Add below lines:
```txt
@reboot sleep 2 && docker start watchtower
```
