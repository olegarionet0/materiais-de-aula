---
tipo: guia-avaliacao
disciplina: Redes de Computadores
turma: 2º Ano Informática
semestre: 2026-2
professor: Olegário Neto
tema: "Avaliação Parcial Prática — Topologia IPv4, Wi-Fi, Serviços (DHCP/DNS/HTTP) e Diagnóstico no Packet Tracer"
data: 2026-12-01
tags:
  - eeep-afs
  - redes
  - avaliacao-parcial
  - packet-tracer
  - ipv4
  - wifi
---

# 🌐 Avaliação Parcial Prática: Rede Corporativa + Wi-Fi no Packet Tracer

> [!IMPORTANT] **Regras da Prova Prática**
> * **Formato:** Individual ou em dupla (conforme disponibilidade das bancadas).
> * **Ferramenta:** Cisco Packet Tracer + papel e caneta (Parte 1 obrigatória antes de configurar os equipamentos).
> * **Anti-cópia:** A sua rede **DEVE** usar o seu **número da chamada** no 3º octeto do IP (`192.168.[X].0/24`). Se for em dupla, usar o **menor número da chamada** entre os dois integrantes. Topologias com outro número de rede não serão aceitas.
> * **Sem navegador:** Durante a avaliação, mantenha navegadores fechados (sem pesquisas ou IAs).

---

## 📋 1. Regra da Sua Rede (Personalizada)

* **Identificador `[X]`:** Use o seu **nº da chamada** (ou o **menor nº da chamada** da dupla). Exemplo: nº 04 $\rightarrow$ `X = 4` $\rightarrow$ rede `192.168.4.0/24`.
* **Máscara de Sub-rede:** `255.255.255.0` (`/24`).

| Dispositivo | Interface / Modo | Endereço IPv4 | Máscara | Gateway Padrão | Servidor DNS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Roteador (1941/2911)** | `G0/0` (Estático) | `192.168.[X].1` | `255.255.255.0` | — | — |
| **Servidor** | `FastEthernet0` (Estático) | `192.168.[X].2` | `255.255.255.0` | `192.168.[X].1` | `192.168.[X].2` |
| **Roteador Wi-Fi (`WRT300N`)** | LAN (IP estático / DHCP Off) | `192.168.[X].3` | `255.255.255.0` | — | — |
| **PC-1** | `DHCP` (Cabo) | *(via DHCP)* | *(via DHCP)* | *(via DHCP)* | *(via DHCP)* |
| **PC-2** | `DHCP` (Cabo) | *(via DHCP)* | *(via DHCP)* | *(via DHCP)* | *(via DHCP)* |
| **Laptop-WiFi** | `DHCP` (Wireless) | *(via DHCP)* | *(via DHCP)* | *(via DHCP)* | *(via DHCP)* |
| **Smartphone-WiFi** | `DHCP` (Wireless) | *(via DHCP)* | *(via DHCP)* | *(via DHCP)* | *(via DHCP)* |

---

## 📝 2. Parte 1 — Planejamento no Papel (1,5 pt)

Antes de abrir o Packet Tracer, escreva em uma folha (com **nome completo e nº da chamada**):
1. Qual é o **Identificador de Rede (Network ID)** e qual é o **endereço de Broadcast** da sua rede `192.168.[X].0/24`?
2. Qual é o **primeiro IP válido** e o **último IP válido** para hosts nessa rede?
3. Preencha a tabela da Seção 1 substituindo `[X]` pelo seu **nº da chamada** (ou o menor nº da dupla).

> [!TIP] **Validação:** Mostre a folha ao professor antes de iniciar a configuração no Packet Tracer.

---

## 🖥️ 3. Parte 2 — Montagem e Configuração no Packet Tracer (4,0 pts)

### Passo 1: Topologia Física
1. Insira no palco:
   * `1` Roteador (`1941` ou `2911`)
   * `1` Switch (`2960`)
   * `1` Servidor (`Server-PT`)
   * `2` Computadores (`PC-PT`: `PC-1` e `PC-2`)
   * `1` Roteador Wi-Fi (`WRT300N`)
   * `2` Equipamentos Wireless (ex.: `1` `Laptop-PT` + `1` `Smartphone-PT`)
2. Conecte com cabo **Copper Straight-Through** até as luzes ficarem verdes:
   * Roteador (`G0/0`), Servidor, `PC-1` e `PC-2` ligados ao Switch (`2960`).
   * **Atenção no Roteador Wi-Fi (`WRT300N`):** conecte o cabo do Switch na porta **Ethernet 1 (LAN)** do `WRT300N` (não use a porta *Internet/WAN*, para que todos fiquem na mesma rede).

