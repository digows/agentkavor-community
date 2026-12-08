---
id: reuse-team
title: "Adicione um Team e salve a sua equipe"
description: "Monte uma equipe no Canvas e salve uma seleção de Nodes e Connections para reutilizar."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/pt-br/docs/reuse-team
---

# Adicione um Team e salve a sua equipe

Se você monta a mesma equipe de implementação e revisão todo projeto, pode reaproveitar a estrutura em vez de criar e conectar cada elemento do zero. No Kavor, você pode adicionar um **Team** do catálogo e salvar uma seleção sua para usar depois.

Um **Team** é um arranjo reutilizável de **Nodes** e **Connections**. Os Nodes são os elementos do Canvas, como um CodingAgent ou uma Sticky Note. As Connections ligam esses elementos. Um Team pode trazer CodingAgents com papéis, ou **Roles**, já definidos.

Vamos usar um modelo com quem implementa e quem revisa e salvar uma seleção menor para reutilizar em outro Workspace.

## Antes de começar

Entre no Kavor e abra um Workspace de prática com espaço livre no Canvas. Mantenha uma conexão à internet para salvar na sua biblioteca. Você só precisa instalar e autenticar um provider, como Claude Code ou Codex, quando quiser iniciar o CodingAgent que o usa.

## Como montar uma equipe a partir de um modelo

Para partir de uma estrutura pronta, abra os detalhes do modelo e confira os papéis antes de colocá-lo no Canvas.

1. Abra **Roles & Teams** e selecione a aba **Teams**.
2. Abra **Build & Review Team**. Se o modelo não aparecer no seu catálogo, escolha outro e confira na descrição quais CodingAgents ele inclui. Para montar a dupla deste exemplo, procure os Roles **Full-Stack Engineer** e **Code Reviewer**.
3. Nos detalhes, clique em **Add to Canvas**. O Kavor insere os Nodes e as Connections juntos e mostra a seleção no Canvas. Os CodingAgents chegam com os Roles do modelo e ficam **parados**. Para usar um, escolha o provider se solicitado e clique em **Relaunch** nesse Node.

![O botão Add to Canvas insere a equipe e suas Connections, com os CodingAgents parados.](https://media.agentkavor.com/releases/3.0.0/guides/add-team/animation.b387736b3200.gif)

*Add to Canvas monta a estrutura da equipe. Você decide quando iniciar cada CodingAgent.*

## Como guardar a sua versão da equipe

Se você só quer reaproveitar a dupla ou ajustou o arranjo para o seu projeto, salve os Nodes que deseja usar de novo.

1. No Canvas, arraste a partir de uma área vazia para selecionar os Nodes da dupla. Se quiser guardar também uma Sticky Note com o objetivo do trabalho, inclua-a na seleção. Para conservar uma Connection, inclua os dois Nodes que ela liga.
2. Clique com o botão direito na área selecionada do Canvas e escolha **Create Team from selection…**.
3. Preencha **Name** com `Implementação e revisão` e **Category** com `Engenharia`. Confira a prévia, as listas **Nodes** e **Connections** e o que ficou de fora. Se a seleção mudar durante a revisão, clique em **Refresh review**, quando a opção aparecer.
4. Clique em **Create Team**. Em **Roles & Teams → Teams → Yours**, procure **Implementação e revisão**. Abra o Team e use **Add to Canvas** em outro Workspace para verificar que a estrutura pode ser reutilizada.

![Team Implementação e revisão aberto em Yours, com o mesmo arranjo de Nodes visível no novo Workspace.](https://media.agentkavor.com/releases/3.0.0/guides/save-reuse-team/poster.3d3685a8aee2.png)

*Da seleção no Canvas à biblioteca Yours, com reutilização em outro Workspace.*

[Veja como salvar e reaproveitar um Team](https://agentkavor.com/pt-br/videos/save-reuse-team)

O Team guarda a estrutura que você revisou, incluindo Roles, Guardrails das Connections incluídas e o texto integral das Sticky Notes selecionadas. Sessões, credenciais e conversas ficam fora. Confira o texto das notas antes de salvá-las na biblioteca vinculada à sua conta. Cada inserção cria uma equipe independente no Canvas.

[Veja como escolher as responsabilidades dos CodingAgents](./agents-and-roles.md).
