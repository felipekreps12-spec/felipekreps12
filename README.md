# 🟢 Olá! Eu sou Felipe Kreps

### 👨‍💻 Estudante de Java Full Stack 👨‍💻

Sou estudante de desenvolvimento de software, apaixonado por tecnologia e programação. Atualmente, estou focado em aprimorar meus conhecimentos em **Java e desenvolvimento Full Stack**, criando projetos práticos e buscando evoluir constantemente na área.

🟢 Utilizo este GitHub para compartilhar meus projetos, estudos e minha evolução como desenvolvedor.

---

### 🛠️ Tecnologias e conhecimentos 🛠️

<div>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
</div>

---

### 📚 Formação 📚

- 🟢 Curso de Lógica de Programação — Concluído.
- 🟢 Curso de Python — Concluído.
- 🟢 Java Full Stack — Em andamento.
- 🟢 Conhecimentos em HTML e CSS.

### 🚀 Objetivos 🚀

- Desenvolver aplicações utilizando Java.
- Aprimorar meus conhecimentos em Python.
- Evoluir no desenvolvimento Front-end e Back-end.
- Criar projetos práticos e funcionais.
- Construir uma carreira na área de tecnologia.

---

### 🟢 Contato 🟢

💻 GitHub: [@felipekreps12-spec](https://github.com/felipekreps12-spec)

---


**"Todo grande desenvolvedor já foi um iniciante. O importante é nunca parar de aprender!"** 👨‍💻

---


name: Generate Neon Snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Neon Orange Snake
        uses: Platane/snk@v3
        with:
          github_user_name: felipekreps12-spec
          outputs: |
            dist/snake.svg?palette=github-dark&color_snake=%23ff6a00&color_dots=%232b1600,%237a2e00,%23c44a00,%23ff6a00,%23ff9d00

      - name: Publish animation
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
          publish_branch: output


---
