# Super-Lab Ethernet — Expansão e Redundância de Rede (HSRP, VRRP e GLBP)

Projeto de laboratório desenvolvido em **PNETLab** para a disciplina de Telecomunicações IV (Engenharia de Telecomunicações — UCAN), com foco em desenho hierárquico, segmentação L2/L3, encaminhamento dinâmico e comparação prática de protocolos de redundância de gateway (FHRP).

## Arquitetura da Topologia
![Topologia Super-Lab Ethernet](topology/topology.png)

- **Camada Core:** 4 switches Layer 3 interligados em anel físico para caminhos alternativos.
- **Camada Access:** Switches Layer 2 disponibilizando conectividade aos hosts finais.
- **Segmentação:** 4 domínios LAN subdivididos em 4 VLANs cada (**16 VLANs independentes**).

## Tecnologias e Protocolos
- **Switching & Redundância L2:** VLANs, trunks IEEE 802.1Q, EtherChannel, Rapid PVST+
- **Routing & Serviços:** Inter-VLAN Routing (SVI), OSPF, DHCP
- **Redundância de Gateway (FHRP):** HSRP, VRRP e GLBP
- **Ferramentas:** PNETLab, Cisco IOS, Eraser.io

## Metodologia e Validação
O laboratório foi implementado de forma incremental por blocos funcionais:
1. Topologia base, VLANs e trunks IEEE 802.1Q.
2. Prevenção de loops com Rapid PVST+ e agregação de links via EtherChannel.
3. Roteamento Inter-VLAN (SVI), OSPF no Core e atribuição automática via DHCP.
4. Implementação e testes comparativos de **HSRP**, **VRRP** e **GLBP**.
5. Simulação de falhas de interfaces/switches e medição de convergência.

## Estrutura do Repositório
- `topology/` — Diagrama lógico/físico e ficheiro do laboratório.
- `configs/` — Configurações dos switches Core e Access.
- `docs/` — Tabela de endereçamento e guia de troubleshooting.
- `evidence/` — Capturas de verificação e testes de failover.

## Autor
**Eugénio de Sousa Kaxinga** — Engenharia de Telecomunicações (UCAN) | Técnico de Suporte de TI & NOC N1  
- Portfólio: https://eugy0722.github.io/technical-engineering-portfolio/pt/index.html
- LinkedIn: https://www.linkedin.com/in/eugdesousakaxin-5b253325a/
