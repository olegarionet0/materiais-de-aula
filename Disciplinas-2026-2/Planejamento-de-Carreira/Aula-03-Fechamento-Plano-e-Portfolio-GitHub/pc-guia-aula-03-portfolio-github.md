---
tipo: guia
disciplina: Planejamento de Carreira
turma: 1º Ano Informática — EEEP-AFS
professor: Olegário Neto
data: 2026-11-25
title: "Guia Prático: Construindo seu Portfólio Profissional no GitHub"
resumo: "Passo a passo para finalizar o Plano de Carreira (Nota Parcial) e montar o Perfil + Portfólio no GitHub (Nota Bimestral)."
---

# 🐙 Guia Prático: Meu Portfólio Profissional no GitHub

> [!IMPORTANT] **Visão Geral das Suas 2 Notas no 4º Bimestre**
> * **Nota Parcial (`10,0 pts` — Entrega Hoje):** Arquivo `Meu Plano de Carreira em TI` com todas as **9 seções preenchidas** enviado no servidor local da sala (`:8000`).
> * **Nota Bimestral (`10,0 pts` — Projeto Prático em Dezembro):** Construção do seu **Perfil e Portfólio Inicial no GitHub** seguindo os 4 passos deste guia!

---

## ✅ Parte 0 — Checklist Final da Nota Parcial (20 min iniciais de hoje)

Antes de enviar (ou reenviar) seu arquivo `.md` no servidor da sala, confira estes 4 itens:
1. **Seção 4 (Ensino Superior):** você colocou uma **faculdade/universidade real** (ex.: *UFC, UNILAB, IFCE, Unifor, Estácio*)? *(Atenção: Alura, Udemy, Fundação Bradesco e Apple são cursos livres/empresas, ficam lá na Seção 2 de Hard Skills!).*
2. **Seção 8 (Linha do Tempo):** preencheu todas as metas de **Curto (`2026–2028`), Médio (`2029–2031`) e Longo Prazo (`2032+`)** sem deixar linhas `_____` vazias?
3. **Seção 9 (Links):** já colocou o link do seu **LinkedIn** e o link da sua conta no **GitHub** (`https://github.com/seu-usuario`)?
4. **Autoria:** escreveu suas justificativas com suas próprias palavras (sem copiar o texto do colega do lado)?

---

## 🚀 Passo 1 — Criando e Configurando sua Conta Profissional (`2,0 pts`)

Se o **LinkedIn** é onde você conta sua trajetória, o **GitHub** é onde os recrutadores de TI olham **o que você realmente sabe construir**.

