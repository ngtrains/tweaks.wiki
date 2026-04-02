# Inspecting logs
`sudo dmesg -k -H -LAlways -lerr+`\
`sudo journalctl | grep Error`\
`sudo journalctl --unit=polkit`\
`sudo journalctl --sync --rotate --vacuum-time=1h`