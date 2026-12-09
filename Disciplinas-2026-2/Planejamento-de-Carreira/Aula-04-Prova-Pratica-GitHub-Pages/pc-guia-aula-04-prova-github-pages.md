---
tipo: guia
disciplina: Planejamento de Carreira
turma: 1º Ano Informática — EEEP-AFS
professor: Olegário Neto
data: 2026-12-09
title: "Prova Prática (Nota Bimestral): Publicando Minha Página HTML no GitHub Pages"
resumo: "Roteiro passo a passo da Avaliação Bimestral para criar conta no GitHub, subir um repositório público com página HTML e colocá-la no ar via GitHub Pages."
---

# 🌐 Prova Prática (Nota Bimestral): Meu Primeiro Site no Ar com GitHub Pages

> [!IMPORTANT] **Como funciona a sua Nota Bimestral (`10,0 pontos`)**
> Nesta avaliação prática, você vai pegar a **página HTML que você já criou em outra disciplina** e publicá-la na internet real usando o **GitHub** e o **GitHub Pages** — gerando um link público que abre em qualquer celular ou computador!
>
> * **Etapa 1 (`2,0 pts`):** Ter sua conta própria criada e ativa no GitHub.
> * **Etapa 2 (`4,0 pts`):** Criar um repositório **Público** e subir os arquivos da sua página (com o arquivo principal chamado **`index.html`**).
> * **Etapa 3 (`4,0 pts`):** Ativar o **GitHub Pages** e entregar o link `https://seu-usuario.github.io/...` funcionando no servidor da sala (`:8000`).

> [!WARNING] **Regras de Laboratório (Leia antes de começar!)**
> 1. **Entrega Individual:** Mesmo que você tenha feito a página HTML em dupla na outra disciplina, **cada aluno deve criar sua própria conta no GitHub**, subir os arquivos no seu próprio repositório e gerar o seu próprio link.
> 2. **Computador Compartilhado:** Se houver dois alunos no mesmo computador, o segundo aluno deve abrir uma **Janela Anônima (`Ctrl + Shift + N`)** para criar/acessar sua conta sem misturar com o login do colega. Ao terminar, sempre clique na sua foto → **Sign out**.

---

## 📁 Passo 0 — Preparando o seu Arquivo HTML (2 minutos)

Antes de abrir o GitHub, localize no computador (ou baixe do seu Google Drive / Classroom / WhatsApp) a pasta da página HTML que você construiu na outra disciplina.

### ⚠️ A Regra de Ouro do `index.html`
Todo servidor web na internet procura automaticamente um arquivo chamado **`index.html`** (tudo em **letras minúsculas**) para saber qual é a página inicial do site.

1. Olhe o nome do seu arquivo principal:
   * Se ele já se chama **`index.html`**, está pronto!
   * Se ele se chama `site.html`, `pagina.html`, `trabalho.html` ou `Index.html` (com `I` maiúsculo), clique com o botão direito → **Renomear** e mude para **`index`**. *(Dica: se o Windows já esconde o `.html` no final, digite apenas `index` para não virar `index.html.html`!).*
2. Confira se existem outros arquivos junto com ele (como `style.css` ou uma pasta de imagens `img/`). Você vai precisar subir todos eles juntos no Passo 2!

---

## 👤 Passo 1 — Criando (ou Acessando) sua Conta no GitHub (`2,0 pts`)

> *Se você **já criou sua conta no GitHub** nas aulas passadas, basta clicar em **Sign in**, entrar na sua conta e pular direto para o **Passo 2**!*

