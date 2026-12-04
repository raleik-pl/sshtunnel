# sshtunnel
a reliable SSH reverse tunnel systemd unit

put `sshtunnel@.service` in `/etc/systemd/system`

put conf file in `/etc/sshtunnel/` (create directory first)

see the example files for config details

run `systemctl enable --now sshtunnel@<conf-name>` - use the conf-file name without .conf part
