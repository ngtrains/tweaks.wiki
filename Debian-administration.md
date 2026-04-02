# Inspecting logs
`sudo dmesg -k -H -LAlways -lerr+`\
`sudo journalctl | grep Error`\
`sudo journalctl -m --vacuum-time=1h`