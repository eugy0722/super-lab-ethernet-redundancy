# Mapeamento Físico e Lógico da Topologia — Super-Lab Ethernet

Este documento serve como referência rápida de cablagem física, funções dos nós e interligações da infraestrutura **Super-Lab Ethernet** em **PNETLab** (imagem `viosl2-adventerprise-15.2` para switches e `vpcs` para dispositivos finais).

---

## 1. Inventário de Equipamentos

| Camada | Equipamento | Tipo / Imagem | Quantidade | Função Principal |
| :--- | :--- | :--- | :---: | :--- |
| **Core (L3)** | `CORE-SWI-1` a `CORE-SWI-4` | `viosl2-adventerprise-15.2` | 4 | Switching L3, SVIs, FHRP (HSRP/VRRP/GLBP), OSPF 722, DHCP e EtherChannel L3 |
| **Access (Agregação Local)** | `LAN1-SWI-1` a `LAN4-SWI-1` | `viosl2-adventerprise-15.2` | 4 | Agregação L2 de cada domínio LAN e uplink redundante para dois switches Core |
| **Access (Acesso Final)** | `LANx-SWI-2` e `LANx-SWI-3` | `viosl2-adventerprise-15.2` | 8 | Portas de acesso para VPCs, trunks 802.1Q e enlace triangular redundante |
| **End Devices** | `LAN1-VPC-1` a `LAN4-VPC-4` | `vpcs` | 16 | Estações finais (1 por VLAN, IP via DHCP) |

---

## 2. Ligações Core ↔ Core (Anel com EtherChannel L3 / LACP)

Todos os enlaces entre switches Core usam agregação de duas portas físicas em modo **LACP (`active`)**, configuradas como interfaces Layer 3 (`no switchport`) em sub-redes `/30`.

