# ✦ Discover your zodiac sign

Site interativo de astrologia em português brasileiro, com relógio em tempo real, buscador de signo por data de nascimento e consulta rápida de signos e meses. Feito em **HTML, CSS e JavaScript puro** — sem frameworks, sem build, um único arquivo.

## 🔗 Demo

Depois de publicar no GitHub Pages (veja o passo a passo abaixo), coloque aqui o link do site:

```
https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/
```

## ✨ Funcionalidades

- **Relógio em tempo real** (canto superior direito) — data e hora atualizadas a cada segundo, com o signo correspondente ao dia atual, recalculado automaticamente à meia-noite.
- **Buscador de signo** (centro da página) — o usuário digita a data de nascimento e vê imediatamente o signo correspondente, com 3 parágrafos sobre as características de quem nasce naquele período.
- **Tabela dos 12 signos** (lado esquerdo) — grade de 4 colunas; ao clicar em um signo, aparecem na hora suas principais características.
- **Tabela dos 12 meses** (lado direito) — grade de 4 colunas; ao clicar em um mês, aparecem os signos daquele mês com as datas exatas de início e término de cada um.
- **100% responsivo** — se adapta a celular, tablet e desktop.
- **Acessível** — áreas de resultado com `aria-live` (leitores de tela anunciam as mudanças automaticamente), foco de teclado visível e suporte a `prefers-reduced-motion`.

## 🛠️ Tecnologias

- HTML5
- CSS3 (variáveis CSS, Grid, Flexbox)
- JavaScript (Vanilla JS, sem dependências)
- Fontes: [Cinzel](https://fonts.google.com/specimen/Cinzel) e [Manrope](https://fonts.google.com/specimen/Manrope), via Google Fonts

## 📁 Estrutura do projeto

```
.
├── index.html   → página completa (HTML + CSS + JS em um único arquivo)
└── README.md    → este arquivo
```

## ▶️ Como rodar localmente

Não é necessário instalar nada. Basta:

1. Baixar/clonar este repositório.
2. Abrir o arquivo `index.html` diretamente no navegador,

   **ou**, para simular um servidor local (recomendado no VS Code):
   - Instalar a extensão **Live Server**.
   - Clicar com o botão direito em `index.html` → **Open with Live Server**.

## 🚀 Como publicar no GitHub Pages

1. Crie um repositório no GitHub e envie os arquivos:
   ```bash
   git init
   git add .
   git commit -m "Primeira versão do site de signos do zodíaco"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
   git push -u origin main
   ```
2. No repositório do GitHub, vá em **Settings → Pages**.
3. Em **Source**, selecione a branch `main` e a pasta `/ (root)`.
4. Clique em **Save**. Em alguns instantes o link do site aparecerá no topo da página, no formato:
   ```
   https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/
   ```
5. Pronto! É só copiar esse link para o LinkedIn e demais redes sociais.

## 📄 Licença

Projeto de uso livre para fins pessoais e de portfólio.
