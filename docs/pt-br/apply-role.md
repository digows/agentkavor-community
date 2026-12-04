---
id: apply-role
title: "Aplique um Role a um CodingAgent"
description: "Associe um Role, confira as instruções e compare a configuração pedida com a que está em uso."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/pt-br/docs/apply-role
---

# Aplique um Role a um CodingAgent

Quando um CodingAgent implementa e outro revisa, repetir a responsabilidade de cada um a cada conversa cria trabalho extra. No Kavor, você pode atribuir um **Role** a cada CodingAgent e conferir o que ele recebeu no próprio Canvas.

Um **Role** é o papel que orienta o trabalho de um CodingAgent. Ele reúne instruções, preferências de modelo e nível de raciocínio e uma identidade visual. O **provider** é a ferramenta de IA que executa o CodingAgent, como Claude Code ou Codex.

Neste exemplo, um CodingAgent implementa uma pequena mudança e outro revisa o resultado. Você vai configurar o primeiro como **Full-Stack Engineer** e pode repetir os passos com **Code Reviewer** no segundo.

## Antes de começar

Entre no Kavor e abra um Workspace com pelo menos um CodingAgent no **Canvas**, a área em que ficam os Nodes e as Connections. Se precisar criar um, adicione um CodingAgent pela barra de ferramentas e escolha **Claude Code**. Para testar a sessão, o provider precisa estar instalado e com login feito. Para configurar um CodingAgent parado, você pode deixar a sessão fechada.

## Como atribuir o papel de implementação

Se o CodingAgent ainda usa as instruções padrão, abra o seletor do próprio Node para definir o papel antes de começar.

1. No cabeçalho do CodingAgent que vai implementar, abra a aba **ROLE**. Se ele já tiver um Role, clique em **Change Role** para abrir a lista.
2. Na busca, digite **Full-Stack Engineer** e selecione o resultado. O painel mostra **Assign Full-Stack Engineer?** ao atribuir o primeiro Role. Ao trocar um Role existente, ele mostra os dois nomes.
3. Leia o efeito previsto e clique em **Confirm**. Com o CodingAgent parado, o Kavor salva o Role para a próxima inicialização e mantém o processo parado.

[![Aba ROLE aberta ao lado do CodingAgent, com a pergunta Assign Full-Stack Engineer e o botão Confirm.](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/detail.7c7d937b264b.png)](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/full.848640761304.png)

*O painel ROLE mostra qual papel será aplicado e o que acontecerá quando você confirmar.*

Se o CodingAgent já estiver rodando, a confirmação reinicia o processo imediatamente e interrompe um turno em andamento. Espere o turno terminar se quiser que ele conclua a tarefa atual. Conforme o provider e a sessão, o Kavor retoma a sessão existente ou abre outra que lê a conversa anterior. Por exemplo, quando o Claude Code instalado aceita aplicar o novo Role ao retomar, a conversa continua na mesma sessão. Leia o efeito mostrado pelo painel antes de confirmar. Se o Kavor bloquear a troca, veja o motivo ali antes de tentar novamente.

## Como ver as instruções e o modelo em uso

Depois de confirmar, o painel **ROLE** mostra os dados que ajudam a conferir a atribuição.

- Reabra **ROLE** e procure **Full-Stack Engineer**, o ícone do Role e a seção **Prompt** com as instruções. O Node adota a identidade visual do Role. Um nome que você escolheu para o CodingAgent continua visível.
- Veja **Role defaults** para entender o que o Role pede por provider. Em **This CodingAgent**, confira **Requested**. A linha **Running**, quando disponível, mostra o que o processo está usando. A comparação ajuda quando você definiu preferências específicas para aquele CodingAgent ou o provider recusou a configuração pedida.
- Se houver um segundo CodingAgent, aplique **Code Reviewer**. Agora o Canvas mostra quem implementa e quem revisa. Os dois continuam com seus próprios processos e sessões.

[Entenda como dividir responsabilidades no Canvas](./agents-and-roles.md).
