---
tipo: runbook
resumo: "Guia oficial da Avaliação Prática do 4º Bimestre (Parcial + Bimestral) de Design Gráfico: Protótipo Interativo StreamVibe 2.0 no Figma com visto na bancada."
title: "Avaliação Prática 4º Bimestre: Protótipo Interativo StreamVibe 2.0"
disciplina: "Design Gráfico"
professor: "Olegário Neto"
data: "2026-12-16"
status: "ativo"
---
0
<div class="teacher-only">

### 👨‍🏫 Notas do Professor (Lembretes)
* [ ] Projetar os slides (`dg-slides-aula-06.html`) e fazer a mini-demo de 7 minutos (`Position: Fixed` + `Open overlay`) antes de liberar a produção.
* [ ] Alunos que perderam o arquivo do 3º bimestre devem usar imediatamente `dg-modelo-streamvibe-base.html` (da Aula 05) para copiar as 3 telas base.
* [ ] Começar o **Visto Relâmpago na Bancada** assim que os primeiros alunos finalizarem (por volta dos 55–60 min), usando a ficha impressa `dg-rubrica-ficha-impressao-4bim.html`.

</div>

# 🎬 Avaliação Prática 4º Bimestre: StreamVibe 2.0 (Figma)

> [!info] **Como funcionam as DUAS notas de hoje (Parcial + Bimestral)**
> No 3º bimestre você entregou as **3 telas estáticas** do aplicativo *StreamVibe*. Hoje vamos fechar o **4º bimestre** com **duas notas independentes** avaliadas diretamente no **Visto na Bancada** no modo **Play (`▶`)**:
> 1. **Nota Parcial (`10,0 pts`):** Interatividade Base — dar vida às 3 telas iniciais (navegação, botão `Back` e carrossel horizontal deslizante).
> 2. **Nota Bimestral (`10,0 pts`):** Expansão *StreamVibe 2.0* — adicionar **+2 telas novas**, rolagem vertical com barra inferior fixa, **1 modal (`Open overlay`)** e demonstrar tudo funcionando na bancada.

---

## 🛠️ 1. Preparação Rápida (5 min)

Antes de começar:
* [ ] Abra o [Figma](https://www.figma.com/) e carregue o seu projeto do **StreamVibe** (Login, Cadastro e Home).
* [ ] Verifique no painel esquerdo (*Layers*) se **nenhum texto, ícone ou botão está flutuando fora dos Frames**.
* [ ] **Referência visual de todas as telas (exemplos prontos):** [**🖼️ Clique Aqui para Abrir as Imagens de Exemplo das 7 Telas (StreamVibe 2.0)**](https://olegarionet0.github.io/materiais-de-aula/Disciplinas-2026-2/Design-Grafico/Aula-06-Avaliacao-4Bim-Prototipo-StreamVibe/dg-wireframes-streamvibe-2-exemplos.html) *(Login, Cadastro, Home Rolável, Detalhes, Busca, Perfil e Modal `Open overlay`, com botão para ligar/desligar as anotações do Figma)*.
* [ ] **Perdeu seu arquivo da Aula 04?** Abra **`dg-modelo-streamvibe-base.html`** na pasta da **Aula 05** no portal de materiais, clique em *"Copiar Todas as 3 Telas"*, cole (`Ctrl + V`) no Figma, desagrupe (`Ctrl + Shift + G`) e transforme cada tela em Frame (`Ctrl + Alt + G`).

---

## 🟢 2. Bloco A — Nota Parcial (10,0 pts): Prototipagem Base

> [!tip] **Faça este bloco primeiro!**
> Garanta estes 3 requisitos funcionando antes de criar as telas novas. Assim sua **Nota Parcial** já fica protegida.

| Critério | O que deve funcionar no modo Play (`▶`) | Pontos |
| :---: | :--- | :---: |
| **P1** | **Navegação Base Completa:** `Login → Home` (botão Entrar), `Login → Cadastro` (link Criar Conta), `Cadastro → Home` (botão Cadastrar) e seta **Voltar (`Back`)** no Cadastro. | **3,5 pts** |
| **P2** | **Carrossel Horizontal Deslizante:** Capa dos filmes dentro de um sub-frame com `Clip content` marcado (Design) + `Overflow: Horizontal` (Prototype), deslizando lateralmente sem cortar errado. | **3,5 pts** |
| **P3** | **Enquadramento e Moldura Device:** Nenhum elemento desaparecendo no `Play` (tudo dentro dos Frames), `Device` configurado (ex.: *iPhone 14 & 15 Pro*) e transições aplicadas (`Dissolve` ou `Slide in`). | **3,0 pts** |

---

## 🟣 3. Bloco B — Nota Bimestral (10,0 pts): Expansão StreamVibe 2.0

Com a base rodando sem erros, evolua o seu aplicativo para a versão **2.0**:

| Critério | O que deve funcionar no modo Play (`▶`) | Pontos |
| :---: | :--- | :---: |
| **B1** | **+2 Telas Novas Conectadas (Total: 5 telas):**<br>1) **Tela de Detalhes do Filme/Série:** abre ao clicar em uma capa do carrossel (ou banner) e mostra capa grande, título, sinopse, nota/ano, botão **"▶ Assistir"** e seta **`Back`**.<br>2) **Tela de Busca ou Perfil:** acessada pelos ícones da barra inferior (com barra de pesquisa + gêneros, ou avatar + listas/botão *Sair*). | **3,5 pts** |
| **B2** | **Rolagem Vertical + Barra Inferior Fixa:**<br>• Frame `Home` mais alto que a tela do celular (ex.: `390 × 1200 px`) com **pelo menos 2 carrosséis horizontais** (ex.: *Em Alta* e *Séries*) e rolagem `Vertical`.<br>• **Bottom Bar** (*Início · Buscar · Perfil*) travada na parte inferior com **`Position: Fixed`** enquanto a página rola. | **2,5 pts** |
| **B3** | **1 Pop-up / Modal com `Open overlay`:**<br>Ao clicar em **"▶ Assistir"** (na tela Detalhes) ou **"Sair"** (no Perfil), abre um card sobreposto com fundo escurecido e fechamento ao clicar fora. | **2,0 pts** |
| **B4** | **Visto na Bancada (Demonstração + Autoria):**<br>Apresentar o fluxo completo em ~1 minuto no `Play` para o professor e responder a **1 pergunta técnica rápida** sobre como configurou o protótipo. | **2,0 pts** |

