# Logs
## Inspection
`sudo dmesg -k -H -LAlways -lerr+`\
`sudo journalctl | grep Error`\
`sudo journalctl --unit=polkit`
## Rotation
`sudo journalctl --sync --rotate --vacuum-time=1h`

# Kernel modules
`echo "blacklist pnd2_edac" | sudo tee /etc/modprobe.d/blacklist-pnd2.conf`

# Temp-files
`sudo tee -a /usr/lib/tmpfiles.d/polkit-tmpfiles.conf <<EOF`\
`d /etc/polkit-1/rules.d 0750 root polkitd - -`\
`d /run/polkit-1 0755 polkitd polkitd -`\
`d /run/polkit-1/rules.d 0755 polkitd polkitd -`\
`EOF`