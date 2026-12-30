# Gerenciamento de Configuração e Mudança (GCM)

> [!NOTE]
> **Contexto do Processo:** `[GCM] - Validação de Artefatos e Liberação de Release para Produção (PRD)`  
> **Objetivo:** Garantir a rastreabilidade, conformidade técnica e integridade das entregas antes da promoção de módulos para o ambiente produtivo, alinhando o ciclo ágil (Scrum) aos controles de mudança (ITSM).

---

## 1. Matriz de Sincronização de Estados (História vs. Tarefas)

Para manter a consistência do fluxo no board e nas métricas de sprint, a transição de status entre a **História de Usuário** e as **Tarefas de Scrum** segue as regras de governança abaixo:

| Estado da História | Estado das Tarefas de Scrum | Regra de Governança |
| :--- | :--- | :--- |
| **Rascunho** | `Rascunho` | Fase de refinamento e levantamento inicial. |
| **Preparado** | `Preparado` | Escopo definido e pronto para entrar na Sprint. |
| **Trabalho em andamento** | `Trabalho em andamento` | Execução ativa pelas frentes técnicas. |
| **Pronto** | `Concluído` | Alterado **exclusivamente pelo Analista de GCM** após auditoria completa. |

> [!IMPORTANT]
> **Segregação de Funções:** Nenhuma frente técnica (REQ, DEV ou QA) deve alterar o estado da História para **Pronto**. Essa transição representa o aceite formal de auditoria de configuração.

---

## 2. Checklist de Auditoria e Quality Gate (Pré-Release)

Antes de alterar o estado da **História** para **Pronto** e habilitar a criação da Requisição de Mudança (RDM), execute as seguintes validações:

- [ ] **Documentação Técnica:** Confirmar se a [Ficha Técnica](ficha-tecnica.md) (inventário de componentes, scripts e dependências) está devidamente anexada à história.
- [ ] **Conclusão Multifuncional:** Verificar se todas as subtasks das equipes envolvidas (**Requisitos, Desenvolvimento e QA**) foram finalizadas sem pendências bloqueantes.
- [ ] **Transição de Homologação:** Validar a aprovação em ambiente de testes e atualizar o status de `(Testando)` para `(Pronto)`.

---

## 3. Padrão de Registro e Rastreabilidade (Audit Trail)

Para fins de auditoria e compliance, toda validação concluída deve ser documentada nas **Anotações de Trabalho** do ticket.

> [!TIP]
> Utilize o botão **Copiar** no canto superior direito do bloco abaixo para colar o registro padronizado diretamente no ticket.

```text
Validações e atividades realizadas:
1 - Ficha Técnica adicionada e validada na história.
2 - Verificação de conclusão das tarefas técnicas (REQ, DEV, QA).
3 - Transição de status de (Testando) para (Pronto) realizada com sucesso.

```

## 4. O que fazer em caso de uma (história) sair da Sprint e retornar para o Backlog.

Se uma história que estava sendo atendida em uma Sprint voltou para o Backlog, você deverá "**Concluir**" a sua tarefa scrum, toda validação concluída deve ser documentada nas **Anotações de Trabalho** do ticket.

> [!IMPORTANT]
> Utilize o botão **Copiar** no canto superior direito do bloco abaixo para colar o registro padronizado diretamente no ticket.

```text
Validações e atividades realizadas:
1 - Tarefa concluída sem nenhuma ação, pós será feito reajuste na história e com isso a mesma foi colocada em backlog.

```

---

### 5. Encerramento do Ciclo

Após o registro da evidência de auditoria:
* Atualizar o campo **[Estado]** da tarefa de GCM para **[Concluído]**.
* Salvar o registro para consolidar o encerramento automático das **[Tarefas de Scrum]** e da **[História]**, liberando o pacote para a esteira de deploy em **PRD**.