| Port-Channel | Origem | Interfaces A | Destino | Interfaces B | Sub-rede | IPs (`A` / `B`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Po12`** | `CORE-SWI-1` | `Gi0/2`, `Gi0/3` | `CORE-SWI-2` | `Gi0/2`, `Gi0/3` | `10.10.12.0/30` | `.1` / `.2` |
| **`Po13`** | `CORE-SWI-1` | `Gi0/0`, `Gi0/1` | `CORE-SWI-3` | `Gi0/0`, `Gi0/1` | `10.10.13.0/30` | `.1` / `.2` |
| **`Po24`** | `CORE-SWI-2` | `Gi0/0`, `Gi0/1` | `CORE-SWI-4` | `Gi0/0`, `Gi0/1` | `10.10.24.0/30` | `.1` / `.2` |
| **`Po34`** | `CORE-SWI-3` | `Gi0/2`, `Gi0/3` | `CORE-SWI-4` | `Gi0/2`, `Gi0/3` | `10.10.34.0/30` | `.1` / `.2` |

---

## 3. Ligações Core ↔ Access (Trunks IEEE 802.1Q)

Cada switch de agregação local (`LANx-SWI-1`) liga-se a dois switches Core diferentes através das interfaces **`Gi1/0`** e **`Gi1/1`**, garantindo redundância de caminho e gateway.

| Switch Core | Interface Core | Switch de Acesso | Interface Access | VLANs Permitidas | Protocolo FHRP |
| :--- | :---: | :--- | :---: | :---: | :--- |
| `CORE-SWI-1` | `Gi1/0` | `LAN1-SWI-1` | `Gi1/0` | `10-13` | HSRP (Active) |
| `CORE-SWI-3` | `Gi1/1` | `LAN1-SWI-1` | `Gi1/1` | `10-13` | HSRP (Standby) |
| `CORE-SWI-1` | `Gi1/1` | `LAN2-SWI-1` | `Gi1/1` | `20-23` | VRRP (Master) |
| `CORE-SWI-3` | `Gi1/0` | `LAN2-SWI-1` | `Gi1/0` | `20-23` | VRRP (Backup) |
| `CORE-SWI-2` | `Gi1/0` | `LAN3-SWI-1` | `Gi1/0` | `24-27` | GLBP (AVF) |
| `CORE-SWI-4` | `Gi1/1` | `LAN3-SWI-1` | `Gi1/1` | `24-27` | GLBP (AVG) |
| `CORE-SWI-2` | `Gi1/1` | `LAN4-SWI-1` | `Gi1/1` | `28-31` | HSRP (Active) |
| `CORE-SWI-4` | `Gi1/0` | `LAN4-SWI-1` | `Gi1/0` | `28-31` | HSRP (Standby) |

---

## 4. Ligações Access ↔ Access (Topologia Triangular L2)

As quatro LANs replicam exatamente o mesmo padrão de cablagem entre `SWI-1`, `SWI-2` e `SWI-3`. Todas as ligações operam como **Trunk IEEE 802.1Q** transportando as 4 VLANs do respetivo domínio LAN.

| Ligação Local | Interface A | Interface B | Função |
| :--- | :---: | :---: | :--- |
| `LANx-SWI-1` ↔ `LANx-SWI-2` | `Gi1/3` | `Gi1/3` | Uplink principal de `SWI-2` |
| `LANx-SWI-1` ↔ `LANx-SWI-3` | `Gi1/2` | `Gi1/2` | Uplink principal de `SWI-3` |
| `LANx-SWI-2` ↔ `LANx-SWI-3` | `Gi1/1` | `Gi1/1` | Link horizontal redundante (failover L2) |

> **Comportamento do Rapid PVST+:** A ligação triangular introduz um caminho alternativo físico em cada LAN. Em operação normal, o **Rapid PVST+** coloca uma extremidade do enlace `Gi1/1 ↔ Gi1/1` em estado *Alternate/Blocking* para evitar loops de camada 2. Se um uplink (`Gi1/2` ou `Gi1/3`) falhar, o protocolo converge para *Forwarding* no link redundante.

---

## 5. Ligações Access ↔ Dispositivos Finais (VPCs)

Todos os switches de acesso final usam o mesmo padrão de portas: **`Gi0/0`** para a primeira VLAN atribuída ao switch e **`Gi0/1`** para a segunda (ambas em modo `access` com `spanning-tree portfast`).

| Domínio | Switch de Acesso | Interface | Dispositivo Final | Interface Host | VLAN |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **LAN1** | `LAN1-SWI-2` | `Gi0/0` | `LAN1-VPC-1` | `eth0` | 10 |
| **LAN1** | `LAN1-SWI-2` | `Gi0/1` | `LAN1-VPC-2` | `eth0` | 11 |
| **LAN1** | `LAN1-SWI-3` | `Gi0/0` | `LAN1-VPC-3` | `eth0` | 12 |
| **LAN1** | `LAN1-SWI-3` | `Gi0/1` | `LAN1-VPC-4` | `eth0` | 13 |
| **LAN2** | `LAN2-SWI-2` | `Gi0/0` | `LAN2-VPC-1` | `eth0` | 20 |
| **LAN2** | `LAN2-SWI-2` | `Gi0/1` | `LAN2-VPC-2` | `eth0` | 21 |
| **LAN2** | `LAN2-SWI-3` | `Gi0/0` | `LAN2-VPC-3` | `eth0` | 22 |
| **LAN2** | `LAN2-SWI-3` | `Gi0/1` | `LAN2-VPC-4` | `eth0` | 23 |
| **LAN3** | `LAN3-SWI-2` | `Gi0/0` | `LAN3-VPC-1` | `eth0` | 24 |
| **LAN3** | `LAN3-SWI-2` | `Gi0/1` | `LAN3-VPC-2` | `eth0` | 25 |
| **LAN3** | `LAN3-SWI-3` | `Gi0/0` | `LAN3-VPC-3` | `eth0` | 26 |
| **LAN3** | `LAN3-SWI-3` | `Gi0/1` | `LAN3-VPC-4` | `eth0` | 27 |
| **LAN4** | `LAN4-SWI-2` | `Gi0/0` | `LAN4-VPC-1` | `eth0` | 28 |
| **LAN4** | `LAN4-SWI-2` | `Gi0/1` | `LAN4-VPC-2` | `eth0` | 29 |
| **LAN4** | `LAN4-SWI-3` | `Gi0/0` | `LAN4-VPC-3` | `eth0` | 30 |
| **LAN4** | `LAN4-SWI-3` | `Gi0/1` | `LAN4-VPC-4` | `eth0` | 31 |

---

## 6. Padrão de Nomenclatura Adotado

- **Core:** `CORE-SWI-{1..4}`
- **Access:** `LAN{1..4}-SWI-{1..3}` (`1` = agregação local, `2` = duas VLANs baixas, `3` = duas VLANs altas)
- **Dispositivos finais:** `LAN{1..4}-VPC-{1..4}`
