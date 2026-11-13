# 🌱 Raw Foodstore — Delícias Vegetarianas

Uma loja virtual fictícia de refeições vegetarianas congeladas, desenvolvida com HTML5 e CSS3 como projeto do curso de **Desenvolvimento Web do Instituto Percorre** e como parte do meu portfólio de front-end.

<p align="center">
  <a href="https://gabeqrz.github.io/raw-foodstore/">
    <img src="https://img.shields.io/badge/Acessar%20site-GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Acessar site publicado">
  </a>
</p>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow)

## 📋 Sobre o projeto

A Raw Foodstore simula uma loja de refeições vegetarianas prontas, com uma vitrine de produtos e uma página dedicada aos detalhes de um prato.

O projeto foi desenvolvido para praticar os fundamentos do front-end, explorando estrutura semântica, organização do CSS, layouts responsivos e recursos de acessibilidade, sem depender de JavaScript nesta etapa.

### 🎨 Referência visual

O ponto de partida foi o template [Shopify Product Catalog, da Lovable](https://lovable.dev/templates/websites/ecommerce/raw-goods-shopify-storefront), utilizado como referência visual. A interface foi adaptada e implementada com HTML e CSS em um repositório próprio no GitHub, com publicação pelo GitHub Pages.

## Prévia do projeto

### Desktop
<img src="./.github/screenshot-home-desktop.png" alt="Screenshot Home Desktop" width="100%">

### Mobile
<img src="./.github/screenshot-home-mobile.png" alt="Screenshot Home Mobile" width="300px">

## ✨ Funcionalidades implementadas

- **Vitrine de produtos:** apresentação de nove refeições vegetarianas.
- **Página de produto:** descrição, preço e informações complementares.
- **Informações nutricionais:** tabela com dados do produto.
- **Conteúdo expansível:** seções de ingredientes, conservação e preparo com HTML nativo.
- **Navegação por âncoras:** acesso às principais seções da página.
- **Identidade visual:** paleta de cores, tipografia e componentes consistentes.
- **Acessibilidade:** HTML semântico, textos alternativos, link para pular ao conteúdo e indicadores de foco para navegação por teclado.

## 🛠️ Tecnologias e recursos

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura semântica e conteúdo |
| CSS3 | Estilização e responsividade |
| Flexbox | Organização de menus e componentes |
| CSS Grid | Grade de produtos adaptável |
| `clamp()` e `aspect-ratio` | Ajustes fluidos de tamanho e proporção |
| Git e GitHub | Versionamento e hospedagem do código |
| GitHub Pages | Publicação do site |

## 📁 Estrutura do projeto

```text
## 📁 Estrutura do projeto

```text
raw-foodstore/
├── .github/
│   ├── screenshot-home-desktop.png
│   └── screenshot-home-mobile.png
│
├── .vscode/
│   └── settings.json
│
├── design/
│   ├── brand/
│   │   ├── logo/
│   │   ├── previa-social/
│   │   └── README.md
│   └── moodboard/
│
├── img/
│   ├── imagens dos produtos (.jpg)
│   ├── ícones de busca e carrinho (.png)
│   ├── favicon.ico
│   ├── favicon.svg
│   ├── apple-touch-icon.png
│   └── previa-social-1280x640.png
│
├── index.html
├── escondidinho-de-mandioca.html
├── reset.css
├── style.css
├── README.md
└── LICENSE
```

**Organização das pastas:**

- `.github/`: capturas de tela utilizadas na documentação do projeto.
- `.vscode/`: configurações específicas do Visual Studio Code.
- `design/`: materiais de identidade visual, logotipos, prévias para redes sociais e referências de design.
- `img/`: imagens dos produtos, ícones e recursos gráficos utilizados no site.

Os arquivos HTML representam as páginas da loja. Os arquivos CSS concentram a normalização e a estilização da interface.

## 🧪 Resultados e validação

Durante o desenvolvimento, foram trabalhados aspectos de semântica HTML, organização do CSS, responsividade e acessibilidade. O HTML foi validado com o **W3C Validator**, sem erros na validação realizada. A validação pelo Lighthouse ainda está pendente.

O projeto está publicado no GitHub Pages, permitindo visualizar a interface e consultar o código-fonte no repositório.

## 🚧 Limitações atuais

Como a proposta desta etapa é trabalhar com HTML e CSS, algumas interações ainda são apenas visuais:

- Busca, filtros por categoria e carrinho não estão funcionais.
- Os botões de compra não processam pedidos.
- O formulário ainda não possui um fluxo completo de envio.
- Apenas um produto possui página própria de detalhes.

## 🗺️ Próximas melhorias

**Curto prazo**
- Tornar os cards inteiros clicáveis.
- Criar páginas para os demais produtos e para os combos.
- Melhorar o carregamento das imagens com WebP e `srcset`.
- Revisar links e metadados para compartilhamento nas redes sociais.

**Médio prazo**
- Implementar menu mobile e filtros por categoria com JavaScript.
- Desenvolver um carrinho com persistência em `localStorage`.
- Tornar o formulário funcional.

**Longo prazo**
- Implementar modo escuro.
- Avaliar a migração para React ou Astro para facilitar a reutilização de componentes.

## 👤 Autor

**Gabe** — Desenvolvedor front-end em formação.

- [GitHub](https://github.com/gabeqrz)
- [LinkedIn](https://www.linkedin.com/in/gabeqrz)

---

*Projeto acadêmico e de portfólio. Os produtos e seus dados são fictícios.*

**Créditos:** referência visual baseada no template [Shopify Product Catalog — Lovable](https://lovable.dev/templates/websites/ecommerce/raw-goods-shopify-storefront). As fontes utilizadas são [Anton](https://fonts.google.com/specimen/Anton) e [Inter](https://fonts.google.com/specimen/Inter).
