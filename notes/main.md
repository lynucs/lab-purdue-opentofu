# Aide-mémoire opérationnel du Lab OT (Modèle Purdue / IEC 62443)

## Démarrage et routage sur l'hyperviseur (`laurent-MS-A2`)

Routage vers les sous-réseaux iDMZ et OT + accès Internet (NAT) :

```bash
# Identifier l'interface WAN de l'hôte (ex. enp3s0)
ip route get 8.8.8.8

# Activer le routage IP et le NAT pour le réseau IT (192.168.10.0/24)
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 192.168.10.0/24 -o enp3s0 -j MASQUERADE

# Ajouter les routes statiques vers iDMZ et OT via fw1
sudo ip route add 192.168.20.0/24 via 192.168.10.254
sudo ip route add 192.168.30.0/24 via 192.168.10.254
```

## Provisionnement OpenTofu (`tofu/`)

```bash
cd ~/LAB/opentofu/ot/tofu
tofu plan
tofu apply
```

## Commandes Libvirt / Virsh utiles

```bash
virsh net-list --all
virsh list --all

# Consoles série des VMs
virsh console fw1
virsh console fw2
virsh console vm-it
virsh console vm-idmz
virsh console vm-ot
```

## Schéma d'adressage retenu

| Machine | Zone | IP / Masque | Passerelle par défaut | Routage / Rôle spécifique |
| :--- | :--- | :--- | :--- | :--- |
| `vm-it` | `it` | `192.168.10.10/24` | `192.168.10.1` (Hôte NAT) | Route statique vers iDMZ/OT via `192.168.10.254` (`fw1`) |
| `ejbca` | `it` | `192.168.10.100/24` | `192.168.10.1` (Hôte NAT) | Autorité de certification PKI EJBCA |
| `fw1` | `it` / `idmz` | `192.168.10.254` / `192.168.20.254` | `192.168.10.1` (Hôte NAT) | Pare-feu / routeur Alpine Linux IT ↔ iDMZ |
| `vm-idmz` | `idmz` | `192.168.20.10/24` | `192.168.20.254` (`fw1`) | Route statique vers OT via `192.168.20.253` (`fw2`) |
| `webrelay` | `idmz` | `192.168.20.20/24` | `192.168.20.254` (`fw1`) | Reverse Proxy WAF Nginx (`8443`) + Proxy Squid (`3128`) |
| `fw2` | `idmz` / `ot` | `192.168.20.253` / `192.168.30.254` | `192.168.20.254` (`fw1`) | Pare-feu / routeur Alpine Linux iDMZ ↔ OT |
| `vm-ot` | `ot` | `192.168.30.10/24` | `192.168.30.254` (`fw2`) | Serveur applicatif cible OT |
| `suricata` | `ot` + `idmz` (SPAN) | `192.168.30.50/24` (`eth0`) | `192.168.30.254` (`fw2`) | Sonde IDS (`eth0` admin OT, `eth1` écoute passive iDMZ) |
| `wazuh-manager` | `ot` | `192.168.30.100/24` | `192.168.30.254` (`fw2`) | Manager SIEM Wazuh (Docker single-node) |

## Accès SSH et tests de connectivité

### Connexions SSH directes depuis l'hôte

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.10.10   # vm-it
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.10.100  # ejbca
ssh -i ~/.ssh/id_ed25519 alpine@192.168.10.254  # fw1
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.20.10   # vm-idmz
ssh -i ~/.ssh/id_ed25519 rocky@192.168.20.20    # webrelay
ssh -i ~/.ssh/id_ed25519 alpine@192.168.20.254  # fw2
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.30.10   # vm-ot
ssh -i ~/.ssh/id_ed25519 rocky@192.168.30.50    # suricata
ssh -i ~/.ssh/id_ed25519 rocky@192.168.30.100   # wazuh-manager
```

### Tests de connectivité inter-zones et Internet

```bash
ssh -i ~/.ssh/id_ed25519 alpine@192.168.10.254 "ping -c 2 8.8.8.8"
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.10.10 "ping -c 2 8.8.8.8"
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.10.10 "ping -c 2 192.168.20.10" # vm-it -> vm-idmz
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.10.10 "ping -c 2 192.168.30.10" # vm-it -> vm-ot
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.20.10 "ping -c 2 192.168.30.10" # vm-idmz -> vm-ot
```

## Port mirroring iDMZ (`suricata` `eth1`)

Le hook `/etc/libvirt/hooks/qemu` applique automatiquement `ageing_time 0` sur `virbr2` et `promisc on` / `flood on` sur l'interface `vnet*` de `suricata` à chaque démarrage de la VM.

```bash
# Contrôle rapide du trafic capturé en iDMZ depuis suricata
ssh -i ~/.ssh/id_ed25519 rocky@192.168.30.50 "sudo tcpdump -nni eth1 -c 5"
```

### Optionnel : nettoyage IP parasite Link-Local (`169.254.x.x`) sur `fw2`

```bash
# Suppression à chaud sur fw2 (persistance via noipv4ll dans /etc/dhcpcd.conf dans tofu/cloud_init_fw2.cfg)
sudo ip addr del 169.254.197.1/16 dev eth0
```

## Gestion de la configuration (`ansible/`)

Toutes les commandes Ansible s'exécutent depuis `~/LAB/opentofu/ot/ansible` :

```bash
cd ~/LAB/opentofu/ot/ansible

