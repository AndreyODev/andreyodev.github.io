# AndreyODev — Portfólio

Site de portfólio pessoal de Andrey, em página única, feito com HTML, CSS e JavaScript puros e publicado com GitHub Pages em [andreyodev.github.io](https://andreyodev.github.io/).

## Seções

- **Início**: apresentação com efeito de digitação ("Dev Full Stack"), botão de currículo e links de redes
- **Sobre**
- **Projetos**: carrossel com os projetos de estudo (RideX, Clone Zoom, Medium, Agência Fake, Notícias da cidade, Chalé Hotel, TecBlog, Modelo Anna Bella e Universidade Unes), com modal de detalhes
- **Habilidades** (skills)
- **Contato**

Parte dos links (redes sociais, currículo e botões "Código" dos projetos) ainda aponta para `#` ou está vazia.

## Estrutura

```text
.
├── index.html
├── assets/img/             # Fotos
├── css/
│   ├── styles.css          # Importa os demais arquivos
│   ├── style-global.css
│   ├── variables.css
│   └── components/         # navbar, header, about, projects, skills, contact e footer
└── scripts/
    ├── main.js             # Importa os módulos
    └── modules/            # navbar, typingEffect, projects (carrossel) e modal
```

## Como executar

Não há dependências nem etapa de build. Como os scripts são módulos ES, sirva a pasta por HTTP em vez de abrir o arquivo diretamente:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`. Os ícones (Boxicons e Remix Icon) e as fontes são carregados por CDN, portanto é necessário acesso à internet.

## Tecnologias

HTML5, CSS3 e JavaScript (módulos ES).
