**System**: Ubuntu 18.04 mit PowerDNS

**Task**: PowerDNS starting

**Cmd**: systemctl start pdns

**Error**:  pdns Service startet nicht, journalctl -xn zeigt


`Unable to bind UDP socket to ‚0.0.0.0:53‘: Address already in use`


**Solving**: 

`$ systemctl stop systemd-resolved.service`