1. Acesse **[github.com](https://github.com)** e clique em **Sign up** (use um e-mail pessoal seu que você continuará usando depois de se formar, não um e-mail temporário).
2. **Escolha um `Username` profissional:**
   * ✅ **Bons exemplos:** `joaogabriel-dev`, `mariabeatriz-ti`, `caiosilva`, `lucas-maia`
   * ❌ **Evite:** apelidos de jogos confusos (`xX_matador_2010_Xx`), números aleatórios longos ou nomes difíceis de soletrar numa entrevista.
3. No canto superior direito, clique na sua foto → **Your profile** → botão **Edit profile** e preencha:
   * **Avatar (Foto):** foto nítida do seu rosto (pode ser a mesma do LinkedIn!).
   * **Name:** seu Nome e Sobrenome reais.
   * **Bio:** uma frase direta dizendo quem você é e o que estuda. Exemplo:  
     *`Estudante do 1º Ano Técnico em Informática na EEEP-AFS | Foco em Desenvolvimento Web e Banco de Dados.`*
   * **Location:** `Redenção - CE, Brasil`
   * **Social accounts / Website:** cole o link público do seu perfil no **LinkedIn**!

---

## ✨ Passo 2 — Ativando o "Segredo" do `README` de Capa (`3,0 pts`)

O GitHub tem um recurso especial: se você criar um repositório com **exatamente o mesmo nome do seu `username`**, o arquivo `README.md` dele aparece automaticamente como um **painel de boas-vindas na capa do seu perfil**!

### Como criar passo a passo:
1. Clique no botão **`+`** (canto superior direito) → **New repository**.
2. Em **Repository name**, digite **exatamente** o seu `username` (você verá uma mensagem verde com um gatinho dizendo *"You found a secret! ... is a special repository"*).
3. Deixe marcado como **Public** (Público).
4. **Marque a caixinha `Add a README file`** (obrigatório!).
5. Clique no botão verde **Create repository**.

### Editando seu Cartão de Visitas em Markdown:
Clique no ícone do **lápis (`Edit this file`)** no canto direito do `README.md` e monte sua apresentação usando Markdown (adapte com os seus dados reais — não deixe colchetes `[ ]`!):

```markdown
# 👋 Olá! Eu sou [Seu Nome]

🎓 Estudante do **1º Ano do Curso Técnico em Informática** na **EEEP Adolfo Ferreira de Sousa** (Redenção - CE).  
🎯 **Objetivo atual:** Construir base sólida em TI rumo à área de **[Sua Área Alvo do Plano de Carreira]**.

---

### 🛠️ O que estou estudando agora (2026)
- 💻 **Programação & Lógica:** Primeiros algoritmos e resolução de problemas
- 🖥️ **Hardware & Sistemas:** Arquitetura de computadores, manutenção preventiva, BIOS/UEFI e Linux/Windows
- 🌐 **Ferramentas:** VS Code, Markdown e controle de versão no GitHub

---

### 🚀 Próximos Passos (Meu Plano de Ação)
- [ ] Aprofundar em **[Hard Skill 1 do seu Plano]**
- [ ] Praticar **[Hard Skill 2 do seu Plano]**
- [ ] Concluir projetos práticos para o meu portfólio técnico

---

### 📫 Onde me encontrar
- 🔗 **LinkedIn:** [Cole aqui o link do seu LinkedIn]
```

Clique no botão verde **Commit changes...**, escreva uma mensagem clara do que você fez (ex.: `Cria apresentacao inicial do meu perfil`) e confirme!

---

## 📂 Passo 3 — Criando seu Repositório de Portfólio do 1º Ano (`3,0 pts`)

Agora vamos criar um repositório real para guardar seus primeiros arquivos técnicos e aprender a organizar histórico de versões (*commits*).

1. Clique novamente em **`+`** → **New repository**.
2. Nome do repositório: **`portfolio-1ano-ti`**
3. Descrição curta: *`Projetos, exercícios e plano de carreira desenvolvidos no 1º Ano de Informática (EEEP-AFS).`*
4. Deixe **Public**, marque **`Add a README file`** e clique em **Create repository**.
5. Dentro deste repositório, você deve publicar **pelo menos 2 materiais reais seus** (usando **Add file → Upload files** ou **Create new file**):
   * **Item Obrigatório 1:** o seu arquivo **`plano-de-carreira.md`** revisado hoje!
   * **Item Obrigatório 2:** **pelo menos 1 código, página HTML ou resumo técnico** feito por você em alguma disciplina técnica do 1º ano (ex.: um script `.py` de Lógica, uma página `.html` ou um guia/resumo em `.md` sobre Hardware/Manutenção).
6. Edite o `README.md` do repositório `portfolio-1ano-ti` criando um **índice** que explique o que é cada arquivo guardado ali dentro.
7. **Regra de Ouro dos Commits:** evite deixar mensagens automáticas vazias como `Update README.md` em tudo. Escreva mensagens claras explicando cada mudança (ex.: `Adiciona plano de carreira atualizado`, `Inclui scripts iniciais de logica em Python`). Seu repositório deve ter **pelo menos 3 commits registrados**!
8. **Fixe no topo do perfil (*Pin*):** volte na página principal do seu perfil (`github.com/seu-usuario`), clique em **Customize your pins** e marque seus **2 repositórios** para ficarem em destaque!

---

## ⚡ Passo 4 — Validação "Commit Ao Vivo" em Dezembro (`2,0 pts`)

No dia da entrega final da **Nota Bimestral**, você mostrará seu link `github.com/seu-usuario` para o professor na bancada e fará **1 pequena atualização ao vivo em 1 minuto** (ex.: adicionar um item concluído no seu `README.md` ou subir um novo exercício com mensagem de *commit* correta), comprovando que você sabe usar o GitHub com autonomia!

---

## 📊 Resumo da Sua Pontuação na Nota Bimestral (`10,0 pts`)

| Etapa | O que será avaliado no seu `github.com/seu-usuario` | Valor |
|:---|:---|:---:|
| **1. Perfil Profissional** | Username adequado, foto nítida, Nome real, Bio técnica, Cidade e link do LinkedIn | **2,0 pts** |
| **2. `README` de Capa** | Repositório especial `usuario/usuario` ativo na capa com apresentação autoral em Markdown | **3,0 pts** |
| **3. Repo `portfolio-1ano-ti`** | Fixado no perfil (*Pin*), com `README` índice + Plano de Carreira + 1 código/material do 1º ano e 3+ *commits* claros | **3,0 pts** |
| **4. Autonomia Ao Vivo** | Realizar 1 edição/upload e *commit* na frente do professor na entrega final | **2,0 pts** |
