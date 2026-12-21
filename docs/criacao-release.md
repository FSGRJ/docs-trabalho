# Criação de Release [ServiceNow]

> [!NOTE]
> **Objetivo:** Criar release no ServiceNow com o objetivo de realizar as implantações das HUs que foram [**Desenvolvidas, Testadas por (QA) e Homologadas pela (Qualidade)**] Definir o fluxo operacional de conferência os templates padronizados de **Release**.

---

### Criação de uma release (Nova)

Clique no link abaixo para dar inicio a criação de uma nova Release.

🔗 [**Liberação de scrum Novo registro**](https://caixaesmprd.service-now.com/now/nav/ui/classic/params/target/rm_release_scrum_list.do%3Fsysparm_userpref_module%3D97fd7218ef541000a7450fa3f8225648%26sysparm_view%3Dscrum%26sysparm_query%3Dactive%253Dtrue%255EEQ)

Clique no botão [**Nova(a)**] no canto superior direito da tela.

> [!IMPORTANT]
> O campo **Número da Release** é gerado automático.
> 
> O campo **Estado da Release** vem preenchido como **Rascunho**
>
> O campo **Versão da Release** é obrigatório. Caso ainda não tenha a versão da **TAG do DevOps** é só informar dessa forma **v .x . x .x .x**
>
> No **Estado da Release** como **Rascunho** os campos **Data de início planejada (dd/MM/yyyy HH:mm:ss)** e **Data de término planejada (dd/MM/yyyy HH:mm:ss)**, não são obrigatórios.
>
> O campo **Atribuição a**, informe seu nome ou de quem pediu para criar a Release.
>  
> O campo **Item de configuração**, será informado um Item conforme a HU que estiver relacionada, são esses aqui: **SICCO-Centralizar Transações nos Canais CAIXA** ou **SIMTX-Novo Multicanal PMAC**.



> [!TIP]
> **Descrição:** Copiar o texto abaixo e colar no campo **Descrição** da release.
> 
> Utilize o botão **Copiar** no canto superior direito do bloco abaixo para colar o registro padronizado diretamente no ticket.

```text
- Modulo: 
   SIMTX-xxxxx-xxxxxx

- Funcionalidades:
   STRY00000000 : [Descrição resumida] da HU
   STRY00000000 : [Descrição resumida] da HU
```

> [!TIP]
> **Descrição resumida:** Copiar o texto abaixo e colar no campo **Descrição resumida** da release.
> 
> Colocar sempre o **_numero da Release a frente_**, pois irá facilitar encontra a release quando estiver visualizando uma **HU**.
> 
> Utilize o botão **Copiar** no canto superior direito do bloco abaixo para colar o registro padronizado diretamente no ticket.

```text
RLSE00000000 - ES014 - PI4 Sprint 3/Sprint 4 - SIMTX-xxxxx-xxxxxx (Funcionalidades)
```

---

> [!IMPORTANT]
> O campo **Número** é gerado automático.
> 
> O campo **Grupo de atribuição** preenchido como **SUDEB_Estruturantes de TI**
>
> O campo **Atribuição a** informar o nome da pessoa que irá criar a **Mudança [CHG]**
>
> O campo **Tipo** Selecionar **Tarefa Implantação/Equalização HMP**.
>
> O campo **Prioridade** Selecionar **4 - Baixa**.
> 
> O campo **Estado** Selecionar **Trabalho em andamento**.

---

> [!TIP]
> **Descrição resumida:** Copiar o texto abaixo e colar no campo **Descrição resumida** da release.
> 
> Utilize o botão **Copiar** no canto superior direito do bloco abaixo para colar o registro padronizado diretamente no ticket.

```text
PLANO DE IMPLANTAÇÃO - CHG
```

> [!TIP]
> **Descrição:** Copiar o texto abaixo e colar no campo **Descrição** da release.
> 
> Utilize o botão **Copiar** no canto superior direito do bloco abaixo para colar o registro padronizado diretamente no ticket.

```text
🎯 Identificação da Release e Ativos

---------------------------------------------------------------
⚠️ 2. Pré-requisitos e Dependências CRÍTICAS (ATENÇÃO)
1. Vincular library SIMTX-xxxxx-xxxxxx-PRD
1.1 Variáveis novas 

Não se aplica


Acessar Documento de Checklist SharePoint:
🔗 Não se aplica

---------------------------------------------
Tarefa de Deploy na Mudança (CHG)
---------------------------------------------
🛠️ Roteiro de Execução (Passo a Passo)

Repositório: SIMTX-xxxxx-xxxxxx


Tag de Produção: prd/1.2.1.0
🔗https://devops.caixa/projetos/Caixa/_git/SIMTX-xxxxx-xxxxxx?version=GTprd/1.2.1.0

Pipeline de Build (CI):
🔗https://devops.caixa/projetos/Caixa/_build/results?buildId=906771&view=results

Release de Deploy (CD): SIMTX-xxxxx-xxxxxx > SIMTX-xxxxx-xxxxxx-1.2.1.0(1)
🔗 https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-pipeline-progress&releaseId=571345


🔄 Plano de Retorno (Rollback de Emergência)

Ação 1 (Parar o Serviço): Realizar o **Redeploy** da release [ SIMTX-xxxxx-xxxxxx > SIMTX-xxxxx-xxxxxx-1.2.0.1(3) ].
🔗https://devops.caixa/projetos/Caixa/_releaseProgress?_a=release-pipeline-progress&releaseId=566006

Artifacts: refs/tags/prd/1.2.0.1



-------------------------------------------------------
Tarefa de Swagger na Mudança (CHG)
-------------------------------------------------------
Não se aplica


-----------------------------------------------------------------------
Tarefa de Banco de Dados  (DML) na Mudança (CHG)
-----------------------------------------------------------------------
🛠️ Roteiro de Execução (Passo a Passo)

Executar o script de carga inicial - História [  ].
 🔗 Não se aplica
 
🔄 Plano de Retorno (Rollback de Emergência)

Executar o script de Rollback para remover os dados inseridos pela História [ ].
🔗 Não se aplica
```
