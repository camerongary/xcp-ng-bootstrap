<p align="center">
  <img src="docs/icon.png" width="128" alt="xcp-ng-bootstrap icon">
</p>

# xcp-ng-bootstrap

Cloud-init configuration that bootstraps a fresh Debian VM on XCP-NG with the
same end-state as the old `chef-solo` workflow, minus Chef.

Replaces: https://github.com/camerongary/chef-solo (kept for reference)

## Why not Chef?

Chef Software paywalled Chef Infra Client 15+ behind a commercial license.
The "open source" version available without payment is 14.15.6 (released
2019, EOL 2020), built only for Debian 10. For a homelab use case where the
cookbooks just install Docker, Python, and a user, Chef is overkill anyway.
Cloud-init does this natively in ~30 lines of declarative YAML with zero
external dependencies beyond apt and a public Docker repo.

## What the cloud-config does

On first boot, a VM cloned from the template will:

1. Install base packages: `curl`, `wget`, `git`, `vim`, `htop`, `net-tools`,
   `build-essential`, `nmap`
2. Add Docker's official apt repo and install Docker CE + the compose plugin
3. Install Python 3 (distro default) + `python3-venv` + `pipx`, and install
   `virtualenv` via pipx for the `cameron` user
4. Create user `cameron` with:
   - SSH key pre-loaded
   - Password set (SHA-512 hash embedded)
   - Membership in `sudo` and `docker` groups
   - Passwordless sudo
5. Write a stamp file at `/etc/xcp-ng-bootstrap.stamp` when finished

Targets: Debian 12 (bookworm) and Debian 13 (trixie).

## Usage

In Xen Orchestra:

1. Create a new VM from the **Debian 13 Trixie (cameron-base)** template
   (instructions for building this template are below)
2. In the **Cloud config** field, paste the contents of `cloud-config.yaml`
3. The first line **must** be `#cloud-config` — that's how cloud-init
   recognizes the format. Don't strip the comment.
4. Boot the VM

After ~3-5 minutes, SSH in: `ssh cameron@<vm-ip>`

## Verifying it worked

On a clone:

```bash
cat /etc/xcp-ng-bootstrap.stamp     # UTC timestamp from cloud-init
docker --version                     # Docker installed
docker compose version               # Compose plugin installed
groups                               # cameron should be in sudo + docker
sudo -n true && echo OK              # passwordless sudo works
pipx list                            # virtualenv installed
```

If something fails, on the VM:

```bash
sudo cat /var/log/cloud-init-output.log    # full bootstrap log
sudo cloud-init status --long              # current cloud-init state
```

---

## Building the Debian 13 cloud-init template on XCP-NG

This is the part nobody documents and that took ~6 hours of trial-and-error
to figure out. Saved here so future-me doesn't repeat the mistakes.

### 1. Install Debian 13 manually from the netinst ISO

In Xen Orchestra:

