# Tabela de Endereçamento IP — Super-Lab Ethernet

Este documento apresenta o plano de endereçamento IPv4 completo da infraestrutura **Super-Lab Ethernet**, abrangendo redes agregadas, sub-redes por VLAN (`/26`), interfaces SVI dos switches Core, links ponto a ponto Core–Core (`/30`), interfaces Loopback (`/32`) e dispositivos finais (VPCs).

---

## 1. Resumo dos Domínios LAN e Protocolos FHRP

| Domínio  | Rede Agregada     | VLANs   | Protocolo FHRP | Switches Core Associados                       |
| :------- | :---------------- | :------ | :------------- | :--------------------------------------------- |
| **LAN1** | `192.168.10.0/24` | 10 – 13 | HSRP           | `CORE-SWI-1` (Active) / `CORE-SWI-3` (Standby) |
| **LAN2** | `192.168.20.0/24` | 20 – 23 | VRRP           | `CORE-SWI-1` (Master) / `CORE-SWI-3` (Backup)  |
| **LAN3** | `192.168.30.0/24` | 24 – 27 | GLBP           | `CORE-SWI-2` (AVF) / `CORE-SWI-4` (AVG)        |
| **LAN4** | `192.168.40.0/24` | 28 – 31 | HSRP           | `CORE-SWI-2` (Active) / `CORE-SWI-4` (Standby) |

---

## 2. Plano de Endereçamento das VLANs

Cada domínio `/24` está segmentado em quatro sub-redes **`/26`** (máscara `255.255.255.192`). O **Gateway Virtual (VIP)** corresponde ao último endereço utilizável de cada sub-rede.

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

| VLAN | Interface SVI | `CORE-SWI-1` (Active) | `CORE-SWI-3` (Standby) | VIP HSRP         | Máscara Prevista          |
| :--: | :------------ | :-------------------- | :--------------------- | :--------------- | :------------------------ |
|  10  | `Vlan10`      | `192.168.10.61`       | `192.168.10.60`        | `192.168.10.62`  | `/26` (`255.255.255.192`) |
|  11  | `Vlan11`      | `192.168.10.125`      | `192.168.10.124`       | `192.168.10.126` | `/26` (`255.255.255.192`) |
|  12  | `Vlan12`      | `192.168.10.189`      | `192.168.10.188`       | `192.168.10.190` | `/26` (`255.255.255.192`) |
|  13  | `Vlan13`      | `192.168.10.253`      | `192.168.10.252`       | `192.168.10.254` | `/26` (`255.255.255.192`) |

---

## 4. Links Ponto a Ponto Core–Core (EtherChannel Layer 3)

Os enlaces entre os switches Core em anel utilizam interfaces agregadas (`Port-channel`) com sub-redes **`/30`** (máscara `255.255.255.252`).

| Interface | Sub-rede     | IP Local     | IP Remoto    | Prefixo de Subrede |
| :-------- | :----------- | :----------- | :----------- | :----------------- |
| `Po12`    | `10.10.12.0` | `10.10.12.1` | `10.10.12.2` | /30                |
| `Po13`    | `10.10.13.0` | `10.10.13.1` | `10.10.13.2` | /30                |
| `Po34`    | `10.10.34.0` | `10.10.34.1` | `10.10.34.2` | /30                |
| `Po24`    | `10.10.24.0` | `10.10.24.1` | `10.10.24.2` | /30                |

---

## 5. Interfaces Loopback (OSPF Router-IDs)

| Equipamento | Interface | Endereço IPv4 | Função |
| :--- | :--- | :--- | :--- |
| `CORE-SWI-1` | `Loopback0` | `1.1.1.1/32` | Router-ID / Gestão |
| `CORE-SWI-2` | `Loopback0` | `2.2.2.2/32` | Router-ID / Gestão |
| `CORE-SWI-3` | `Loopback0` | `3.3.3.3/32` | Router-ID / Gestão |
| `CORE-SWI-4` | `Loopback0` | `4.4.4.4/32` | Router-ID / Gestão |

---

## 6. Dispositivos Finais (VPCs)

| Equipamento | VLAN | Switch de Acesso | Método / Endereço IP |
| :---------- | :--: | :--------------- | :------------------- |
| `VPC17`     |  12  | `LAN1-SWI-2`     | DHCP                 |
| `VPC21`     |  22  | `LAN2-SWI-2`     | DHCP                 |
| `VPC22`     |  23  | `LAN2-SWI-2`     | DHCP                 |
| `VPC23`     |  20  | `LAN2-SWI-3`     | DHCP                 |
| `VPC24`     |  21  | `LAN2-SWI-3`     | DHCP                 |
| `VPC27`     |  24  | `LAN3-SWI-2`     | DHCP                 |
| `VPC28`     |  25  | `LAN3-SWI-2`     | DHCP                 |
| `VPC25`     |  26  | `LAN3-SWI-3`     | DHCP                 |
| `VPC26`     |  27  | `LAN3-SWI-3`     | DHCP                 |
| `VPC32`     |  28  | `LAN4-SWI-2`     | DHCP                 |
| `VPC29`     |  29  | `LAN4-SWI-2`     | DHCP                 |
| `VPC30`     |  30  | `LAN4-SWI-3`     | DHCP                 |
| `VPC31`     |  31  | `LAN4-SWI-3`     | DHCP                 |

---

## 7. Referência de Política DHCP

Exemplo de exclusão padrão (evitando conflito com endereços estáticos e SVIs/VIPs):
- **Endereços reservados iniciais:** `.1` a `.9` (na respetiva sub-rede)
- **Endereços reservados finais (Core / VIP):** últimos 3 endereços utilizáveis da sub-rede `/26` (ex.: `192.168.40.60` a `192.168.40.62` na VLAN 28)