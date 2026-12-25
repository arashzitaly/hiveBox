# Bastion Host — private SSH access on Azure

[Step 9](../../devops-roadmap.md) · [Project requirements](https://roadmap.sh/projects/bastion-host)

A Mac reached an Ubuntu VM with no public IP using a second Ubuntu VM as a jump host. Both private keys stayed on the Mac. The commands and results below come from the completed lab. Azure resources were deleted after testing.

## Network design

```text
Mac (authorized public IP)
  └─ SSH → <BASTION_PUBLIC_IP>:22  bastion-vm
            └─ 10.0.1.4:36178 → 10.0.2.4:22  private-vm
```

In Sweden Central, create resource group `hivebox-bastion-rg` and virtual network `hivebox-vnet` (`10.0.0.0/16`). Use Ubuntu 24.04 LTS, the account `azureuser` and a separate SSH key pair for each VM. Select the existing VNet for both VMs.

| VM | Subnet | Private IP | Public IP |
| --- | --- | --- | --- |
| bastion-vm | public-subnet (10.0.1.0/24) | 10.0.1.4 static | Assigned, redacted |
| private-vm | private-subnet (10.0.2.0/24) | 10.0.2.4 | None |

Attach each network security group (NSG) to its subnet. The private VM had no separate NIC-level NSG. For inbound traffic use any source port. Azure evaluates smaller priority numbers first and stops at the first match.

| Subnet | NSG | Priority | Source | Destination protocol / port | Action |
| --- | --- | ---: | --- | --- | --- |
| public-subnet | bastion-nsg | 100 | Operator public IP /32 | TCP 22 | Allow |
| public-subnet | bastion-nsg | 200 | Any | TCP 22 | Deny |
| private-subnet | private-nsg | 100 | 10.0.1.4/32 | TCP 22 | Allow |
| private-subnet | private-nsg | 200 | Any | Any / Any | Deny |

The original private deny only covered port 8080. Expanding it to all protocols and ports closed the gap while preserving the higher-priority SSH exception.

## Configure and verify SSH

On each VM, use Azure **Run command → RunShellScript** to obtain the ED25519 fingerprint. Compare it with the first SSH prompt for that host before accepting. The lab recorded a match for the private VM.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

On the Mac, check the shell location before looking for the keys. A home directory under `/home/azureuser` indicated the commands were running on the jump host. The bastion key already had mode 400. The private VM key needed its permissions restricted.

```bash
echo "$HOME"
ls -l ~/Downloads/bastion-key.pem ~/Downloads/private-vm_key.pem
chmod 400 ~/Downloads/private-vm_key.pem
mkdir -p ~/.ssh
```

Add these entries to the Mac’s `~/.ssh/config`, substituting the jump host’s public address for the placeholder. Keep the PEM files outside Git.

```sshconfig
Host bastion
    HostName <BASTION_PUBLIC_IP>
    User azureuser
    IdentityFile ~/Downloads/bastion-key.pem
    IdentitiesOnly yes

Host private-server
    HostName 10.0.2.4
    User azureuser
    IdentityFile ~/Downloads/private-vm_key.pem
    IdentitiesOnly yes
    ProxyJump bastion
```

Inspect the effective client configuration on the Mac. This works offline.

```bash
ssh -G private-server | grep -E '^(hostname|user|identityfile|proxyjump) '
```

```text
user azureuser
hostname 10.0.2.4
identityfile ~/Downloads/private-vm_key.pem
proxyjump bastion
```

## Live login evidence

With the lab running, use `ssh bastion` from the Mac to check the first login. The lab reached an Ubuntu shell. Exit back to the Mac and run `ssh private-server`. The client authenticates to the private VM over the TCP connection opened by the bastion.

Inside the private VM, the recorded session showed:

```console
$ hostname
private-vm
$ echo "$SSH_CONNECTION"
10.0.1.4 36178 10.0.2.4 22
```

The first pair is the bastion’s private IP and temporary source port. The second pair is the private VM and its SSH listener. A later connection can use a different source port.

## Simulated inbound checks

In Azure Network Watcher → IP flow verify, select inbound TCP on `private-vm`. Keep the local endpoint and remote port fixed and vary only the remote IP.

| Remote source | Local destination | Decision | Matching private-nsg rule |
| --- | --- | --- | --- |
| 10.0.1.4:36178 | 10.0.2.4:22 | Allowed | Allow-SSH-Bastion (100) |
| 10.0.1.5:36178 | 10.0.2.4:22 | Denied | Deny-Other-Inbound (200) |

The sample source ending in .5 falls outside the bastion’s /32. This denial was simulated. The lab had two VMs and only the allowed path was tested with a live SSH login.

## Cleanup evidence

After deleting the dedicated resource group, the lab recorded:

```console
$ az group exists -n hivebox-bastion-rg
false
```

A follow-up subscription search for the group and matching VM names returned `[]`. The 12 resources included two VMs, two OS disks, two network interfaces, one public IP, two NSGs, two SSH public-key resources and one VNet. Local SSH aliases and keys remained on the Mac.
