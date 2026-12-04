---
id: provider-handoff
title: "Continue o trabalho em outro provider"
description: "Troque de provider no mesmo CodingAgent e confira a continuidade da conversa e do trabalho."
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/pt-br/docs/provider-handoff
---

# Continue o trabalho em outro provider

Você começou uma tarefa e quer continuá-la com outra ferramenta de programação com IA. Com o **Handoff**, o Kavor troca a ferramenta no mesmo CodingAgent e mantém sua posição e suas Connections no Canvas.

Um **provider** é a ferramenta de IA que executa o CodingAgent. O procedimento vale para os providers suportados pelo Kavor. O exemplo abaixo usa Claude Code como origem e Codex como destino, com um segundo CodingAgent para revisar.

## Antes de começar

- Tenha os providers de origem e destino instalados e autenticados no mesmo computador. Para reproduzir o exemplo, prepare Claude Code e Codex. O painel de contas no cabeçalho ajuda a verificar o acesso.
- Abra um Workspace com um projeto de prática. No mesmo Canvas, tenha um CodingAgent no provider de origem para implementar e, se quiser acompanhar a dupla, outro com o Role **Code Reviewer**. **Role** é o papel que orienta as instruções do agente.
- Inicie o CodingAgent que implementa com **Relaunch**. Faça pelo menos um turno no provider de origem para ter uma conversa que o destino possa consultar.

### Copie este prompt

Cole no CodingAgent do Claude Code. Use um Workspace de prática em que `README.md` possa ser criado ou editado.

```prompt
Adicione uma seção “Como testar” ao README.md, sem alterar outros arquivos. Neste turno, apenas examine o projeto e indique o comando de teste que você encontrou. Se não encontrar um, diga isso. Aguarde minha confirmação antes de editar.
```

**Resultado esperado:** o Claude Code informa o comando encontrado ou diz que não encontrou um, e o arquivo continua como estava. Essa resposta e a instrução de alterar somente o README ajudam a conferir a continuidade.

## Como trocar de provider manualmente

Use a linha do provider quando você já sabe com qual ferramenta quer continuar.

1. No CodingAgent que está trabalhando, clique na linha do provider, logo abaixo do nome. O controle se chama **Continue with another provider**.
2. Selecione o destino, como **Codex**. Leia a explicação e confira **Model**, **Permission** e **Account** quando aparecerem. Se o destino estiver em **Needs setup**, resolva a instalação ou o login conforme o motivo mostrado.
3. Clique em **Switch to** seguido do nome do destino, como **Switch to Codex**. Se houver um turno em andamento, o Kavor aguarda o fim. Se o CodingAgent estiver ocioso, a troca começa logo.
4. Confira se a linha do mesmo Node mostra o destino e se as Connections continuam ali. Na primeira visita, o destino abre sua própria sessão e pode ler o que o provider anterior salvou. A sessão nativa original fica no provider de origem. Se o destino falhar ao iniciar, confira a mensagem no Node e qual provider ficou em uso.

![CodingAgent com Codex no cabeçalho, Connection ainda visível e resposta que identifica a restrição do README.](https://media.agentkavor.com/releases/3.0.0/guides/switch-coding-agent-provider/poster.54ce5f268e13.png)

*Neste exemplo, o mesmo CodingAgent passa de Claude Code para Codex e recupera a restrição registrada antes da troca.*

[Veja um exemplo de troca de provider](https://agentkavor.com/pt-br/videos/switch-coding-agent-provider)

## Como conferir se o contexto chegou

Ver a nova ferramenta no cabeçalho confirma a troca. Para verificar se ela recuperou a tarefa, peça um resumo no mesmo CodingAgent antes de liberar a próxima ação. No exemplo, cole o pedido abaixo quando a sessão do Codex estiver pronta.

```prompt
Antes de editar, resuma a restrição e a próxima etapa que ficaram combinadas na conversa anterior. Aguarde minha confirmação.
```

**Resultado esperado:** o Codex identifica que o trabalho está limitado a `README.md` e explica o que falta fazer. Se a resposta não recuperar isso, informe a restrição de novo antes de autorizar a edição. Se você voltar manualmente a um provider já usado por esse CodingAgent, o Kavor retoma a sessão anterior desse provider com acesso ao que aconteceu desde a última saída.

## Quando o Kavor pode trocar sozinho

Se um provider esgotar a capacidade, o Kavor pode buscar uma alternativa ao fim do turno. A troca de conta usa outro login do **mesmo provider** e a rotação tem prioridade. O Handoff automático é uma troca de **provider** e depende de o Kavor confirmar que a capacidade disponível das contas elegíveis no provider atual se esgotou. Uma conta fixa, uma leitura de uso inconclusiva ou capacidade ainda disponível podem manter o CodingAgent onde está.

1. No menu da linha do provider, confira **Automatic provider handoff** para esse CodingAgent.
2. Para **Workspace providers**, abra o painel de contas de cada provider no cabeçalho e ative **Provider Auto Handoff** para a origem e pelo menos um destino. Esses controles começam desligados. Para usar uma lista própria, clique em **Change in Settings**, abra **Collaboration** e selecione **This CodingAgent's list**. Marque a origem e os destinos permitidos nessa lista.
3. O destino precisa estar instalado, autenticado e com capacidade disponível. Com um Role, a troca automática usa um provider que esse CodingAgent ainda não visitou, se o Kavor confirmar uma combinação de modelo e nível de raciocínio para a conta. Quando o Kavor comprova que a combinação está indisponível, pode pedir um substituto.

Para confirmar uma troca automática, veja se o mesmo Node passou a mostrar outro provider. Quando falta um destino elegível, o provider atual permanece em uso.

![Configurações de Collaboration com Automatic provider handoff ligado e as opções Workspace providers e This CodingAgent's list.](https://media.agentkavor.com/releases/3.0.0/guides/automatic-handoff-settings/image.855559f043a9.png)

*Em Collaboration, escolha de qual lista vêm os providers permitidos para a troca automática.*

[Veja como funcionam as contas e a rotação no mesmo provider](./coding-agent-accounts.md). [Conheça os controles do CodingAgent](./coding-agent.md).
