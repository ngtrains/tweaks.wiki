# Logs
## Inspection
`sudo dmesg -k -H -LAlways -lerr+`\
`sudo journalctl | grep Error`\
`sudo journalctl --unit=polkit`
## Rotation
`sudo journalctl --sync --rotate --vacuum-time=1h`

# Kernel modules
`echo "blacklist pnd2_edac" | sudo tee /etc/modprobe.d/blacklist-pnd2.conf`