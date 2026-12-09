---
tipo: atividade
disciplina: Arquitetura e Manutenção de Computadores
turma: 1º Ano Informática — EEEP-AFS
professor: Olegário Neto
data: 2026-11-24
title: "Plantão de Perícia Técnica: 6 Prontuários Clínicos de Hardware e Boot"
resumo: "Estudo dirigido de diagnóstico interno de bancada (POST, energia, RAM, térmico, CMOS e armazenamento) preparatório para o Circuito Prático de Perícia."
---

# 🩺 Plantão de Perícia Técnica: Diagnóstico Interno de Hardware

> [!INFO] **Como funciona esta atividade (Treino para a Prova Prática da Próxima Semana!)**
> Na próxima semana faremos nosso **Circuito de Bancada estilo Medicina**: você passará por computadores reais abertos na bancada e terá poucos minutos — **sem tocar nem desmontar as peças ("Modo Perito: Mãos Para Trás")** — para observar os sintomas, identificar a falha exata e indicar a correção.  
> Hoje, em dupla, analisem os **6 Prontuários Clínicos** abaixo e anotem no caderno para cada caso:
> 1. **Suspeito Principal (Causa Raiz):** qual componente ou conector exato está causando o problema?
> 2. **Como Confirmar:** o que observar visualmente na placa-mãe, na BIOS ou medir no multímetro?
> 3. **Ação Corretiva:** qual o procedimento técnico seguro passo a passo para resolver?

---

## 📋 Parte 1 — Os 6 Prontuários de Bancada

### 🏥 Prontuário 01 — *"Liga tudo, mas a tela fica preta e apita!"*
* **Relato do usuário:** *"Depois que limparam o gabinete ontem, aperto o botão de ligar, o cooler do processador gira normalmente, mas o monitor fica em 'Sem Sinal' e a placa-mãe solta 3 bipes curtos seguidos, para, e repete."*
* **Inspeção visual na bancada:** Todos os cabos da fonte estão conectados, mas olhando os slots `DIMM` você nota que uma das presilhas brancas laterais do pente de memória está levemente aberta em relação à outra.
* **Responda no caderno:** (1) Causa Raiz · (2) Como confirmar · (3) Ação Corretiva segura.

---

### 🏥 Prontuário 02 — *"Computador completamente morto após remontagem"*
* **Relato do usuário:** *"Remontei a placa-mãe inteira dentro do gabinete, liguei o cabo de força na tomada e coloquei a chave da fonte no `I`, mas aperto o botão Power do gabinete e absolutamente nada acontece: nenhum LED acende e nenhuma ventoinha mexe."*
* **Inspeção visual na bancada:** Você testou a fonte no Testador ATX e ela está funcionando 100%. O conector grande de 24 pinos está firme na placa-mãe, mas no canto inferior direito (`F_PANEL`) os cabinhos coloridos finos do gabinete estão encaixados fora da ordem da serigrafia.
* **Responda no caderno:** (1) Causa Raiz · (2) Como confirmar · (3) Ação Corretiva segura.

---

### 🏥 Prontuário 03 — *"Gira o cooler, mas o processador não acorda"*
* **Relato do usuário:** *"Troquei a fonte do computador agora. Quando aperto Power, os coolers giram e o LED frontal acende, mas não dá nenhum bipe, o teclado não acende o `NumLock` e não sai imagem nenhuma no monitor."*
* **Inspeção visual na bancada:** Memórias RAM estão travadas com duplo clique. Porém, olhando o canto superior esquerdo da placa-mãe (perto do cooler do processador), há um conector fêmea quadrado de 4 pinos vazio, e um cabo amarelo e preto da fonte está solto ao lado.
* **Responda no caderno:** (1) Causa Raiz (qual é o nome técnico desse conector?) · (2) Por que o cooler girou mesmo assim? · (3) Ação Corretiva segura.

---

### 🏥 Prontuário 04 — *"Alerta vermelho logo após trocar a pasta térmica"*
* **Relato do usuário:** *"Troquei a pasta térmica certinho pelo método da gota. O PC deu vídeo na hora, mas travou numa tela preta escrita `CPU Fan Error! Press F1 to Run SETUP` e percebi que a hélice em cima do processador está imóvel."*
* **Inspeção visual na bancada:** O dissipador está bem preso em X, mas o cabinho de 4 fios da ventoinha está solto (ou foi encaixado por engano lá longe no pino `SYS_FAN2`, deixando o pino `CPU_FAN` vazio).
* **Responda no caderno:** (1) Causa Raiz · (2) Qual o risco se o usuário ignorar apertando `F1` e tentar usar o PC assim? · (3) Ação Corretiva segura.

---

### 🏥 Prontuário 05 — *"O computador com amnésia toda manhã"*
* **Relato do usuário:** *"Durante a tarde inteira no laboratório o computador funciona normal. Mas quando o vigia desliga o disjuntor geral da sala à noite, no dia seguinte o PC para na tela inicial pedindo `Press F1 to Continue` e o relógio do Windows volta para `01/01/2009 00:00`."*
* **Inspeção visual na bancada:** Ao medir a moeda metálica prateada da placa-mãe fora do soquete com o multímetro em tensão contínua (`20V DC`), o visor marca **`1,18 V`**.
* **Responda no caderno:** (1) Causa Raiz (qual componente e qual deveria ser a tensão normal dele?) · (2) Por que o problema só aparece quando desligam a tomada/disjuntor? · (3) Ação Corretiva completa (física + BIOS).

---

### 🏥 Prontuário 06 — *"Passou no POST, mas cadê o Windows?"*
* **Relato do usuário:** *"O computador ligou rápido, deu 1 bipe curto normal, mostrou o logo da placa-mãe, mas logo depois caiu numa tela preta dizendo: `Reboot and Select proper Boot device or Insert Boot Media in selected Boot device`."*
* **Inspeção visual na bancada:** Você entrou na BIOS (`Delete`) e viu na lista de armazenamento: `SATA Port 1: [Not Present]`, `SATA Port 2: [Not Present]`. Ao olhar dentro do gabinete, o SSD de 240 GB está parafusado na baia com o cabo da fonte plugado, mas o cabo achatado vermelho está pendurado solto.
* **Responda no caderno:** (1) Causa Raiz · (2) Como a tela da BIOS te ajudou a ter certeza de que era cabo solto antes mesmo de formatar o PC? · (3) Ação Corretiva segura.

---

## 🌐 Parte 2 — Ponte para as Próximas Aulas (Formatação vs. Deploy em Rede)

Responda também no caderno:

7. **Hardware OK × Sistema Corrompido:** Imagine o mesmo erro `Reboot and Select proper Boot device` do Prontuário 06, mas agora você entra na BIOS e vê **`SATA Port 1: [SSD Kingston 240GB]`** reconhecido normalmente e em 1º lugar no Boot! Nesse caso, adianta trocar o cabo SATA, ou qual é o verdadeiro problema da máquina?
8. **1 Máquina em Casa vs. 24 Máquinas no Laboratório:** Quando você precisa instalar o Windows 11 do zero em **apenas 1 computador** de um cliente doméstico, qual ferramenta física você usa? E por que, para preparar **18 a 24 máquinas idênticas** de um laboratório escolar ou empresa, os técnicos usam inicialização pela placa de rede (**Boot PXE + Servidor FOG**)?
