# Ansible rolling patch lab

An Ansible playbook that patches Ubuntu servers in deployment rings (test, pilot, production), one server at a time, with health checks before and after patching. I built and tested it in a home lab of three Ubuntu Server VMs.

## Lab setup

| Component | Detail |
|---|---|
| Control node | WSL 2 (Ubuntu) on Windows, ansible-core 2.16 |
| Managed nodes | 3 x Ubuntu Server 26.04 LTS VMs on VirtualBox |
| Networking | NAT adapter for updates, host-only adapter (192.168.56.0/24) for Ansible |
| Access | SSH key authentication (ed25519), passwordless sudo for the Ansible user |

```
WSL (Ansible) --> Windows --> VirtualBox host-only network --> lab-test01 / lab-pilot01 / lab-prod01
```

## Deployment rings

| Ring | Inventory group | Host |
|---|---|---|
| Test | `ring0_test` | lab-test01 |
| Pilot | `ring1_pilot` | lab-pilot01 |
| Production | `ring2_prod` | lab-prod01 |

The playbook defaults to the test ring, so a plain run can never patch production by mistake.

## What the playbook does

1. **Pre-checks:** stops if the root disk has under 1 GB free, or if a named health service isn't running. It won't patch a server that's already unhealthy.
2. **Patches:** refreshes apt and installs all updates (`upgrade: dist`).
3. **Reboots only if needed:** checks `/var/run/reboot-required`, reboots, and waits for the server to return.
4. **Post-checks:** confirms the health service is running again.
5. **Rolls out safely:** `serial: 1` patches one server at a time, and `max_fail_percentage: 0` halts the rollout if any server fails.

## Usage

```bash
ansible all -m ping                                  # check connectivity
ansible-playbook patch.yml --check                   # dry run on the test ring
ansible-playbook patch.yml                           # test ring
ansible-playbook patch.yml -e target=ring1_pilot     # pilot ring
ansible-playbook patch.yml -e target=ring2_prod      # production ring
ansible-playbook patch.yml -e target=linux           # all rings, one server at a time
ansible-playbook patch.yml -e health_service=nginx   # gate on a different service
```

## Results from testing

- **Dry run** (`--check`) showed 65 pending updates without changing anything.
- **First real run** installed the updates; post-checks passed.
- **Second run** reported `changed=0`, which confirms the playbook is idempotent.
- **Failure test:** with `cron` stopped and `-e health_service=cron`, the pre-check failed and nothing was patched. After restarting `cron`, the run passed.
- **Full estate run** (`-e target=linux`) patched all three servers one at a time with no failures.

## Screenshots

**Ansible reaching the VM over SSH keys**

![ansible ping](screenshots/01-ansible-ping.png)

**Dry run (`--check`): pending updates found, nothing changed**

![dry run](screenshots/02-dry-run-check.png)

**First real run: updates installed, health checks passed**

![first run](screenshots/03-first-patch-run.png)

**Second run: `changed=0`, the playbook is idempotent**

![second run](screenshots/04-second-run-idempotent.png)

## Rollback

I took a VirtualBox snapshot before the first real run. In production the equivalent is a VM snapshot or Hyper-V checkpoint before the patch window; individual packages can also be pinned back with `apt install package=version`.

## Possible next steps

- Run on a schedule from AWX / Ansible Automation Platform or a CI pipeline.
- Add RHEL hosts using `ansible.builtin.dnf`, managed through Red Hat Satellite.
- Write a pre/post patch report (package list and kernel version) to a log or email.
