# Criação de Release e Plano de Implantação

Minha planilha de controle das Releases criadas [Controle_de_Releases_Corporativo](https://caixa-my.sharepoint.com/:x:/r/personal/f662471_corp_caixa_gov_br/Documents/Controle_de_Releases_Corporativo-v2.xlsx?d=w2ba46d03fc6140d2b4c2775904ea959c&csf=1&web=1&e=zHWg91 "Controle_de_Releases_Corporativo")
 
---

> [!NOTE]
> **Objetivo:** orientar o registro de uma release e a preparação do plano de implantação e de retorno (rollback). Os nomes de menus e campos podem variar conforme a configuração da instância.

> [!WARNING]
> Os valores deste guia são exemplos. Substitua todos os campos entre `< >` e use somente links e identificadores autorizados para o público do registro. Antes de publicar ou anexar o plano, valide que cada link está correto e acessível.

---

## 1. Criar uma release

Na instância corporativa autorizada do ServiceNow, abra o módulo **Liberação de Scrum** e selecione **Novo**. Não há um endereço público único para esse formulário; use o portal fornecido pela sua organização.

Preencha os campos conforme o processo local:

| Campo | Orientação |
| :--- | :--- |
| **Número da Release** | Gerado automaticamente pelo sistema. |
| **Estado** | Mantenha **Rascunho** durante o preenchimento inicial. |
| **Versão** | Informe a versão acordada para a entrega, no mesmo formato da tag (ex.: `1.2.1.0`). |
| **Datas planejadas** | Preencha as datas de início e término quando exigidas pelo fluxo local. |
| **Atribuição a** | Informe a pessoa responsável pelo registro ou pela release. |
| **Item de configuração** | Selecione o item relacionado à história e ao escopo da entrega. |

### Descrição da release

Copie o modelo e substitua os exemplos pelos dados da entrega:

```text
Módulo:
<nome-do-modulo>

Funcionalidades:
<ID-DA-HISTORIA> - <descrição resumida>
<ID-DA-HISTORIA> - <descrição resumida>
```

### Descrição resumida

Inclua o identificador da release no início para facilitar a busca a partir da história:

```text
<ID-DA-RELEASE> - <PROJETO> - <PI/SPRINT> - <resumo da entrega>
```

---

## 2. Preparar a tarefa de implantação (CHG)

Crie ou atualize a tarefa de mudança vinculada à release e preencha os campos obrigatórios de acordo com o processo da organização. Confirme o grupo responsável, a pessoa designada, o tipo, a prioridade e o estado antes de salvar; esses valores dependem da instância.

Use uma descrição resumida que identifique a finalidade e o registro relacionado:

```text
PLANO DE IMPLANTAÇÃO - <ID-DA-CHG>
```

### Modelo de descrição do plano

```text
1. Identificação
Release: <ID e versão da release>
Histórias: <IDs das histórias>
Módulo(s): <módulos afetados>

2. Pré-requisitos e dependências
Bibliotecas/configurações: <itens e links ou N/A>
Variáveis novas ou alteradas: <detalhes ou N/A>
Checklist aprovado: <link autorizado ou N/A>

3. Implantação
Repositório: <nome e link>
Tag de produção: <tag e link>
Build (CI): <identificador e link>
Deploy (CD): <identificador e link>
Procedimento: <passos de execução ou link para o roteiro aprovado>

4. Plano de retorno (rollback)
Versão/tag estável: <versão e link>
Procedimento: <passos de retorno ou link para o roteiro aprovado>

5. API/Swagger
Atividade e evidência: <descrição e link ou N/A>

6. Banco de dados (DML)
História relacionada: <ID da história ou N/A>
Script de execução: <link direto na revisão aprovada ou N/A>
Script de rollback: <link direto na revisão aprovada ou N/A>
```

> [!IMPORTANT]
> Quando houver alteração de banco de dados, não avance sem validar os links dos scripts de execução e rollback e confirmar que correspondem à mesma entrega. Para atividades não aplicáveis, registre **N/A**; não deixe links ou identificadores de exemplo no plano final.


## 3. Preparar a tarefa de Aceite

Crie ou atualize a tarefa de mudança vinculada à release e preencha os campos obrigatórios de acordo com o processo da organização. Confirme o grupo responsável, a pessoa designada, o tipo, a prioridade e o estado antes de salvar; esses valores dependem da instância.

Preencha os campos conforme o processo local:

| Campo | Orientação |
| :--- | :--- |
| **Número** | Gerado automaticamente pelo sistema. |
| **Grupo de atribuição** | Informe o grupo da pessoa responsável pela história. |
| **Atribuição a** | Informe a pessoa responsável pela história. |
| **Tipo** | Selecione a opção **Aceite do Negócio**. |
| **Prioridade** | Selecione a opção **4 - Baixa**. |
| **Estado** | Selecione a opção **Aberto** |
| **Primário** | Traz número da Release automaticamente pelo sistema. |

Use uma descrição resumida que esta abaixo:

```text
Aceite - Validar entrega do Item de Backlog
```

### Modelo de descrição de aceite

```text
Funcionalidades:
<ID-DA-HISTORIA> - <descrição resumida>
```

---

## 4. Revisão antes do envio

- [ ] A release está vinculada às histórias e ao item de configuração corretos.
- [ ] Versão e tag correspondem à entrega que será implantada.
- [ ] Os links de repositório, build, deploy e rollback abrem os artefatos esperados para os revisores.
- [ ] O plano de execução e o plano de retorno estão claros e aprovados.
- [ ] Os scripts DML, quando aplicáveis, têm links diretos e válidos para execução e rollback.
- [ ] Não há dados, URLs internas ou identificadores de outra entrega nos campos de exemplo.
