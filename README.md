<p align="center">
  <img src="docs/assets/header-banner.png" alt="Playbooks Técnicos | FSGRJ" data-no-zoom style="border-radius: 10px; width: 100%; max-width: 100%; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);" />
</p>

<!-- FERIAS-START -->
<div style="background-color: rgba(56, 189, 248, 0.12); border-left: 4px solid #38bdf8; color: #e0f2fe; padding: 12px 16px; border-radius: 6px; margin-bottom: 16px; font-size: 15px;">🏖️ <strong>Início das férias Fabiano Gonçalves 04/01/2027</strong> — Faltam <strong>4 dias</strong></div>
<!-- FERIAS-END -->

# 📚 Base de Conhecimento & Playbooks Técnicos

Repositório dedicado à centralização de **playbooks operacionais, checklists de governança, engenharia de configuração e boas práticas de entrega contínua (CI/CD)**.

🔗 **Acesse o portal online:** [Documentação técnica](https://fsgrj.github.io/docs-trabalho/)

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
    ├── index.html             # Configuração do Docsify, identidade visual e plugins
    ├── .nojekyll              # Libera a leitura de arquivos iniciados com "_"
    ├── _sidebar.md            # Estrutura hierárquica do menu lateral
    ├── README.md              # Página inicial da documentação online
    ├── tarefa-gcm.md          # Playbook de Gerenciamento de Configuração e Mudança
    ├── criacao-release.md     # Orientações para releases e planos de implantação
    ├── ficha-tecnica.md       # Padrão de auditoria e templates (Azure DevOps / GitLab)
    ├── marcadores.md          # Taxonomia de tags e rastreabilidade de histórias
    └── assets/                # Ícones usados nos guias
```

### Principais Recursos Ativados
* **Interface responsiva:** Tema escuro refinado, navegação mais clara e componentes legíveis em telas pequenas.
* **Busca Instantânea:** Indexação automática de títulos e conteúdos em português.
* **Cópia Rápida (Copy-to-Clipboard):** Botão integrado nos blocos de código para agilizar o preenchimento de tickets e anotações de trabalho.

---

## ➕ Como Adicionar Novas Páginas

1. Crie um novo arquivo `.md` dentro da pasta `docs/` (ex.: `docs/novo-playbook.md`).
2. Adicione o link correspondente no menu lateral editando o arquivo `docs/_sidebar.md`.
3. Faça o **commit** e **push** na branch `main` — o GitHub Pages atualizará o site automaticamente em instantes.

## 📖 Acesso rápido

- [Visão geral da documentação](docs/README.md)
- [Fluxo de GCM](docs/tarefa-gcm.md)
- [Criação de release e plano de implantação](docs/criacao-release.md)
- [Ficha técnica](docs/ficha-tecnica.md)
- [Marcadores e tags](docs/marcadores.md)

---

## 👨‍💻 Autor

Criado e atualizado por **Fabiano Gonçalves (FSGRJ)** — Analista de Configurações | DevOps & CI/CD.

* 🌐 **Portfólio:** [fsgrj.github.io/docs-trabalho](https://fsgrj.github.io/docs-trabalho/)
* 💻 **Código-fonte:** [github.com/FSGRJ/docs-trabalho](https://github.com/FSGRJ/docs-trabalho)
* 🐙 **Perfil GitHub:** [@FSGRJ](https://github.com/FSGRJ)