# Vérifier l'arbre des groupes et hôtes
ansible-inventory -i inventory.ini --graph

# Tester la connectivité SSH sur l'ensemble du lab
ansible -i inventory.ini all -m ping

# Déployer webrelay (Agent Wazuh + Squid SSL-Bump + Nginx/ModSecurity WAF)
ansible-playbook -i inventory.ini webrelay_deploy.yml
```

* `ansible/group_vars/proxy.yml` : versions épinglées et paramètres du proxy Squid SSL-Bump (`proxy`).
* `ansible/group_vars/reverse_proxy.yml` : versions épinglées et paramètres WAF Nginx/ModSecurity (`reverse_proxy`).
* `ansible/host_vars/webrelay.yml` : paramètres spécifiques à l'hôte `webrelay` (intégration agent Wazuh).

## Recréer une VM avec OpenTofu (`tofu/`)

```bash
cd ~/LAB/opentofu/ot/tofu

# Exemple : wazuh-manager
tofu apply \
  -replace="libvirt_domain.wazuh_manager" \
  -replace="libvirt_cloudinit_disk.wazuh_cloudinit" \
  -replace="libvirt_volume.wazuh_disk" \
  -auto-approve

# Exemple : suricata
tofu apply \
  -replace="libvirt_domain.vm_suricata" \
  -replace="libvirt_cloudinit_disk.vm_suricata_cloudinit" \
  -replace="libvirt_volume.vm_suricata_disk" \
  -auto-approve

# Exemple : webrelay
tofu apply \
  -replace="libvirt_domain.vm_webrelay" \
  -replace="libvirt_cloudinit_disk.vm_webrelay_cloudinit" \
  -replace="libvirt_volume.vm_webrelay_disk" \
  -auto-approve

# Exemple : fw1 / fw2
tofu apply -replace="libvirt_cloudinit_disk.fw1_cloudinit" -replace="libvirt_volume.fw1_disk" -replace="libvirt_domain.fw1" -auto-approve
tofu apply -replace="libvirt_cloudinit_disk.fw2_cloudinit" -replace="libvirt_volume.fw2_disk" -replace="libvirt_domain.fw2" -auto-approve

# Exemple : vm-it / vm-idmz / vm-ot
tofu apply -replace="libvirt_cloudinit_disk.vm_it_cloudinit" -replace="libvirt_volume.vm_it_disk" -replace="libvirt_domain.vm_it" -auto-approve
tofu apply -replace="libvirt_cloudinit_disk.vm_idmz_cloudinit" -replace="libvirt_volume.vm_idmz_disk" -replace="libvirt_domain.vm_idmz" -auto-approve
tofu apply -replace="libvirt_cloudinit_disk.vm_ot_cloudinit" -replace="libvirt_volume.vm_ot_disk" -replace="libvirt_domain.vm_ot" -auto-approve
```

### Nettoyage des empreintes SSH (`known_hosts`) après recréation d'une VM

```bash
sed -i '/^192\.168\.\(10\|20\|30\)\./d' ~/.ssh/known_hosts
```

Ou dans `~/.ssh/config` :

```text
Host 192.168.10.* 192.168.20.* 192.168.30.*
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
    LogLevel ERROR
```