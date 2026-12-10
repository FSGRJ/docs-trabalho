# 📚 Base de Conhecimento & Playbooks Técnicos

Repositório dedicado à centralização de **playbooks operacionais, checklists de governança, engenharia de configuração e boas práticas de entrega contínua (CI/CD)**.

🔗 **Acesse o portal online:** **[https://fsgrj.github.io/docs-trabalho/#/](https://fsgrj.github.io/docs-trabalho/)**

---

## 🎯 Sobre o Projeto

Este projeto transforma procedimentos técnicos do dia a dia em uma **Wiki estruturada, pesquisável e de fácil manutenção**, conectando metodologias ágeis (**Scrum**) aos controles de qualidade e gerenciamento de mudanças (**ITSM / ITIL**).

> **Nota de Privacidade:** Todos os fluxos, repositórios, URLs e nomenclaturas contidos neste repositório foram generalizados e sanitizados para fins educacionais e de portfólio técnico.

---

## 🛠️ Arquitetura da Solução

A documentação utiliza **Docsify** hospedado gratuitamente via **GitHub Pages**, eliminando a necessidade de processos de build estático (como Jekyll ou Hugo) e renderizando arquivos Markdown diretamente no navegador:

```text
docs-trabalho/
├── README.md                  # Apresentação do repositório (este arquivo)
└── docs/                      # Diretório servido pelo GitHub Pages
    ├── index.html             # Configuração do Docsify, tema escuro e plugins
    ├── .nojekyll              # Libera a leitura de arquivos iniciados com "_"
    ├── _sidebar.md            # Estrutura hierárquica do menu lateral
    ├── README.md              # Página inicial da documentação online
    ├── tarefa-gcm.md          # Playbook de Gerenciamento de Configuração e Mudança
    ├── ficha-tecnica.md       # Padrão de auditoria e templates (Azure DevOps / GitLab)
    └── marcadores.md          # Taxonomia de tags e rastreabilidade de histórias
```

### Principais Recursos Ativados
* **Tema Escuro Customizado:** Paleta inspirada em ambientes de desenvolvimento e Azure DevOps.
* **Busca Instantânea:** Indexação automática de títulos e conteúdos em português.
* **Cópia Rápida (Copy-to-Clipboard):** Botão integrado nos blocos de código para agilizar o preenchimento de tickets e anotações de trabalho.

---

## ➕ Como Adicionar Novas Páginas

1. Crie um novo arquivo `.md` dentro da pasta `docs/` (ex.: `docs/novo-playbook.md`).
2. Adicione o link correspondente no menu lateral editando o arquivo `docs/_sidebar.md`.
3. Faça o **commit** e **push** na branch `main` — o GitHub Pages atualizará o site automaticamente em instantes.

---

## 👨‍💻 Autor

Criado e atualizado por **Fabiano Gonçalves (FSGRJ)** — Analista de Configurações | DevOps & CI/CD.

* 🌐 **Portfólio:** [fsgrj.github.io/docs-trabalho](https://fsgrj.github.io/docs-trabalho/#/)
* 💻 **Código-fonte:** [github.com/FSGRJ/docs-trabalho](https://github.com/FSGRJ/docs-trabalho)
* 🐙 **Perfil GitHub:** [@FSGRJ](https://github.com/FSGRJ)


<div style="background-color: #161b22; border: 1px solid #30363d; border-radius: 8px; padding: 20px; margin: 20px 0; font-family: system-ui, -apple-system, sans-serif; color: #c9d1d9;">

  <p style="margin: 12px 0 16px 0; font-size: 0.95rem; line-height: 1.5; color: #8b949e;">
    Portal interativo de documentação operacional com foco em Gestão de Configuração e Mudança (GCM), templates de Ficha Técnica (Azure DevOps &amp; GitLab) e taxonomia de rastreabilidade ágil.
  </p>

</div>
