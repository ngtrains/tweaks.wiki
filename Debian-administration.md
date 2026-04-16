# Logs
## Inspection
`sudo dmesg -k -H -LAlways -lerr+`\
`sudo journalctl -p err`\
`sudo journalctl --unit=polkit`
## Rotation
`sudo journalctl --sync --rotate --vacuum-time=1h`

# Kernel modules
`echo "blacklist pnd2_edac" | sudo tee /etc/modprobe.d/blacklist-pnd2.conf`\
`echo "blacklist i2c_i801" | sudo tee /etc/modprobe.d/blacklist-i2c_i801.conf`

# Tmp-files
`sudo tee -a /usr/lib/tmpfiles.d/polkit-tmpfiles.conf <<EOF`\
`d /etc/polkit-1/rules.d 0750 root polkitd - -`\
`d /run/polkit-1 0755 polkitd polkitd -`\
`d /run/polkit-1/rules.d 0755 polkitd polkitd -`\
`EOF`

# GRUB2
`info grub -n 'Simple configuration'`

# Music
`yt-dlp -x --audio-format mp3 "https://youtube.com/playlist?list=PLgXVq1R1U2guejFGIE5k-RU0IW8-BX4Tl&si=iS6j5JBXmvlv8iuQ"`