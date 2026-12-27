# Tabela de Endereçamento IP e Mapeamento Físico — Super-Lab Ethernet

Este documento apresenta o plano de endereçamento IPv4 definitivo e o mapeamento físico de interfaces da infraestrutura **Super-Lab Ethernet**, abrangendo redes agregadas, sub-redes por VLAN (`/26`), SVIs dos switches Core, links Core–Core (`/30`), Loopbacks (`/32`), interligações Core–Access–Access e dispositivos finais (16 VPCs).

---

## 1. Resumo dos Domínios LAN e Protocolos FHRP

| Domínio | Rede Agregada | VLANs | Protocolo FHRP | Switches Core Associados |
| :--- | :--- | :---: | :--- | :--- |
| **LAN1** | `192.168.10.0/24` | 10 – 13 | HSRP | `CORE-SWI-1` (Active) / `CORE-SWI-3` (Standby) |
| **LAN2** | `192.168.20.0/24` | 20 – 23 | VRRP | `CORE-SWI-1` (Master) / `CORE-SWI-3` (Backup) |
| **LAN3** | `192.168.30.0/24` | 24 – 27 | GLBP | `CORE-SWI-2` (AVF) / `CORE-SWI-4` (AVG) |
| **LAN4** | `192.168.40.0/24` | 28 – 31 | HSRP | `CORE-SWI-2` (Active) / `CORE-SWI-4` (Standby) |

---

## 2. Plano de Endereçamento das VLANs

Cada domínio `/24` está segmentado em quatro sub-redes **`/26`** (`255.255.255.192`). O **Gateway Virtual (VIP)** corresponde ao último endereço utilizável de cada sub-rede.

| LAN | VLAN | Sub-rede | Máscara | Primeiro Host | Último Host | Gateway Virtual (VIP) |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **LAN1** | 10 | `192.168.10.0/26` | `255.255.255.192` | `192.168.10.1` | `192.168.10.62` | `192.168.10.62` |
| **LAN1** | 11 | `192.168.10.64/26` | `255.255.255.192` | `192.168.10.65` | `192.168.10.126` | `192.168.10.126` |
| **LAN1** | 12 | `192.168.10.128/26` | `255.255.255.192` | `192.168.10.129` | `192.168.10.190` | `192.168.10.190` |
| **LAN1** | 13 | `192.168.10.192/26` | `255.255.255.192` | `192.168.10.193` | `192.168.10.254` | `192.168.10.254` |
| **LAN2** | 20 | `192.168.20.0/26` | `255.255.255.192` | `192.168.20.1` | `192.168.20.62` | `192.168.20.62` |
| **LAN2** | 21 | `192.168.20.64/26` | `255.255.255.192` | `192.168.20.65` | `192.168.20.126` | `192.168.20.126` |
| **LAN2** | 22 | `192.168.20.128/26` | `255.255.255.192` | `192.168.20.129` | `192.168.20.190` | `192.168.20.190` |
| **LAN2** | 23 | `192.168.20.192/26` | `255.255.255.192` | `192.168.20.193` | `192.168.20.254` | `192.168.20.254` |
| **LAN3** | 24 | `192.168.30.0/26` | `255.255.255.192` | `192.168.30.1` | `192.168.30.62` | `192.168.30.62` |
| **LAN3** | 25 | `192.168.30.64/26` | `255.255.255.192` | `192.168.30.65` | `192.168.30.126` | `192.168.30.126` |
| **LAN3** | 26 | `192.168.30.128/26` | `255.255.255.192` | `192.168.30.129` | `192.168.30.190` | `192.168.30.190` |
| **LAN3** | 27 | `192.168.30.192/26` | `255.255.255.192` | `192.168.30.193` | `192.168.30.254` | `192.168.30.254` |
| **LAN4** | 28 | `192.168.40.0/26` | `255.255.255.192` | `192.168.40.1` | `192.168.40.62` | `192.168.40.62` |
| **LAN4** | 29 | `192.168.40.64/26` | `255.255.255.192` | `192.168.40.65` | `192.168.40.126` | `192.168.40.126` |
| **LAN4** | 30 | `192.168.40.128/26` | `255.255.255.192` | `192.168.40.129` | `192.168.40.190` | `192.168.40.190` |
| **LAN4** | 31 | `192.168.40.192/26` | `255.255.255.192` | `192.168.40.193` | `192.168.40.254` | `192.168.40.254` |

