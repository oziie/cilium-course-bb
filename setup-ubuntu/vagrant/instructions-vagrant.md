# Setup — Lab VM with Vagrant and VirtualBox

Use this page if you do **not** have an Ubuntu machine to dedicate to the labs. It creates
an Ubuntu 24.04 virtual machine on your own computer (Windows, macOS or Linux) with
[VirtualBox](https://www.virtualbox.org/) and [Vagrant](https://developer.hashicorp.com/vagrant),
and installs every lab tool in it: Docker, kind, kubectl, Helm and the Cilium/Hubble CLIs.

Why a VM: Cilium loads eBPF programs into a real Linux kernel, and kind needs a Docker
daemon that can start privileged containers. A VM gives you both without touching your
computer's own setup.

This page does **not** create a Kubernetes cluster. Each scenario creates the kind cluster
it needs, inside the VM.

```
 Your computer (Windows / macOS / Linux)
 └── VirtualBox VM "cilium-course-lab"  (Ubuntu 24.04, 4 vCPU, 8 GiB)
     ├── Docker, kind, kubectl, helm, cilium, hubble
     ├── ~/cilium-course-bb   ← this repository, shared from your computer
     └── kind cluster          ← created by each scenario
         ├── kind-control-plane   (Docker container)
         ├── kind-worker          (Docker container)
         └── kind-worker2         (Docker container)
```

---

## 1. Check Your Computer

| | Minimum |
| --- | --- |
| CPU | 64-bit, hardware virtualization (Intel VT-x / AMD-V) enabled in the BIOS/UEFI, or an Apple Silicon Mac |
| Memory | 16 GiB (the VM takes 8 GiB) |
| Free disk | 30 GiB |
| Network | Internet access: the first start downloads about 1 GiB, each scenario pulls container images |

The VM runs only containers, so it does **not** need nested virtualization.

---

## 2. Install VirtualBox and Vagrant

| Tool | Version | Download |
| --- | --- | --- |
| VirtualBox | 7.1 or later (7.1 is the first release for Apple Silicon Macs) | <https://www.virtualbox.org/wiki/Downloads> |
| Vagrant | 2.4.3 or later | <https://developer.hashicorp.com/vagrant/install> |

Install VirtualBox first, then Vagrant, then open a **new** terminal (PowerShell on
Windows) and check both:

```bash
VBoxManage --version
vagrant --version
```

> **Tested on:** macOS on an Apple Silicon Mac (M4 Pro) with VirtualBox 7.2.24 and
> Vagrant 2.4.9. On Apple Silicon, Vagrant picks the `arm64` build of the box by itself:
> there is nothing to configure.

> **Note (Windows):** VirtualBox is slow, or fails to start the VM, while Hyper-V is in
> use. Hyper-V is turned on by WSL 2, Docker Desktop, Windows Sandbox and "Memory
> integrity" (Core Isolation). If `vagrant up` hangs or the VM is very slow, see
> [Troubleshooting](#troubleshooting).

---

## 3. Get the Repository

Clone the repository with Unix line endings. The lab scripts are Bash scripts, and Windows
line endings (CRLF) break them inside the VM with errors like `$'\r': command not found`.

```bash
git clone --config core.autocrlf=false https://github.com/<your-org>/cilium-course-bb.git
cd cilium-course-bb/setup-ubuntu/vagrant
```

On Linux and macOS the `--config` option changes nothing and is harmless.

---

## 4. Create the VM

```bash
vagrant up
```

The first run takes 5 to 15 minutes. Vagrant:

1. downloads the `bento/ubuntu-24.04` box that matches your CPU (`amd64` or `arm64`);
2. creates the VirtualBox VM `cilium-course-lab` with 4 vCPU and 8 GiB of memory;
3. shares the repository root into the VM at `/home/vagrant/cilium-course-bb`;
4. runs [`../setup-ubuntu.sh`](../setup-ubuntu.sh) inside the VM to install the lab tools.

The output ends with `Tools installed. No cluster was created`, followed by the message
`Cilium course lab VM is up.` For reference, on the tested Mac the box download (about
1 GiB) took about 3 minutes and the tool installation about 3 more.

These messages can appear during `vagrant up`. They are expected and need no action:

| Message | Why it is harmless |
| --- | --- |
| `Fixed port collision for 22 => 2222. Now on port 22xx.` | Port 2222 is already used on your computer, so Vagrant picked another port for SSH. `vagrant ssh` uses it automatically. |
| `Vagrant is currently configured to create VirtualBox synced folders with the SharedFoldersEnableSymlinksCreate option enabled...` | Informational. It allows symlinks in the shared repository folder. |
| `dpkg-preconfigure: unable to re-open stdin: No such file or directory` | Normal for a package install that runs without a terminal. |
| `rehash: warning: skipping ca-certificates.crt,it does not contain exactly one certificate or CRL` | Normal while Ubuntu updates its certificate store. |
| `Run 'newgrp docker' (or log out and back in) before using kind.` | Not needed here: every `vagrant ssh` is a new login, so Docker works without `sudo` straight away. |

Vagrant keeps the state of the VM (its VirtualBox ID and SSH key) in a `.vagrant/` folder
next to the `Vagrantfile`. It is ignored by Git. Do not delete it while the VM exists,
or Vagrant loses track of the VM.

To give the VM more resources, set them before `vagrant up` (memory in MiB):

```bash
LAB_CPUS=6 LAB_MEMORY=12288 vagrant up                     # Linux / macOS
```

```powershell
$env:LAB_CPUS=6; $env:LAB_MEMORY=12288; vagrant up         # Windows PowerShell
```

To change the size of a VM that already exists, set the variables and run `vagrant reload`.

---

## 5. Open a Shell in the VM

For a quick check from your computer, without opening a shell:

```bash
vagrant ssh -c "docker ps && kind version && cilium version --client"
```

It prints an empty container list (no `permission denied`), the kind version and the
cilium-cli version. Then open a shell:

```bash
vagrant ssh
```

Every scenario command runs **inside the VM**, from this shell. Check the tools:

```bash
docker --version
kubectl version --client
kind --version
helm version --short
cilium version --client
hubble version
docker run --rm hello-world
```

The repository is in your home directory:

```bash
cd ~/cilium-course-bb
ls
```

Files are shared both ways: you can edit them with an editor on your computer and run
them in the VM.

To open more terminals (for example for a port-forward), run `vagrant ssh` again from the
`setup-ubuntu/vagrant` folder in another terminal window.

---

## 6. Save a Clean Snapshot (optional)

Take a snapshot now, while the VM has the tools but no cluster. You can return to it if a
lab leaves the VM in a bad state:

```bash
vagrant snapshot save clean          # on your computer, in setup-ubuntu/vagrant
vagrant snapshot restore clean       # later, to go back
```

---

## Day-to-Day Commands

Run these on your computer, in the `setup-ubuntu/vagrant` folder.

| Command | What it does |
| --- | --- |
| `vagrant up` | Start the VM (provisioning runs only the first time). |
| `vagrant ssh` | Open a shell in the VM. |
| `vagrant suspend` / `vagrant resume` | Pause the VM and keep its memory, including a running cluster. |
| `vagrant halt` | Shut the VM down. kind clusters do not always survive a reboot: re-run the scenario's `create-kind-cluster.sh --recreate`. |
| `vagrant reload` | Restart the VM and apply changes to CPU/memory. |
| `vagrant provision` | Re-run `setup-ubuntu.sh` in the VM (it skips what is already installed). |
| `vagrant status` | Show whether the VM is running. |
| `vagrant destroy` | Delete the VM and its disk. The repository on your computer is not touched. |

---

## Next Step

In the VM, continue with
**[Scenario 1 — Installing Cilium](../../scenario-1-installation-cilium/instructions-scenario-1.md)**:

```bash
cd ~/cilium-course-bb/scenario-1-installation-cilium
```

In every scenario folder, follow the `instructions-scenario-N.md` file; you don't need
the `bb-template/` folder (it is only for the BB platform).

---

## Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| `VT-x is not available` / `AMD-V is disabled in the BIOS` | Enable Intel VT-x or AMD-V (sometimes named "SVM" or "Virtualization Technology") in the BIOS/UEFI settings. |
| Windows: VM very slow, a green turtle icon in the VirtualBox status bar, or `vagrant up` stuck at `Booting VM...` | Hyper-V is active. Turn off "Memory integrity" (Windows Security → Device security → Core isolation) and the Windows features "Hyper-V", "Virtual Machine Platform" and "Windows Hypervisor Platform", then reboot. This also stops WSL 2 and Docker Desktop. |
| `The box 'bento/ubuntu-24.04' could not be found` or no box for your architecture | Update Vagrant to 2.4.3 or later, which selects the box by CPU architecture. |
| Apple Silicon Mac: `vagrant up` fails right after the box is downloaded | Use VirtualBox 7.1 or later. Older releases do not run on Apple Silicon. |
| `$'\r': command not found` or `bad interpreter: /bin/bash^M` in the VM | The repository was cloned with Windows line endings. Clone it again as in [step 3](#3-get-the-repository). |
| `vagrant ssh` asks for a password | Run it from the `setup-ubuntu/vagrant` folder, where the `Vagrantfile` is. |
| `Vagrant cannot forward the specified ports` or `VirtualBox VM with the name 'cilium-course-lab' already exists` | A VM from an earlier attempt still exists. Run `vagrant destroy`, or delete it in the VirtualBox window, then `vagrant up`. |
| `permission denied while trying to connect to the Docker daemon socket` in the VM | Log out of the VM (`exit`) and run `vagrant ssh` again. |
| Pods stuck in `ContainerCreating`, `too many open files` | The VM needs more resources or the inotify limits were not applied: run `vagrant provision`, then `vagrant reload`. |
| Anything else about the tools in the VM | See the troubleshooting table in [instructions-setup-ubuntu.md](../instructions-setup-ubuntu.md#troubleshooting). |