### Passo 2: Configuração do Roteador Principal (Gateway)
1. Configure a interface conectada ao Switch (`GigabitEthernet0/0`) com o IP `192.168.[X].1` e máscara `255.255.255.0`.
2. Ative a porta (**Port Status: On** ou comando `no shutdown`).

### Passo 3: Configuração do Servidor (`192.168.[X].2`)
1. **IP Configuration (Estático):** Configure IP, Máscara, Gateway (`192.168.[X].1`) e DNS (`192.168.[X].2`).
2. **Serviço DHCP (Services $\rightarrow$ DHCP):**
   * Ative o serviço (**On**).
   * Configure o pool `serverPool` com:
     * **Default Gateway:** `192.168.[X].1`
     * **DNS Server:** `192.168.[X].2`
     * **Start IP Address:** `192.168.[X].10`
     * **Subnet Mask:** `255.255.255.0`
     * **Maximum Number of Users:** `50`
   * Clique em **Save**.
3. **Serviço DNS (Services $\rightarrow$ DNS):**
   * Ative o serviço (**On**).
   * Crie um registro tipo **A Record**:
     * **Name:** `intranet.eeep.local`
     * **Address:** `192.168.[X].2`
   * Clique em **Add**.
4. **Serviço HTTP (Services $\rightarrow$ HTTP):**
   * Garanta que HTTP está **On**.
   * Edite o arquivo `index.html` colocando um título `<h1>` com o **seu nome completo (ou da dupla)** e o **nº da chamada**.

### Passo 4: Configuração do Roteador Wi-Fi (`WRT300N`) e Dispositivos Wireless
1. **No `WRT300N` (aba GUI $\rightarrow$ Setup $\rightarrow$ Basic Setup):**
   * Em **Network Setup (Router IP)**, defina:
     * **IP Address:** `192.168.[X].3` (Subnet Mask `255.255.255.0`).
     * **DHCP Server:** marque **Disable** (quem entrega os IPs é o Servidor central, evitando conflito!).
   * Clique em **Save Settings** no final da página.
2. **No `WRT300N` (aba GUI $\rightarrow$ Wireless):**
   * Em **Basic Wireless Settings**, altere o **Network Name (SSID)** para `EEEP-WiFi-[X]` e clique em **Save Settings**.
   * Em **Wireless Security**, escolha **WPA2 Personal** e defina a senha `eeep2026` (clique em **Save Settings**).
3. **No `Laptop-PT`:**
   * Na aba **Physical**, desligue o botão do laptop, remova a placa de rede cabeada e encaixe o módulo wireless **WPC300N**, depois ligue novamente.
   * Em **Desktop $\rightarrow$ PC Wireless $\rightarrow$ Connect**, conecte no SSID `EEEP-WiFi-[X]` com a senha `eeep2026`.
4. **No `Smartphone-PT`:**
   * Em **Config $\rightarrow$ Wireless0**, preencha o **SSID** `EEEP-WiFi-[X]`, marque **WPA2-PSK** e digite a senha `eeep2026`.

### Passo 5: Configuração dos Clientes Cabeados (`PC-1` e `PC-2`)
1. Em **Desktop $\rightarrow$ IP Configuration**, marque **DHCP** nos dois PCs.
2. Verifique se todos os 4 clientes (`PC-1`, `PC-2`, `Laptop` e `Smartphone`) receberam IPs a partir de `192.168.[X].10` (não pode aparecer `169.254.x.x`).

---

## 🔍 4. Parte 3 — Testes de Conectividade e Validação (1,5 pt)

Execute e **deixe as janelas abertas** para conferência do professor:
1. No **Command Prompt** do `PC-1`:
   * `ipconfig /all` (confirmar IP, Máscara, Gateway e DNS recebidos).
   * `ping 192.168.[X].1` (alcance ao Gateway).
   * `ping 192.168.[X].2` (alcance ao Servidor).
   * `arp -a` (tabela MAC aprendida na rede).
2. No **Command Prompt** do `Laptop-WiFi`:
   * `ipconfig` e `ping 192.168.[X].2` (comprovando comunicação entre rede Wi-Fi e rede cabeada).
3. No **Web Browser** do `PC-2` e do `Smartphone-WiFi`:
   * Acesse `http://intranet.eeep.local` — a página com o seu nome e nº da chamada deve carregar nos dois.
4. Salve o arquivo como `parcial-rc-chamada-[X].pkt`.

---

## ⚡ 5. Parte 4 & 5 — Desafio Ao Vivo + Arguição (3,0 pts)

* **Desafio Ao Vivo (1,5 pt):** Nos 20 minutos finais, o professor irá propor um ajuste rápido ou diagnóstico de falha (*Break-Fix*) diretamente na sua bancada.
* **Arguição Individual (1,5 pt):** Ao chamar o professor para corrigir, cada integrante responderá a 1 pergunta rápida (30s) sobre a rede montada.
