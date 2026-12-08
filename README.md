# DevTrack — Lightweight Kanban Board

[![CI](https://github.com/dudxzz-25/devtrack/actions/workflows/ci.yml/badge.svg)](https://github.com/dudxzz-25/devtrack/actions/workflows/ci.yml)

A responsive task management application built with vanilla JavaScript.

**Business use case:** Organize small development workflows and visualize task progress without a backend.

## What is implemented

Task creation, editing, deletion, status movement, priority and text filters, column counts and browser-local persistence.

**Stack:** HTML, CSS, JavaScript, localStorage.

## Run locally

From the repository root:

```bash
python -m http.server 8000
```

Open http://localhost:8000.

**Scope and limitations:** Local browser storage only; no authentication, server synchronization or shared team workspace. Current UI is Portuguese.

[Leia a documentação em português](#português-brasil)

---

## Português (Brasil)

# DevTrack

<p align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-Kanban-F7DF1E?logo=javascript&logoColor=black">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-Web-E34F26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-Responsive-1572B6?logo=css3&logoColor=white">
  <a href="https://github.com/dudxzz-25/devtrack/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/dudxzz-25/devtrack/actions/workflows/ci.yml/badge.svg"></a>
</p>


[![CI](https://github.com/dudxzz-25/devtrack/actions/workflows/ci.yml/badge.svg)](https://github.com/dudxzz-25/devtrack/actions/workflows/ci.yml)

Kanban responsivo para gerenciamento de tarefas desenvolvido com **HTML, CSS e JavaScript puro**, com persistência local no navegador e foco em uma experiência simples de produtividade.

## ✨ Funcionalidades

- criar, editar e excluir tarefas;
- mover tarefas entre **To Do, Doing e Done**;
- filtrar por texto e prioridade;
- persistir dados com `localStorage`;
- exibir contadores por coluna;
- restaurar dados de exemplo;
- layout responsivo para desktop e mobile.

## 🛠️ Stack

**HTML5 · CSS3 · JavaScript · LocalStorage**

## 🧩 Arquitetura

O projeto é totalmente client-side:

```text
Interface HTML
    ↓
JavaScript
    ↓
Estado das tarefas
    ↓
LocalStorage
```

Não há dependência de backend para executar a aplicação.

## 📂 Estrutura

```text
devtrack/
├── assets/
│   ├── app.js
│   └── style.css
├── sql/
│   └── schema.sql
├── index.html
└── README.md
```

O arquivo `sql/schema.sql` documenta uma possível evolução para persistência em banco relacional em uma versão full stack.

## ▶️ Como executar

Você pode abrir `index.html` diretamente no navegador ou iniciar um servidor local:

```bash
python -m http.server 8000
```

Depois acesse:

```text
http://localhost:8000
```

## 🧠 O que este projeto demonstra

- manipulação do DOM;
- gerenciamento de estado no frontend;
- persistência no navegador;
- validação e sanitização de conteúdo;
- responsividade;
- organização de uma aplicação JavaScript sem framework.

## 🚀 Próximas evoluções possíveis

- drag and drop entre colunas;
- datas e responsáveis;
- backend com API;
- autenticação;
- persistência em banco de dados.

---

Desenvolvido por **Eduardo de Toledo Dias**.

[Portfólio](https://dudxzz-25.github.io/portfolio-web/) · [GitHub](https://github.com/dudxzz-25) · [LinkedIn](https://www.linkedin.com/in/eduardo-de-toledo-dias-880b9834b/)

## Segurança, qualidade e limitações operacionais

O armazenamento é local, sem autenticação, sincronização ou criptografia. Não use para informações confidenciais. A revisão valida registros recuperados, remove eventos inline e escapa dados exibidos. Teste criação, edição, movimentação, exclusão, recarga e restauração no navegador.