---

## 3. Endereçamento das SVIs dos Switches Core (LAN1 — HSRP)

| VLAN | Interface SVI | `CORE-SWI-1` (Active) | `CORE-SWI-3` (Standby) | VIP HSRP | Máscara |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 10 | `Vlan10` | `192.168.10.61` | `192.168.10.60` | `192.168.10.62` | `/26` (`255.255.255.192`) |
| 11 | `Vlan11` | `192.168.10.125` | `192.168.10.124` | `192.168.10.126` | `/26` (`255.255.255.192`) |
| 12 | `Vlan12` | `192.168.10.189` | `192.168.10.188` | `192.168.10.190` | `/26` (`255.255.255.192`) |
| 13 | `Vlan13` | `192.168.10.253` | `192.168.10.252` | `192.168.10.254` | `/26` (`255.255.255.192`) |

---

## 4. Links Ponto a Ponto Core–Core (EtherChannel Layer 3)

| Interface | Sub-rede | IP Local | IP Remoto | Prefixo |
| :--- | :--- | :--- | :--- | :---: |
| `Po12` | `10.10.12.0` | `10.10.12.1` | `10.10.12.2` | `/30` |
| `Po13` | `10.10.13.0` | `10.10.13.1` | `10.10.13.2` | `/30` |
| `Po34` | `10.10.34.0` | `10.10.34.1` | `10.10.34.2` | `/30` |
| `Po24` | `10.10.24.0` | `10.10.24.1` | `10.10.24.2` | `/30` |

---

## 5. Interfaces Loopback (OSPF Router-IDs)

| Equipamento | Interface | Endereço IPv4 | Função |
| :--- | :--- | :--- | :--- |
| `CORE-SWI-1` | `Loopback0` | `1.1.1.1/32` | Router-ID / Gestão |
| `CORE-SWI-2` | `Loopback0` | `2.2.2.2/32` | Router-ID / Gestão |
| `CORE-SWI-3` | `Loopback0` | `3.3.3.3/32` | Router-ID / Gestão |
| `CORE-SWI-4` | `Loopback0` | `4.4.4.4/32` | Router-ID / Gestão |

---

## 6. Mapeamento Físico de Interfaces (Core ↔ Access ↔ Access)

### 6.1. Enlaces Core ↔ Agregação Local (`LANx-SWI-1`)

| Switch Core | Interface Core | Switch de Acesso | Interface Access | Modo / VLANs |
| :--- | :--- | :--- | :--- | :--- |
| `CORE-SWI-1` | `Gi1/0` | `LAN1-SWI-1` | `Gi1/0` | Trunk 802.1Q (`10-13`) |
| `CORE-SWI-1` | `Gi1/1` | `LAN2-SWI-1` | `Gi1/1` | Trunk 802.1Q (`20-23`) |
| `CORE-SWI-3` | `Gi1/0` | `LAN2-SWI-1` | `Gi1/0` | Trunk 802.1Q (`20-23`) |
| `CORE-SWI-3` | `Gi1/1` | `LAN1-SWI-1` | `Gi1/1` | Trunk 802.1Q (`10-13`) |
| `CORE-SWI-2` | `Gi1/0` | `LAN3-SWI-1` | `Gi1/0` | Trunk 802.1Q (`24-27`) |
| `CORE-SWI-2` | `Gi1/1` | `LAN4-SWI-1` | `Gi1/1` | Trunk 802.1Q (`28-31`) |
| `CORE-SWI-4` | `Gi1/0` | `LAN4-SWI-1` | `Gi1/0` | Trunk 802.1Q (`28-31`) |
| `CORE-SWI-4` | `Gi1/1` | `LAN3-SWI-1` | `Gi1/1` | Trunk 802.1Q (`24-27`) |

### 6.2. Topologia Triangular na Camada de Acesso (Padrão Idêntico nas 4 LANs)