---

## ⚡ 4. Mini Passo a Passo dos 2 Recursos Novos

### A. Como fazer a Home Rolar + Barra Inferior Fixa (`Fixed`)
1. Selecione o Frame **Home** na aba **Design** e puxe a borda de baixo para aumentar a altura (ex.: de `844 px` para **`1200 px`**).
2. Duplique seu primeiro carrossel (`Ctrl + D`), posicione abaixo com outro título (ex.: *"Continuar Assistindo"* ou *"Séries em Alta"*) e confira se ambos têm `Clip content` + `Overflow: Horizontal`.
3. Na parte inferior da tela visível (por volta de `Y = 770 px`), crie um retângulo escuro (`390 × 74 px`) com 3 ícones/textos: **Início**, **Buscar** e **Perfil**. Agrupe ou coloque num sub-frame chamado `Bottom Bar`.
4. Mude para a aba **Prototype** (`Shift + E`):
   * Clique no Frame **Home** → em *Scroll behavior → Overflow*, escolha **`Vertical`**.
   * Clique na **`Bottom Bar`** → em *Scroll behavior → Position*, mude de *Scroll with parent* para **`Fixed (stay in place)`**.
5. Conecte os ícones da `Bottom Bar` às respectivas telas (`Home` e `Busca/Perfil`).

### B. Como fazer o Pop-up / Modal (`Open overlay`) em 4 cliques
1. **Fora** das telas do celular (no espaço cinza ao lado), pressione `F` e crie um Frame pequeno (ex.: **`320 × 210 px`**, fundo `#1C1F26`, bordas arredondadas `16 px`).
2. Dentro dele, coloque um título (ex.: *"▶ Player StreamVibe"* ou *"Deseja sair da conta?"*), uma frase curta e um botão *"Fechar"* (ou *"Confirmar"*).
3. Na aba **Prototype** (`Shift + E`), puxe a seta azul do botão **"▶ Assistir"** (ou **"Sair"**) até esse Frame pequeno.
4. Na janela *Interaction details*:
   * Mude **Action** de `Navigate to` para **`Open overlay`**.
   * Em *Overlay position*, deixe **`Centered`**.
   * Marque **`Close when clicking outside`** e **`Add background`** (preto, `60%`).
   * *(Opcional)* No botão *"Fechar"* dentro do modal, adicione a interação `On click` → **`Close overlay`**.

---

## ✅ 5. Antes de Chamar o Professor para o Visto na Bancada

Teste este roteiro no botão **Play (`▶`)** para garantir nota máxima em menos de 1 minuto:
1. [ ] Clicar em **"Criar conta"** (Login → Cadastro) e depois clicar em **Voltar (`Back`)**.
2. [ ] Clicar em **"Entrar"** (Login → Home).
3. [ ] Deslizar os **2 carrosséis para o lado** e **rolar a Home para baixo** mostrando a `Bottom Bar` fixa.
4. [ ] Clicar em uma **capa de filme** para abrir a **Tela de Detalhes** e clicar em **"▶ Assistir"** para abrir o **Modal (`Open overlay`)**.
5. [ ] Navegar até a tela de **Busca ou Perfil** pela `Bottom Bar` e retornar à **Home**.

---

## 🎥 6. Plano B (Apenas para Faltosos ou Quem Não Concluiu o Visto em Sala)

Quem não passar pelo visto presencial na bancada deve enviar até o prazo definido pelo professor:
1. **Vídeo curto de até 60 segundos:** grave com o celular filmando a tela do computador (ou rodando o protótipo no celular) enquanto você **narra e demonstra todos os 5 passos do checklist acima** (sem edição).
2. **Link público do Figma:** botão **Share** → `Anyone with the link` → **`can view`** → copiar link e enviar junto com o vídeo.
