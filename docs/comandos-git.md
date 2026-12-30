# Guia de Referência Git

Resumo estruturado e reescrito em Markdown para consulta rápida no repositório, baseado no portal [Comandos Git](https://comandosgit.github.io/ "Comandos Git").

> [!NOTE]
> Todos os exemplos abaixo assumem que o Git já está instalado no sistema e executado via terminal (Git Bash, PowerShell, Terminal macOS ou Linux).

---

## 1. Configuração e Início

* **Identidade global:** Define o autor registrado em todos os commits locais.
  ```bash
  git config --global user.name "Seu Nome"
  git config --global user.email "seu@email.com"
  ```

> [!TIP]
> Para usar um nome ou e-mail diferente apenas em um projeto específico (como diferenciar repositórios pessoais e corporativos), execute o comando dentro da pasta do projeto **sem** a flag `--global`.

* **Novo repositório ou cópia:** Inicia o controle local ou baixa um projeto remoto.
  ```bash
  git init
  git clone https://github.com/usuario/repositorio.git
  ```
  Substitua `usuario/repositorio` pelo caminho real do projeto.
* **Manual rápido:** Abre a documentação interna de qualquer instrução.
  ```bash
  git help commit
  ```

---

## 2. Fluxo Diário e Histórico

* **Preparar e salvar:** Verifica alterações, envia arquivos para a área de preparação e registra o commit.
  ```bash
  git status
  git diff
  git add arquivo.md
  git commit -m "Adiciona documentação inicial"
  ```

> [!WARNING]
> O comando `git commit --amend` reescreve o último commit local. Utilize-o **apenas** antes de enviar suas alterações com `git push` para o servidor remoto.

* **Desfazer e limpar:** Retorna ao estado anterior ou remove arquivos do rastreamento.
  ```bash
  git reset --soft HEAD~1
  git rm arquivo.md
  git mv antigo.md novo.md
  ```

> [!DANGER]
> Comandos como `git reset --hard` e `git clean -fdx` apagam permanentemente alterações não salvas e arquivos não monitorados. Caso apague um commit por engano, tente recuperá-lo imediatamente via `git reflog`.

---

## 3. Ramificações e Sincronização

* **Branches e integração:** Cria ramificações isoladas, alterna entre elas e une alterações.
  ```bash
  git switch -c feature/nova-tela
  git switch main
  git merge feature/nova-tela
  ```

> [!TIP]
> Prefira o comando `git switch` (introduzido no Git 2.23) no lugar de `git checkout` para alternar entre branches, pois possui sintaxe mais clara e evita restaurações acidentais de arquivos.

* **Servidor remoto e marcas:** Baixa atualizações, envia commits e cria versões marcadas.
  ```bash
  git fetch origin
  git pull origin main
  git push origin main
  git tag -a v1.0.0 -m "Primeira versão"
  ```

> [!NOTE]
> Tags criadas localmente não são enviadas automaticamente no `git push` padrão. Para publicá-las no servidor remoto, utilize `git push origin --tags`.

---

## 4. Inspeção, Patches e Depuração

* **Análise de histórico:** Consulta logs resumidos, autoria por linha e busca termos no código.
  ```bash
  git log --oneline --graph --all
  git blame arquivo.md
  git grep "termo"
  ```
* **Reorganização e correção:** Reaplica commits específicos, desfaz alterações com segurança ou localiza falhas.
  ```bash
  git cherry-pick a1b2c3d
  git revert a1b2c3d
  git rebase main
  git bisect start
  ```

> [!WARNING]
> **Nunca** execute `git rebase` em branches públicas ou compartilhadas com outras pessoas da equipe. Para desfazer alterações já publicadas sem reescrever o histórico, utilize sempre o `git revert`.

---

## 5. Manutenção, Email e Baixo Nível

O guia original cobre ainda 29 comandos avançados distribuídos nestas frentes:

* **Fluxo via email e patches:** Envio e aplicação de correções por arquivo (`git format-patch`, `git am`, `git apply`, `git send-email`, `git request-pull`).
* **Administração e servidores:** Otimização de banco local, recuperação de referências e publicação (`git gc`, `git fsck`, `git reflog`, `git clean`, `git archive`, `git daemon`).
* **Canalização interna (Plumbing):** Manipulação direta de árvores, índices e hashes (`git rev-parse`, `git cat-file`, `git hash-object`, `git update-ref`, entre outros 12 comandos).

> [!DANGER]
> O comando antigo `git filter-branch` para reescrita profunda de histórico foi descontinuado por riscos de integridade e lentidão. Caso precise remover arquivos sensíveis de todo o histórico, utilize a ferramenta oficial recomendada **`git filter-repo`**.

---

**Conteúdo completo:** [Comandos Git](https://comandosgit.github.io/)  - **Aprenda Git do básico ao avançado**

*Referência completa disponível na página oficial do projeto [Comandos Git](https://comandosgit.github.io/ "Comandos Git").*
