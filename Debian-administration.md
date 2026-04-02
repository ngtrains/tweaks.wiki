# Logs
## Inspection
`sudo dmesg -k -H -LAlways -lerr+`\
`sudo journalctl | grep Error`\
`sudo journalctl --unit=polkit`
## Rotation
`sudo journalctl --sync --rotate --vacuum-time=1h`