Cada domínio LAN forma um triângulo fechado entre os três switches de acesso para redundância física em Layer 2:

| Ligação Local | Interface A | Interface B | Função |
| :--- | :--- | :--- | :--- |
| `LANx-SWI-1 ↔ LANx-SWI-2` | `Gi1/3` | `Gi1/3` | Trunk 802.1Q (todas as VLANs do domínio LAN) |
| `LANx-SWI-1 ↔ LANx-SWI-3` | `Gi1/2` | `Gi1/2` | Trunk 802.1Q (todas as VLANs do domínio LAN) |
| `LANx-SWI-2 ↔ LANx-SWI-3` | `Gi1/1` | `Gi1/1` | Trunk 802.1Q (link redundante de failover L2) |

> **Prevenção de loops (Rapid PVST+):** Por formar um anel físico (triângulo) entre `SWI-1`, `SWI-2` e `SWI-3`, o **Rapid PVST+** coloca em estado *Alternate/Blocking* uma das extremidades do enlace redundante (`Gi1/1 ↔ Gi1/1`) em condições normais. Em caso de queda de um uplink para o `SWI-1`, a porta bloqueada converge rapidamente para *Forwarding*, preservando a conectividade da VLAN afetada.

---

## 7. Dispositivos Finais (16 VPCs — Padrão `LAN{id}-VPC-{n}`)

| Equipamento | Domínio | VLAN | Switch de Acesso | Porta Access | Método |
| :--- | :---: | :---: | :--- | :---: | :---: |
| `LAN1-VPC-1` | LAN1 | 10 | `LAN1-SWI-2` | `Gi0/0` | DHCP |
| `LAN1-VPC-2` | LAN1 | 11 | `LAN1-SWI-2` | `Gi0/1` | DHCP |
| `LAN1-VPC-3` | LAN1 | 12 | `LAN1-SWI-3` | `Gi0/0` | DHCP |
| `LAN1-VPC-4` | LAN1 | 13 | `LAN1-SWI-3` | `Gi0/1` | DHCP |
| `LAN2-VPC-1` | LAN2 | 20 | `LAN2-SWI-2` | `Gi0/0` | DHCP |
| `LAN2-VPC-2` | LAN2 | 21 | `LAN2-SWI-2` | `Gi0/1` | DHCP |
| `LAN2-VPC-3` | LAN2 | 22 | `LAN2-SWI-3` | `Gi0/0` | DHCP |
| `LAN2-VPC-4` | LAN2 | 23 | `LAN2-SWI-3` | `Gi0/1` | DHCP |
| `LAN3-VPC-1` | LAN3 | 24 | `LAN3-SWI-2` | `Gi0/0` | DHCP |
| `LAN3-VPC-2` | LAN3 | 25 | `LAN3-SWI-2` | `Gi0/1` | DHCP |
| `LAN3-VPC-3` | LAN3 | 26 | `LAN3-SWI-3` | `Gi0/0` | DHCP |
| `LAN3-VPC-4` | LAN3 | 27 | `LAN3-SWI-3` | `Gi0/1` | DHCP |
| `LAN4-VPC-1` | LAN4 | 28 | `LAN4-SWI-2` | `Gi0/0` | DHCP |
| `LAN4-VPC-2` | LAN4 | 29 | `LAN4-SWI-2` | `Gi0/1` | DHCP |
| `LAN4-VPC-3` | LAN4 | 30 | `LAN4-SWI-3` | `Gi0/0` | DHCP |
| `LAN4-VPC-4` | LAN4 | 31 | `LAN4-SWI-3` | `Gi0/1` | DHCP |

---

## 8. Referência de Política DHCP

Exclusão padrão aplicada por sub-rede `/26` para evitar conflito com IPs reservados, SVIs e VIPs:
- **Endereços reservados iniciais:** `.1` a `.9` (na respetiva sub-rede)
- **Endereços reservados finais (Core / VIP):** últimos 3 endereços utilizáveis da sub-rede `/26` (ex.: `192.168.40.60` a `192.168.40.62` na VLAN 28)