- New VM → choose the **Debian Trixie 13** template (NOT "Other install media";
  that template's metadata leaks through and blocks cloud-init detection later)
- Disk: 20 GB on your VM SR (e.g. OGP02-1TB)
- ISO: mount `debian-13-amd64-netinst.iso`
- During install:
  - Partitioning: "Guided - use entire disk" → "All files in one partition"
    (no LVM)
  - Tasksel: ONLY `SSH server` and `standard system utilities`. Uncheck the
    desktop, web server, print server.
  - Install GRUB to `/dev/xvda`

### 2. Post-install: cloud-init + qemu-guest-agent

Log in as the temp install user. Run:

```bash
sudo apt-get update
sudo apt-get install -y cloud-init qemu-guest-agent
```

### 3. Configure cloud-init

```bash
# Limit cloud-init to data sources XCP-NG actually provides
sudo tee /etc/cloud/cloud.cfg.d/90_dpkg.cfg > /dev/null <<'EOF'
datasource_list: [ NoCloud, ConfigDrive, None ]
EOF

# CRITICAL: tell cloud-init NOT to manage networking. Debian's ifupdown
# (/etc/network/interfaces) is already configured for DHCP on enX0; if
# cloud-init tries to manage networking, clones may boot without IPv4.
sudo tee /etc/cloud/cloud.cfg.d/99_disable_network_config.cfg > /dev/null <<'EOF'
network: {config: disabled}
EOF
```

Verify cloud-init pipeline is enabled:

```bash
sudo systemctl is-enabled cloud-init.target cloud-init-local.service \
  cloud-config.service cloud-final.service
# Expected: static, enabled, enabled, enabled
```

### 4. Generalize

This makes the VM cloneable. Note: do NOT wipe `/etc/network/interfaces`
or `/etc/systemd/network/` — that breaks networking on first boot of clones.

```bash
sudo -i

cloud-init clean --logs --seed

truncate -s 0 /etc/machine-id
rm -f /var/lib/dbus/machine-id
ln -s /etc/machine-id /var/lib/dbus/machine-id

rm -f /etc/ssh/ssh_host_*
rm -f /var/lib/systemd/random-seed

journalctl --rotate
journalctl --vacuum-time=1s
> /var/log/auth.log
> /var/log/syslog
> /var/log/wtmp
> /var/log/btmp

rm -f /root/.bash_history
history -c

exit
rm -f ~/.bash_history
history -c

sudo shutdown -h now
```

### 5. Convert to template + fix metadata

Critical: convert-to-template inherits `install-methods: cdrom` from the base
template, which makes XO show an ISO prompt instead of the cloud-config
field. These three commands fix it:

```bash
# Find the VM
xe vm-list is-a-template=false power-state=halted params=uuid,name-label

NEW_VM=<paste-uuid-here>

# Convert to template
xe vm-param-set uuid=$NEW_VM is-a-template=true

# Fix metadata so XO recognizes it as cloud-init-ready
xe template-param-remove uuid=$NEW_VM param-name=other-config param-key=install-methods
xe template-param-set uuid=$NEW_VM other-config:linux_template=true
xe template-param-set uuid=$NEW_VM HVM-boot-params:order=dc

# Optional: rename the template
xe template-param-set uuid=$NEW_VM name-label="Debian 13 Trixie (cameron-base)"
```

After this, refresh XO. The new-VM wizard should:
- NOT prompt for an ISO
- Show the Cloud config field
- Show the 20 GB disk already attached to the new VM

### 6. Test

Create a VM from the template, paste `cloud-config.yaml` into the Cloud
config field, boot, wait 3-5 minutes, then `ssh cameron@<ip>`.

---

## Hard-won lessons (the why behind step 5)

- The `Debian Trixie 13` and `Other install media` templates both set
  `install-methods: cdrom` in their `other-config`. After convert-to-template,
  XO sees this and concludes "this is a blank install template" — so it
  prompts for an ISO and hides the cloud-config field. Removing
  `install-methods` fixes that. Adding `linux_template: true` matches what
  XO Hub-imported templates have.
- Boot order `cd` (CD first) is harmless in normal use but makes the wrong
  thing if the cloud-init template ISO is still attached. `dc` (disk first,
  CD fallback) is the correct order for a configured-disk template.
- `package_update: true` and `package_upgrade: true` add 1-3 min to first
  boot but ensure the VM starts patched. Acceptable tradeoff.
- pipx is used instead of `pip install --break-system-packages` because
  Debian 12/13 enforce PEP 668 (externally-managed-environment).
- Python version pinning (the old `solo.json` claimed 3.11) is not done here;
  you get whatever `python3` ships with the distro: 3.11 on bookworm, 3.13
  on trixie.

## Customization

Things you'll likely want to change before reusing this:

- **`passwd:`** — regenerate with `openssl passwd -6`
- **`ssh_authorized_keys:`** — swap in the public key for whatever machine
  will SSH to these VMs
- **`packages:`** — add or remove apt packages
- **`runcmd:`** — add post-install steps (clone a repo, pull a docker image,
  install your scanner dashboard, etc.)
