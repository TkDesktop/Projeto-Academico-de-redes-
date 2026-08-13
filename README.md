# 🚀 Projeto Integrador — Infraestrutura de TI & Redes

Documentação técnica e operacional do projeto de implantação de rede, segurança e suporte contínuo para a **Loja Busca Busca Make LTDA**, elaborado pela **Refedan Tech LTDA**.

---

## 📌 Visão Geral do Projeto

O objetivo deste projeto é implantar a infraestrutura de rede e informatizar a primeira loja de e-commerce da **Loja Busca Busca**, garantindo alta disponibilidade, segurança lógica e física, além de padronização segundo as melhores práticas de mercado.

* **SLA de Rede:** 98,5% de disponibilidade
* **Vigência do Contrato:** 12 meses
* **Valor Total do Projeto:** R$ 663.459,38
* **Manutenção Contínua:** R$ 15.000,00/mês

---

## 🏢 Envolvidos no Projeto

### 👨‍💻 Contratada: Refedan Tech LTDA
* **CNPJ:** 49.243.594/0001-50[cite: 1]
* **Endereço:** Rua Benjamin Constant, 6º andar, Centro, São Paulo - SP, CEP 01005-000
* **Equipe Técnica:**
  * **Tharyck Henrique Carvalho:** CEO / Representante *(Certificação Cisco CCNA)*
  * **Danilo Vieira Dos Santos:** Gerente de Projetos *(Certificação Ubiquiti UEWA)*[cite: 1]
  * **Carlos Henrique Moura Da Silva:** Engenheiro de Redes *(Certificação CompTIA A+)*
  * **Renan Brandão Fontes:** Técnico de Redes *(Certificação W3Schools Cyber Security)*[cite: 1, 2]
  * **Robert Inácio De Oliveira:** Analista de Segurança *(Certificação MikroTik MTCUME)*[cite: 1, 2]

### 🛍️ Contratante: Busca Busca Make LTDA
* **CNPJ:** 55.509.275/0001-47[cite: 1]
* **Endereço:** R. Barão de Ladário, 566 – Brás, São Paulo - SP, 03010-000[cite: 1]

---

## 🛠️ Especificação da Infraestrutura & Hardware

| Categoria | Equipamento / Componente | Detalhes & Quantidade |
| :--- | :--- | :--- |
| **Rack & Energia** | Rack Fechado 42U 19" (Furukawa) + Nobreak NHS Premium Senoidal 3000VA | 8 baterias, Patch Panels Cat.6 Soho Plus 24P, Organizadores e Coolers[cite: 1, 2] |
| **Cabeamento** | Cable Cat.6 Furukawa Soho Plus | 1.258,15 metros (5 caixas de 305m)[cite: 1] |
| **Roteamento Borda**| Cisco ISR 1100 Series (C1111X-8P) | Roteador Principal[cite: 1] |
| **Switches** | 1x Cisco Catalyst 9200 (48P) + 2x Cisco Catalyst 9200L (24P) | Core e Distribuição[cite: 1, 2] |
| **Firewall & Seg.** | SonicWall TZ350 + MikroTik RB2011UiAS-2HnD-IN | Proteção e Filtragem Lógica[cite: 1, 2] |
| **Servidores** | 3x Dell PowerEdge T160 | Servidores Principais[cite: 1, 2] |
| **Workstations** | 46 Desktops + 4 Notebooks Dell Pro 14 | Computadores para os Colaboradores[cite: 1, 2] |

---

## 🌐 Topologia de Rede & Configuração Lógica

A arquitetura adota uma **topologia hierárquica em árvore**:

```text
[INTERNET] ──► [Firewall MikroTik] ──► [Roteador Cisco ISR]
                                       │
                                       ▼
                             [Switches Cisco Catalyst]
                              ├── VLAN 20: Setor A (PCs & Impressoras)
                              ├── VLAN 30: Setor B (PCs & Impressoras)
                              └── Servidores Dell PowerEdge
