markdown
# Padrão de Ficha Técnica e Auditoria de Entrega

> [!NOTE]
> **Objetivo:** Definir o fluxo operacional de conferência de artefatos de desenvolvimento e os templates padronizados de **Ficha Técnica** utilizados antes da liberação de histórias para homologação e mudança (**Azure DevOps** e **GitLab**).

---

## 1. Fluxo de Validação e Montagem (Passo a Passo)

Antes de consolidar a documentação na **História de Usuário**, execute a rotina de conferência abaixo:

- [ ] **Conferência de Status:** Acessar as **Tarefas de Scrum** e confirmar se a task de Desenvolvimento (**DEV**) encontra-se no estado `Concluído`.
- [ ] **Auditoria de Artefatos:** Abrir a tarefa concluída e validar se o desenvolvedor preencheu os metadados técnicos básicos (caso estejam ausentes, solicitar a inclusão antes de prosseguir).
- [ ] **Coleta de Dados Brutos:** Extrair as informações fornecidas pelo desenvolvedor no padrão de entrada abaixo.
- [ ] **Rastreio de Links no Repositório:** Acessar a plataforma correspondente (**Azure DevOps** ou **GitLab**), localizar o repositório e a `Branch DEV` informada e copiar a URL direta da branch.
- [ ] **Verificação de Scripts DML (Banco de Dados):** Validar o link direto dos scripts de execução e rollback no repositório (ex.: diretório `/docs/scripts` na `Branch DEV`).
- [ ] **Consolidação:** Preencher o template correspondente e anexar na **História** para rastreabilidade de QA e GCM.

> [!WARNING]
> **Regra de Banco de Dados:** Entregas que contenham alterações DML não devem seguir sem os links diretos dos scripts de **Execução** e **Rollback** validados na branch de desenvolvimento.

> [!TIP]
> Os endereços e identificadores nos modelos são exemplos. Substitua-os pelos links reais da branch, do commit, do pull request e dos artefatos autorizados para o público do registro. Teste o acesso aos links antes de anexar a ficha.

### Padrão de Entrada Esperado (Task DEV)

```text
Repositório: projeto-servico-core
Branch: feature/STRY0000000-nome-funcionalidade
Link da branch: URL direta da branch
Commit: URL do commit ou N/A
Pull Request: URL do pull request ou N/A
System Properties: N/A
SWAGGER: N/A
Fila: N/A
Integração: N/A
Banco de dados: N/A
Desenvolvedor: Nome do Desenvolvedor
```

## 2. Template: Ficha Técnica — Azure DevOps

<div class="platform-card azure-devops">
  <h3><img src="assets/azuredevops.svg" alt="" width="22" height="22"> Azure DevOps</h3>
  <p>Clique em Copiar no canto superior direito do bloco abaixo para transferir o modelo versionado no Azure Repos.</p>
</div>

```text
1. Objetivo - Azure DevOps

Prezados,
Informamos a conclusão e disponibilização da codificação referente ao item de backlog, conforme detalhamento técnico abaixo.

2. Ficha Técnica

Repositório   ======= projeto-servico-core
Branch DEV    ======= feature/STRY0000000-nome-funcionalidade
Link Branch   ======= URL direta da branch no Azure Repos
Commit        ======= URL do commit ou N/A
Pull Request  ======= URL do pull request ou N/A

3. Informações Complementares System Properties (Library)

SWAGGER       ======= N/A
Fila          ======= N/A
Integração    ======= N/A
Library       ======= N/A
Variáveis     ======= N/A

4. Informações Banco de Dados (DML) - [instancia_db]

Execução      ======= N/A
Rollback      ======= N/A

5. Informações Código Fonte

Revisão por Pares ======= N/A
Code Review       ======= N/A

6. Responsável pelo Desenvolvimento

Desenvolvedor ======= Nome do Desenvolvedor

7. Observações

Durante a implementação, foram incorporadas e mergeadas as seguintes branches:
  • <branch incorporada>
  • <branch incorporada>

8. Status da Entrega

✅ Codificação concluída e disponibilizada no repositório informado.
✅ Branch de desenvolvimento disponível para consulta e validação.
✅ Informações técnicas registradas nesta documentação.

9. Encerramento

Permanecemos à disposição para esclarecimentos adicionais, suporte durante as etapas de validação e acompanhamento da implantação.
```

## 3. Template: Ficha Técnica — GitLab

<div class="platform-card gitlab">
  <h3><img src="assets/gitlab.svg" alt="" width="22" height="22"> GitLab</h3>
  <p>Clique em Copiar no canto superior direito do bloco abaixo para transferir o modelo versionado no GitLab.</p>
</div>

```text
1. Objetivo - GitLab

Prezados,
Informamos a conclusão e disponibilização da codificação referente ao item de backlog, conforme detalhamento técnico abaixo.

2. Ficha Técnica

Repositório   ======= GRUPO/projeto-servico-core
Branch DEV    ======= feature/STRY0000000-nome-funcionalidade
Link Branch   ======= URL direta da branch no GitLab
Commit        ======= URL do commit ou N/A
Merge Request ======= URL do merge request ou N/A

3. Informações Complementares System Properties (Library)

SWAGGER       ======= N/A
Fila          ======= N/A
Integração    ======= N/A
Library       ======= N/A
Variáveis     ======= N/A

4. Informações Banco de Dados (DML) - [instancia_db]

Execução      ======= N/A
Rollback      ======= N/A

5. Informações Código Fonte

Revisão por Pares ======= N/A
Code Review       ======= N/A

6. Responsável pelo Desenvolvimento

Desenvolvedor ======= Nome do Desenvolvedor

7. Observações

Durante a implementação, foram incorporadas e mergeadas as seguintes branches:
  • <branch incorporada>
  • <branch incorporada>

8. Status da Entrega

✅ Codificação concluída e disponibilizada no repositório informado.
✅ Branch de desenvolvimento disponível para consulta e validação.
✅ Informações técnicas registradas nesta documentação.

9. Encerramento

Permanecemos à disposição para esclarecimentos adicionais, suporte durante as etapas de validação e acompanhamento da implantação.
```

---

Governança de Configuração & Mudança • Padrão de Auditoria de Entrega (Azure DevOps / GitLab)
