RISC-V builder use podman(container) for isolation and task schedule.

### Host builder setup
We recommend Ubuntu (> 24.04) on host builder.
```bash
apt install podman
```

### Setup Rootless podman
```bash
useradd -m rvb
usermod --add-subuids 100000-165535 --add-subgids 100000-165535 rvb
```
Reference: [podman rootless tutorial](https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md)

### Enable Remote client for RISC-V builders' scheduler

```bash
loginctl enable-linger rvb
su -l rvb
export DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/$UID/bus"
systemctl --user enable --now podman.socket
```
Reference: [podman remote client](https://github.com/containers/podman/blob/main/docs/tutorials/remote_client.md)

### Import ssh-key from Github Issue
echo "THE KEY CONTENT" >> /home/rvb/.ssh/authorized_keys