# t3os in an LXC container

**This is an experiment.** The normal way is a spare PC. A container shares the kernel, the memory
and the disk of its host with the other containers. So use it only with people who trust each
other, and never use a privileged one: agents get `sudo`. Read [Security](security.md) first.

1. Make a container on the Proxmox host, with your own ID, storage, bridge and public SSH key:

   ```sh
   pveam update && pveam available --section system | grep ubuntu-26.04
   pveam download local <the name that it printed>
   pct create 121 local:vztmpl/<the name that it printed> --hostname t3os-lxc --unprivileged 1 \
     --features nesting=1 --dev0 /dev/net/tun --memory <MB> --rootfs local-lvm:150 \
     --net0 name=eth0,bridge=vmbr0,ip=dhcp --ssh-public-keys <file> --start 1
   ```

   `--memory` is a ceiling, not a reservation. Keep it below the memory of the host, so one
   container alone cannot use up everything. Without `--cores`, it can use every free CPU thread.

2. Install t3os in it. First boot then takes about 5 minutes and restarts the container:

   ```sh
   wget -O t3os.tar.gz https://github.com/sudosapient/t3os/archive/refs/heads/lxc.tar.gz
   pct push 121 t3os.tar.gz /root/t3os.tar.gz
   pct exec 121 -- bash -c 'cd /root && tar xzf t3os.tar.gz && t3os-lxc/stick/lxc.sh'
   pct reboot 121 && pct exec 121 -- journalctl -fu t3os-firstboot
   ```

3. To use Tailscale, run `pct exec 121 -- tailscale up --operator=agent` and open the link.
4. On your own computer, get the files of this fork too. `desktop.sh` of the normal release stops
   in a container:

   ```sh
   curl -fsSL https://github.com/sudosapient/t3os/archive/refs/heads/lxc.tar.gz | tar xz -C ~
   cd ~/t3os-lxc
   ```

   Go on with [step 5](setup-by-hand.md#5-connect) there. The user is `agent`, and `root` cannot log
   in with SSH. The container has its own SSH host key, so leave out `find.sh`, `wait.sh` and the
   `UserKnownHostsFile` line.