1. Abra uma aba com o seu **e-mail pessoal (Gmail)** logado — o GitHub vai enviar um código numérico de confirmação para lá.
2. Em outra aba, acesse **[https://github.com](https://github.com)** e clique em **Sign up** (canto superior direito).
3. Preencha os dados com atenção:
   * **Email:** seu e-mail pessoal (que você continuará usando nos próximos anos do curso).
   * **Password:** crie uma senha forte e **anote no caderno ou salve no celular** para não esquecer!
   * **Username (Nome de usuário):** escolha um nome limpo e profissional, pois ele fará parte do endereço do seu site!
     * ✅ **Bons exemplos:** `ana-kezia`, `caiolucas-dev`, `pedrofelipe-ti`, `mariabeatriz-info`
     * ❌ **Evite:** apelidos confusos de jogos (`xX_killer99_Xx`) ou sequências gigantes de números.
4. Resolva o desafio visual de verificação na tela e clique em **Create account**.
5. Vá na aba do seu **Gmail**, copie o **código de 8 dígitos** enviado pelo GitHub e cole na tela para ativar sua conta!

---

## 📦 Passo 2 — Criando o Repositório e Subindo sua Página (`4,0 pts`)

Agora vamos criar a "pasta na nuvem" (repositório) onde os arquivos do seu site ficarão guardados.

### 2.1. Criar o Repositório Público
1. Logado no GitHub, clique no botão **`+`** (canto superior direito, perto da sua foto) → **New repository**.
2. Preencha exatamente assim:
   * **Repository name:** digite um nome curto, **sem espaços e sem acentos** (use traço `-`). Exemplo: `meu-primeiro-site` ou `projeto-web`.
   * **Description** *(opcional)*: `Minha primeira página HTML publicada na web.`
   * **Visibilidade:** deixe marcado **`Public`** (**Obrigatório!** No plano gratuito, o GitHub Pages não funciona se estiver em *Private*).
   * **Initialize this repository with:** marque a caixinha **`☑️ Add a README file`**.
3. Clique no botão verde **Create repository**.

### 2.2. Enviar os Arquivos da Página (`Upload files`)
1. Dentro do repositório recém-criado, clique no botão **`Add file`** → **`Upload files`**.
2. Abra a pasta do seu computador onde está o seu site, selecione o **`index.html`** (e também o `.css` e pastas de imagens, se sua página usar) e **arraste tudo para dentro do retângulo tracejado** do GitHub.
   > [!CAUTION] **Cuidado com a Subpasta!**
   > Arraste **os arquivos que estão dentro da pasta** (o `index.html` precisa aparecer solto na lista de envio), e **não** a pasta fechada inteira! Se o `index.html` ficar escondido dentro de uma subpasta, o link principal do site não vai encontrá-lo.
3. Aguarde a barra de carregamento de todos os arquivos terminar.
4. Role até o final da página, no quadro **Commit changes**:
   * Na primeira caixinha de texto, escreva: `Publica arquivos da minha pagina HTML`
   * Clique no botão verde **`Commit changes`**.

✅ **Verificação do Passo 2:** Na tela inicial do seu repositório, o arquivo **`index.html`** já deve estar aparecendo na lista junto com o `README.md`!

---

## 🚀 Passo 3 — Habilitando o GitHub Pages (`4,0 pts`)

Os arquivos já estão no GitHub, mas até agora ele só mostra o código-fonte. Vamos ligar o servidor web gratuito do GitHub para transformar seu código em um site real!

1. Dentro do seu repositório, olhe a barra de abas no topo (`<> Code`, `Issues`, `Pull requests`...) e clique na última aba: **`⚙️ Settings`** *(Configurações do repositório)*.
2. No menu lateral esquerdo, role um pouco para baixo até a seção *Code and automation* e clique em **`Pages`**.
3. Na área **Build and deployment**:
   * Em **Source**, mantenha `Deploy from a branch`.
   * Logo abaixo, em **Branch**, clique no botão onde está escrito **`None`** e selecione **`main`**.
   * Ao lado de `main`, mantenha a pasta **`/ (root)`**.
   * Clique no botão **`Save`**!
4. **Aguarde o site entrar no ar (1 a 2 minutos):**
   * O GitHub leva cerca de **60 a 90 segundos** para montar o site pela primeira vez.
   * Aguarde 1 minuto e aperte **`F5`** (Recarregar página) ali mesmo na tela **Settings → Pages**.
   * Quando estiver pronto, vai aparecer uma caixa no topo da tela dizendo:
     > 🌐 **Your site is live at** `https://seu-usuario.github.io/nome-do-repositorio/`
5. Clique no botão **`Visit site`** (ou no link) e comemore: **sua página HTML agora está publicada na internet!**

---

## 📤 Passo 4 — Entregando seus 2 Links na Prova (`:8000`)

Para registrar sua nota com o professor, abra uma nova aba no navegador e digite o endereço do servidor do laboratório anotado no quadro (ex.: `http://20.20.X.X:8000`).

Você vai preencher seu **Nome Completo** e colar **2 links diferentes** (cuidado para não inverter!):

| Campo do Formulário | Como é o formato do link | Onde copiar |
|:---|:---|:---|
| **1. Link do Repositório (Código)** | `https://github.com/seu-usuario/meu-primeiro-site` | Barra de endereço da aba **`<> Code`** do seu repositório |
| **2. Link do Site (GitHub Pages)** | `https://seu-usuario.github.io/meu-primeiro-site/` | Botão **`Visit site`** em *Settings → Pages* (repare no **`.github.io`**!) |

Clique em **Enviar Entrega da Prova** e aguarde a mensagem verde de confirmação na tela!

---

## 🆘 Socorro Rápido (Resolvendo Problemas Comuns)

### 1. "Abri o link `.github.io`, mas apareceu erro `404 There isn't a GitHub Pages site here`!"
* **Causa A:** Faz menos de 2 minutos que você clicou em *Save*. Espere mais 1 minuto e aperte `Ctrl + Shift + R` para recarregar sem cache.
* **Causa B:** Você esqueceu de clicar no botão **`Save`** ao escolher a branch `main` lá em *Settings → Pages*.

### 2. "Abri o link `.github.io`, mas em vez do meu site apareceu só um título branco (o texto do `README`)!"
* **Causa:** Seu arquivo HTML **não** está com o nome `index.html` (tudo minúsculo) ou está preso dentro de uma subpasta!
* **Como corrigir em 30 segundos direto no GitHub:**
  1. Volte na aba **`<> Code`** do seu repositório e clique no seu arquivo `.html`.
  2. Clique no ícone do **lápis (`Edit this file`)** no canto superior direito do código.
  3. Lá no topo, apague o nome antigo e digite **`index.html`** (se ele estava dentro de uma subpasta, apague o nome da pasta usando a tecla `Backspace` até sobrar só `index.html` na raiz).
  4. Clique no botão verde **`Commit changes...`** → **`Commit changes`** e aguarde 1 minuto para atualizar o site!

### 3. "Meu site abriu, mas ficou sem cores (CSS) ou as imagens sumiram!"
* **Causa:** Você subiu apenas o `index.html` e esqueceu de arrastar junto o arquivo `.css` ou a pasta de imagens!
* **Como corrigir:** Vá em `<> Code` → `Add file` → `Upload files`, arraste os arquivos `.css` / pasta de imagens que faltaram e clique em `Commit changes`.

---

## 🛟 Kit de Emergência (Somente com autorização do professor)

> *Perdeu completamente o arquivo HTML da outra disciplina porque o PC foi formatado e não tem cópia no Drive/Classroom? Avise o professor, abra o **VS Code** ou **Bloco de Notas**, cole o código abaixo, **personalize com os seus dados reais** e salve na Área de Trabalho exatamente como **`index.html`** para realizar a prova:*

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portfólio — Meu Nome</title>
  <style>
    body { font-family: Arial, sans-serif; background: #0f172a; color: #f8fafc; margin: 0; padding: 40px 20px; text-align: center; }
    .card { max-width: 600px; margin: 0 auto; background: #1e293b; padding: 32px; border-radius: 16px; border: 1px solid #334155; }
    h1 { color: #38bdf8; margin-bottom: 8px; }
    .tag { color: #94a3b8; font-size: 0.95rem; margin-bottom: 24px; }
    ul { text-align: left; line-height: 1.8; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Olá! Eu sou [TROQUE PELO SEU NOME COMPLETO]</h1>
    <p class="tag">1º Ano — Curso Técnico em Informática | EEEP Adolfo Ferreira de Sousa</p>
    <p>Esta é a minha primeira página web publicada na internet através do <strong>GitHub Pages</strong>.</p>
    <h3>O que estou aprendendo em TI:</h3>
    <ul>
      <li>Desenvolvimento Web (HTML e CSS)</li>
      <li>Arquitetura e Manutenção de Computadores</li>
      <li>Planejamento de Carreira e Portfólio no GitHub</li>
    </ul>
  </div>
</body>
</html>
```
