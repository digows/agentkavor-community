---
id: coding-agent
title: "CodingAgent no Kavor: seu harness favorito como parte de um grafo"
description: Escolha um provider, preserve sua experiência nativa e conecte o CodingAgent ao contexto, às ferramentas e aos participantes certos.
kind: guide
lastReviewedAt: 2026-11-03
canonicalUrl: https://agentkavor.com/pt-br/docs/coding-agent
---

# CodingAgent no Kavor: seu harness favorito como parte de um grafo

Um CodingAgent é o seu agente de programação executado na interface nativa do próprio provider, agora como um
participante visível do Canvas.

O Kavor não substitui cada harness por um chat genérico. Ele preserva a experiência do provider e acrescenta uma
estrutura ao redor dela: responsabilidade explícita, contexto alcançável, ferramentas, outros CodingAgents e limites
que você consegue inspecionar.

![Seletor de provider na toolbar do Kavor antes de adicionar um CodingAgent ao Canvas.](https://media.agentkavor.com/demos/coding-agent-provider-selector/poster.22c2dccb70c5.jpg)

[Veja a demonstração →](https://agentkavor.com/pt-br/videos/coding-agent-provider-selector)

## O que o CodingAgent possui

Cada CodingAgent representa uma sessão separada. O Node preserva a configuração e o estado necessários para executar
aquele papel, incluindo o provider escolhido e, quando o provider oferece essas opções, modelo, nível de esforço,
permissões e sessão nativa.

O provider é uma configuração do CodingAgent, não um tipo diferente de Node. O seletor reúne:

- Anthropic Claude Code;
- OpenAI Codex;
- Google Antigravity;
- xAI Grok;
- SST OpenCode.

Ao adicionar um CodingAgent pela toolbar, você escolhe primeiro o provider. Depois, configura aquela sessão de acordo
com o trabalho. As opções disponíveis podem variar porque o Kavor preserva as capacidades reais de cada harness em
vez de fingir que todos possuem o mesmo contrato.

## Contas, uso e rotação

Você pode acompanhar o uso dos providers no header e abrir o painel de **Accounts** para adicionar contas, escolher
quais participam de cada Workspace e usar seleção **Automatic** ou uma conta fixa. O login nativo continua disponível;
configurar outras contas é opcional e não substitui o login dos aplicativos do provider.

O [guia de CodingAgent Accounts](./coding-agent-accounts.md) explica as janelas de uso, a distribuição entre
Workspaces, a cópia inicial de preferências, a troca com continuidade da sessão e os limites de cada provider.

## O que ele faz sozinho

Sem nenhuma Connection, um CodingAgent ainda é uma sessão provider-native dentro do Workspace. Você pode conversar,
usar as ferramentas que o harness oferece e escolher seu diretório de trabalho. Esse diretório pode estar fora da
raiz do Workspace quando o papel exige outro repositório ou worktree; a associação permanece explícita na sessão.

O Node já ajuda a separar contextos: uma sessão pode investigar o problema enquanto outra implementa. Porém, sem um
grafo, o contexto compartilhado continua dependendo do que você fornecer dentro de cada conversa.

É a Connection que transforma a sessão isolada em participante de um sistema de trabalho.

### Fornecer um arquivo ou uma captura na entrada

Na sessão aberta, você também pode colar arquivos do clipboard do sistema ou imagens PNG/JPEG. O Kavor insere uma
referência ao arquivo, sem criar um File ou uma Connection no Canvas. Confira o caminho e escreva o pedido antes de
enviá-lo; interpretar a imagem continua dependendo das capacidades do harness.

O [guia do Terminal](./terminal.md#cole-arquivos-e-imagens-na-entrada-da-sessão) explica o procedimento, os limites e a
diferença entre uma referência colada e um recurso mantido no grafo.

## Inicie, reinicie ou encerre a execução

O Node e o processo do provider não são a mesma coisa. Você pode manter o CodingAgent no Canvas mesmo quando a
execução está encerrada.

- **Start** inicia uma sessão parada no diretório selecionado. Repetir Start em uma sessão em execução não cria
  outro processo.
- **Restart** encerra o processo atual e inicia sua substituição, mantendo a conta, a raiz de trabalho e a intenção
  de retomar a sessão nativa. Não é limpar o histórico nem desfazer alterações no projeto.
- **Shutdown** encerra a execução, sem excluir o Node ou o histórico nativo. Use Start quando quiser voltar a
  executá-lo.

O Kavor mostra as etapas de preparação e informa quando o provider está pronto ou quando a inicialização falhou.
Autenticação, aprovações de ferramentas e confirmações de MCP continuam sob seu controle. A preferência
**Skip trust prompts**, descrita abaixo, trata especificamente da confiança na pasta e em seus hooks; não é uma
autorização geral para responder a outros diálogos.

Se a inicialização falhar, leia o erro antes de repetir. Corrija o diretório ausente, a instalação, a autenticação
ou outro requisito indicado e use **Retry**. Uma tentativa nova não deve ser confundida com a sessão anterior nem
com a confirmação de que a tarefa foi executada.

## Hiberne CodingAgents ociosos

A hibernação libera a memória de um CodingAgent que ninguém está usando e o traz de volta, na mesma sessão, quando ele
é necessário. Hibernar é o mesmo Shutdown de sempre, e acordar é o mesmo Start: a sessão retomada e a escolha da conta
seguem as regras normais de inicialização.

A hibernação vem desligada. Para ligá-la em todos os Workspaces:

1. Abra **Settings → Agents**.
2. Ligue **Hibernate idle CodingAgents**.
3. Em **After idle for**, escolha 1 h, 2 h, 4 h, 8 h ou 24 h. Ao ligar, 2 h já vem selecionado.

Cada CodingAgent pode ter a própria regra. Na aba **Session** das configurações do CodingAgent, o campo
**Hibernate when idle** oferece **Use Kavor setting**, que é o padrão e mostra o valor atual, **Never** ou um dos
tempos da lista. Essa escolha vale mesmo com a configuração do Kavor desligada e entra em vigor na hora.

### O que conta como ocioso

Um CodingAgent está ocioso quando, durante todo o tempo escolhido, não houve turno, entrada sua no terminal, mensagem
entregue nem evento de hook do provider. Abrir ou focar o CodingAgent recomeça a contagem.

Ele nunca hiberna enquanto:

- está trabalhando ou tem trabalho em segundo plano;
- tem uma pergunta ou aprovação pendente;
- tem uma mensagem retida ou na fila para ele;
- está no meio de uma troca de provider ou de conta.

Quando isso termina, a contagem precisa chegar de novo ao tempo inteiro.

### Como ele aparece hibernado

O status mostra **Hibernated** com um anel vazado. A última tela fica esmaecida, com **Hibernated** e
**Click or type to wake** no centro. Essa tela só aparece enquanto o Kavor continua aberto: depois de reiniciar o
Kavor, a área mostra apenas o selo **Hibernated**. No quadro de status, um CodingAgent hibernado conta como Idle.

Um CodingAgent hibernado continua hibernado quando o Kavor reinicia; o Kavor não o inicia ao abrir.

### O que o acorda

- clicar nele, focá-lo ou digitar na área do terminal. O que você digita enquanto ele acorda é guardado e enviado
  assim que a sessão fica pronta;
- uma mensagem de outro CodingAgent;
- uma mensagem de Chat que chega por um Channel;
- um Trigger ou outra operação do Kavor que precise dele em execução.

Enquanto acorda, o status mostra **Waking…**. Uma mensagem para um CodingAgent hibernado inicia o destinatário, espera
que ele fique pronto e é entregue uma vez, com o mesmo modo de entrega e os mesmos Guardrails de um destinatário em
execução. Uma mensagem retida não o acorda; ele acorda quando você a aprova.

Um CodingAgent que você desligou com **Shutdown** não é acordado por mensagens nem por Triggers. Para Chat, ele
continua respondendo que é preciso usar `/start`.

Se a inicialização falhar, o CodingAgent mostra o erro real, como em qualquer falha de inicialização, e continua
parado. A mensagem que tentou acordá-lo falha com esse erro, visível para quem enviou, e as seguintes ficam na fila
até que algo o inicie.

## Inicie sem prompts de confiança

**Skip trust prompts** evita que a inicialização interativa gerenciada pelo Kavor pare para perguntar se você confia
na pasta ou em seus hooks. A preferência vem **ligada por padrão**, inclusive em CodingAgents existentes que ainda
não tenham um valor salvo. Ela pertence ao Node, não ao Workspace nem a uma configuração global.

O alvo é o **diretório efetivo de inicialização**: ele pode ser a raiz do Workspace, um diretório escolhido em
**Working directory** ou o diretório associado ao CodingAgent. A preferência acompanha novas inicializações,
retomadas e reinicializações gerenciadas, tanto com a conta Main quanto com contas gerenciadas pelo Kavor.

**Não abra código desconhecido contando com o prompt de confiança como barreira.** Ao escolher uma pasta para
trabalhar com essa preferência ligada, você aceita o que o provider carrega de um repositório confiável. Isso inclui
hooks do próprio projeto, não apenas os hooks de integração do Kavor.

### Altere a preferência antes da próxima inicialização

1. Abra **Settings** no CodingAgent e localize **Skip trust prompts** na seção **Startup**, abaixo de **Permission**.
2. Desligue a opção se quiser que o provider use seu comportamento nativo de confiança.
3. Confira também **Working directory** e **CLI args**. Uma configuração nativa explícita continua tendo precedência.
4. Aplique pela ação de inicialização mostrada no painel — **Save & restart**, **Start** ou sua confirmação inline.
   Reiniciar encerra a execução atual; mudar apenas o switch não faz isso.

**Applies on next start** significa que a alteração vale na próxima inicialização. Enquanto há uma sessão em execução,
uma mudança ainda não aplicada aparece como **Pending — applies on next start**. Fechar o painel não salva o rascunho,
não reinicia o provider e não responde a um prompt que já esteja na tela.

Se a aplicação falhar, o painel mantém o rascunho e o erro para você corrigir e tentar novamente. Desligar a preferência
faz o Kavor deixar de fornecer seus skips e de responder automaticamente à confirmação de pasta; não desfaz ações
já executadas nem revoga confiança que o próprio CLI tenha salvo. Uma pasta já confiável pode continuar sem perguntar.

Trocar de provider conserva a preferência. Clonar o Node, fazer um Fork compatível ou copiar o Node no Canvas também
preserva o valor, inclusive quando você o desligou. Isso não transforma uma cópia do Node em cópia da conversa nativa.

### O efeito depende do provider

| Provider | O que muda na inicialização |
| --- | --- |
| **Codex** | O Kavor fornece confiança para a pasta efetiva e dispensa a confirmação de hooks, incluindo os hooks do repositório. Isso não muda o preset de permissões das ferramentas. |
| **Claude Code** | O Kavor responde à tela de confiança da pasta quando a reconhece com segurança. A tela pode aparecer brevemente. A aprovação do MCP de projeto continua separada. |
| **Antigravity** | O Kavor fornece a pasta como confiável na configuração de inicialização, sem gravar essa preferência de confiança no arquivo nativo. |
| **Grok** | O Kavor solicita ao CLI que confie na pasta. O próprio Grok pode registrar essa confiança em seu arquivo nativo. |
| **OpenCode** | Não há confirmação de confiança de pasta ou hooks. O switch fica desabilitado com **Not required**; seu valor é conservado para uma futura troca de provider, sem aplicar um skip ao OpenCode. |

O Kavor não grava os arquivos nativos de confiança. Isso é diferente de o próprio provider registrar uma decisão:
Claude Code pode lembrar a pasta aceita em `.claude.json`, e Grok pode registrá-la em `trusted_folders.toml`.

No Claude Code, o Kavor só confirma a tela reconhecida de confiança da pasta, no máximo uma vez por inicialização,
e verifica a seleção de **Yes, I trust this folder** antes de enviar a confirmação. Se a tela não for reconhecida
ou você já tiver começado a interagir com a sessão, ele não responde automaticamente. Na pasta pessoal, o Claude Code
pode manter essa confiança apenas durante a sessão e perguntar de novo na próxima inicialização.

Se uma atualização do CLI mudar o prompt ou a forma de dispensá-lo, a confirmação pode aparecer normalmente no
Terminal. Leia o que está sendo pedido e responda você; a preferência não promete remover qualquer diálogo.

### O que confiar na pasta permite carregar

Confiar não é apenas esconder um aviso. Cada provider aplica suas próprias regras ao conteúdo do projeto:

- **Codex:** configurações do projeto em `.codex`, regras, servidores MCP declarados e hooks.
- **Claude Code:** configurações, hooks, instruções, regras, skills e permissões declaradas pelo repositório.
  Grants como `permissions.allow` e `additionalDirectories` tornam-se elegíveis sob as regras nativas.
- **Antigravity:** `AGENTS.md`, `GEMINI.md`, regras e skills em `.agents`, custom agents, plugins, hooks e configurações MCP.
- **Grok:** configurações de MCP e LSP, hooks, instruções, skills, permissões, plugins e workflows do projeto, além do
  carregamento de `.envrc`.

Esse conteúdo pode afetar a sessão antes do primeiro pedido ao modelo. Hooks podem executar ao abrir o CodingAgent;
descobrir uma skill, uma regra ou um script, porém, não significa executar todos eles automaticamente. O efeito
depende do conteúdo, da configuração e das regras nativas do provider.

Por isso, revise a origem e o conteúdo do repositório antes de iniciá-lo como confiável. Desligue a preferência
**antes de iniciar o CodingAgent nesse diretório** se quiser preservar a pergunta nativa. Isso não é um modo isolado
para analisar código hostil, nem garante que um provider já configurado voltará a perguntar.

### Confiança não substitui outras aprovações

**Skip trust prompts** não escolhe um preset de permissões, não gera concessões de ferramentas e não faz login.
Permissões declaradas pelo próprio projeto podem passar a valer sob as regras nativas após a confiança, como
descrito acima.
Autenticação, consentimentos iniciais do provider, aprovações de ferramentas e outros diálogos continuam seguindo o
contrato nativo. A preferência também não altera Connections, Guardrails ou `Allow workspace editing`.

No **Claude Code**, o `.mcp.json` do repositório mantém a própria aprovação de servidores MCP. O Kavor não responde
a ela nem grava uma configuração para aprová-la. Essa confirmação não é a mesma coisa que a integração MCP do Kavor.

Argumentos nativos explícitos em **CLI args** vencem os defaults gerados quando há conflito. Um subcomando nativo
não recebe os skips gerados pelo Kavor. No Codex, uma opção `-c` de outro assunto, como seleção de modelo, não cancela
a confiança gerada para a pasta; uma configuração que sobrescreve a mesma chave de confiança pode fazê-lo.
Desligar o switch também não neutraliza uma opção de confiança que você tenha fornecido por conta própria.

## Separe o trabalho com Git worktrees

Uma nova conversa separa contexto. Um Git worktree separa também o checkout, com diretório, arquivos e index próprios.
Isso permite que dois CodingAgents trabalhem em branches diferentes sem trocar a branch do checkout compartilhado.

No controle **Git** do CodingAgent:

1. escolha a referência de base e um nome para o worktree;
2. use **Create** para criar o worktree gerenciado em `.worktrees/` e associá-lo àquele CodingAgent;
3. ou use **Use** em um worktree existente para selecionar seu diretório;
4. confira a raiz e a branch exibidas antes de pedir alterações ou commits.

Selecionar **Workspace root → Use** devolve o CodingAgent à raiz do Workspace; isso não remove o worktree anterior.
Criar ou selecionar um worktree para o agente não muda a branch, o index ou os arquivos do checkout compartilhado.
Operações posteriores de merge e limpeza são decisões separadas.

Ao mudar a associação Git de um CodingAgent em execução, o Kavor relança a sessão na raiz selecionada, preservando a
identidade nativa para retomada quando o provider permite. Uma sessão deliberadamente parada continua parada. Se a
retomada falhar, o erro permanece visível para correção e Retry; não trate a troca da raiz como prova de prontidão.

O worktree não é uma cópia completa do ambiente local. Dependências instaladas e arquivos não versionados, como
configurações locais, podem não existir nele. Prepare o que o projeto exige, sem copiar credenciais automaticamente.
Um caminho inexistente ou um worktree inválido deve ser corrigido antes da inicialização, não substituído
silenciosamente por outro diretório.

A remoção de um worktree é diferente de remover seu Node. O Kavor recusa remover ou finalizar um worktree ainda
referenciado por outro CodingAgent. Se a pasta foi removida fora do Kavor, revise o estado Git e recupere a associação
antes de continuar.

## Trabalhe com vários Git roots

Uma pasta de Workspace pode conter mais de um repositório. O Kavor trata cada repositório que você confirma como um **Git root** do Workspace, e cada root mantém sua própria branch, mudanças, commits e operações remotas. Uma pasta de Workspace que é um único repositório, sem repositórios aninhados, mantém o layout de repositório único de hoje.

**Detecte e confirme roots.** O Kavor procura repositórios dentro da pasta do Workspace e os lista em **Detected** (Detectados), com o caminho relativo, como `kavor-web/packages/ui-kit`. Nada muda no disco até você escolher **Add** (Adicionar), que transforma o repositório em root e o seleciona. Para adicionar um repositório que não foi detectado, use **Add root…** (Adicionar root…), que abre o seletor de pastas na pasta do Workspace. O Kavor recusa uma pasta fora do Workspace, uma pasta que não é repositório e uma pasta que já é root.

A detecção é intencionalmente limitada. O Kavor não detecta um worktree de um root, incluindo o worktree gerenciado de um CodingAgent, e ignora submódulos Git, porque o repositório pai os gerencia. Ele pula pastas que o repositório que as contém ignora, como `node_modules` ou saídas de build, e para em uma profundidade fixa. Um repositório detectado continua listado até você adicioná-lo; não há ação de descartar. Um repositório que aparece depois, por exemplo após um clone, aparece como detectado e nunca bloqueia nada.

**Remova um root.** **Remove root** (Remover root) tira o repositório da lista do Workspace e o devolve para **Detected**. Os arquivos permanecem no disco. O Kavor recusa remover um root ao qual um CodingAgent está fixado e informa quais CodingAgents são, para que você os mova ou desvincule antes.

**Trabalhe por root.** O seletor de branch lista todos os roots em uma coluna **Repositories** (Repositórios), com o estado e a sincronização de cada um. Selecionar um root restringe os controles Git, as referências, a busca e as ações a esse root; os outros roots não mudam. O Kavor nunca troca nem cria uma branch em vários roots ao mesmo tempo. Em **Changes** (Mudanças), cada root é um grupo acima de Staged, Unstaged e Conflicts, com a própria branch e contagem de arquivos. O compositor mostra **Commit to** (Commit em) com o root e a branch selecionados, e um commit leva apenas os arquivos staged desse root. **Commit + Push** envia apenas esse root. A barra de status mostra o pior estado entre os roots e a contagem de repositórios detectados.

**Escolha um root para um CodingAgent.** Por padrão, um CodingAgent abre na pasta do Workspace e enxerga todos os projetos; o estado Git e as mudanças dele aparecem por root. No popover Git Root dele, você pode fixar o CodingAgent a um root, no checkout desse root ou em um dos seus worktrees. Ele então abre nesse root ou worktree, e Changes mostra só esse root. Mudar o root reinicia o CodingAgent e retoma a mesma sessão quando o provider permite. Os estados ocupados que já desabilitam a escolha continuam valendo.

Limitação: os roots são encontrados apenas dentro da pasta do Workspace. Um repositório fora dela não pode ser um root.

**Limitação conhecida:** se a pasta do Workspace passar por um atalho de pasta (symlink), um CodingAgent fixado numa raiz pode não mostrar o item Git na barra de status, e o painel Changes pode listar todas as raízes desse CodingAgent. No Windows, o mesmo pode acontecer se a letra do disco estiver gravada em minúscula. As ações Git continuam agindo na raiz certa. A correção vem na próxima versão.

## Continue por outro caminho com Fork

**Fork** cria outro CodingAgent a partir do histórico nativo de uma sessão existente. A origem permanece independente;
o novo Node recebe outra identidade de sessão e uma Connection com quem solicitou o Fork.

Use-o para explorar uma alternativa sem recomeçar a conversa, ou separar uma investigação a partir de um contexto já
construído. Depois do Fork, defina o objetivo e a condição de parada do novo CodingAgent.

O suporte depende do provider e da versão instalada. Claude Code, Codex, Grok e OpenCode possuem integração de Fork;
Antigravity não oferece essa capacidade no Kavor. É necessário existir uma sessão nativa que possa ser bifurcada.
Quando o histórico não está disponível ou o provider não aceita a operação, o Kavor informa a falha em vez de
substituí-la por uma conversa vazia apresentada como Fork.

Fork não cria uma branch Git, não prepara dependências e não isola arquivos por si só. Por padrão, a nova sessão usa a
mesma raiz da origem; selecione um worktree separado quando a alternativa também precisar de isolamento de código.
Esse worktree deve estar preparado antes de ser usado. Copiar e colar um Node no Canvas também não substitui Fork:
a cópia não transporta o histórico nativo da sessão.

## Converse por Channels

Você também pode conversar com esse mesmo CodingAgent por um Channel, começando pelo WhatsApp. O agente continua no
desktop, usando o contexto e os limites do seu Workspace; a conversa remota não substitui o harness nem cria outro
agente na nuvem. Veja [Agent Kavor e Channels](./agent-kavor.md) para configurar a conversa e selecionar o destinatário.

Você pode pedir que o CodingAgent publique um resultado em uma conversa habilitada daquele Workspace, mesmo quando
o trabalho começou no desktop. Esse envio escolhe um destino explícito; não é uma mensagem para outro CodingAgent
nem uma transmissão para todos os Channels. Uma resposta a um pedido humano, por sua vez, mantém a conversa original.
Veja [como receber avisos sem iniciar outro pedido no WhatsApp](./agent-kavor.md#receba-avisos-sem-iniciar-outro-pedido-no-whatsapp).

O mesmo guia explica o preparo automático de áudio recebido, a preservação do original e os limites reais de imagens
e vídeos. Esses recursos não tornam todos os providers leitores universais de mídia nem contornam aprovações do desktop.

### Avisos de atenção nos seus Channels

Quando um CodingAgent para em uma pergunta ou em uma aprovação, o Kavor envia um aviso para uma conversa de Channel. O
aviso vai para a conversa cujo pedido iniciou esse trabalho. Outros trabalhos notificam o grupo do Workspace ou, quando
o Workspace não tem grupo, a sua conversa pessoal. O aviso nomeia o Workspace e o CodingAgent.

Quando o provider permite, você responde ao aviso ali mesmo, com botões ou uma lista no WhatsApp, e o CodingAgent
continua na mesma sessão. O aviso termina então indicando de onde veio a resposta: **Answered here**, **Answered in
Kavor** ou **Answered on** no outro Channel. Se o pedido deixou de existir antes que alguém respondesse, o aviso termina
com **No longer waiting**. Um aviso respondido ou fechado em outro lugar não pode mais ser respondido pelo Channel.

Na versão 3.0.2, você pode responder a esses pedidos por um Channel:

- **Claude Code** 2.1.337 ou posterior: aprovações e perguntas. O diálogo do terminal continua visível, e vale a
  primeira resposta, seja ela dada pelo Channel ou pelo terminal.

- **OpenCode**: perguntas e aprovações.

- **Grok** 1.0.104 no macOS e no Linux: perguntas, aprovações e planos. Um plano é aprovado ou mantido em planejamento,
  com feedback opcional.

- **Codex**: perguntas assíncronas de gpt-6.2-sol e gpt-6.2-astra no codex-cli 0.172.0 para macOS em Apple silicon.


Qualquer outra pergunta ou aprovação envia um aviso que você responde no Kavor. Limites por provider:

- **Claude Code** abaixo de 2.1.337 é respondido no Kavor. A elicitação MCP é sempre respondida no terminal.

- **Codex**: aprovações são respondidas no terminal, e o aviso mostra o pedido somente leitura.

- **Grok** sob um perfil de sandbox, no Windows ou em outra versão é respondido no Kavor.

- **Antigravity** é respondido no Kavor.


## O que ele ganha no grafo

Um CodingAgent pode trabalhar com qualquer Node alcançável por um caminho de Connections válidas em seu componente.
Nem todo recurso precisa estar diretamente ligado a ele.

As Connections diretas envolvendo CodingAgent possuem papéis específicos:

| Connection | O que acrescenta |
| --- | --- |
| **CodingAgent + Specification** | Coloca intenção, escopo e critérios duráveis no grafo. A Connection direta pode receber `specification_read_only`. |
| **CodingAgent + Sticky Note** | Acrescenta memória informal compartilhada para decisões abertas, progresso e findings. Pode receber `sticky_note_read_only`. |
| **CodingAgent + File** | Torna uma fonte canônica do filesystem explícita no trabalho. Pode receber `file_read_only`. |
| **CodingAgent + Terminal** | Permite executar comandos, acompanhar processos e consultar evidências no shell. Pode receber `terminal_read_only`. |
| **CodingAgent + WebBrowser** | Permite observar e operar as páginas reais daquele WebBrowser no mesmo estado visível ao humano. |
| **CodingAgent + CodingAgent** | Une participantes ao mesmo componente. CodingAgents alcançáveis podem trocar mensagens assíncronas e consultar o contexto necessário para coordenar o trabalho. |
| **Trigger + CodingAgent** | Seleciona aquela sessão ativa como alvo direto de um prompt agendado. O Trigger não inicia uma sessão que você fechou. |

Alcance não elimina contratos diretos. Se a Connection exata entre um CodingAgent e um recurso possui um Guardrail,
essa restrição continua valendo para aquele par mesmo quando outra rota existe no grafo.

## Padrões úteis

### Implementar a partir de um contrato

Conecte uma Specification, um CodingAgent com papel de Implementer e um Terminal. O agente lê o contrato na fonte,
altera apenas o escopo necessário, executa as verificações e registra outputs na Specification.

Esse desenho mantém a intenção fora do histórico da conversa e deixa a evidência no Workspace.

### Separar implementação de revisão

Use sessões diferentes para Implementer e Reviewer. Ambos alcançam a mesma Specification e as evidências, mas cada um
recebe uma pergunta diferente.

O Implementer pergunta “como cumprir o contrato?”. O Reviewer pergunta “o resultado realmente cumpre o contrato e
quais riscos permanecem?”. A separação reduz a chance de a revisão herdar automaticamente as premissas do autor.

### Combinar providers sem criar uma competição

Providers diferentes podem participar do mesmo grafo. Use essa combinação quando outra interface, outro modelo ou
outra linha de raciocínio melhorar uma responsabilidade concreta.

Não adicione um provider apenas para aumentar o número de agentes. Primeiro defina o papel, o resultado esperado e a
condição de parada; depois escolha o harness que melhor serve ao trabalho.

### Trabalhar com uma página viva

Conecte um WebBrowser quando a tarefa depende de uma interface web real. Você continua vendo e usando as mesmas abas;
o CodingAgent pode navegar, interagir, esperar por mudanças e capturar evidências sem reconstruir a página a partir
de texto colado no chat.

O WebBrowser pode permanecer ativo quando você troca de Workspace e reaparecer no mesmo estado ao retornar. Isso
permite que o agente continue um trabalho já autorizado sem exigir que a página seja recarregada a cada mudança de
contexto visual.

![CodingAgent e WebBrowser conectados no Canvas](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)

[Veja a demonstração →](https://agentkavor.com/pt-br/videos/web-browser-node)

### Consultar a sessão atual de outro CodingAgent

Um CodingAgent alcançável pode consultar passivamente os turnos já concluídos da sessão provider-native de outro
CodingAgent. A leitura é paginada e serve para recuperar raciocínio, evidências e contexto que ainda não viraram uma
mensagem ou output durável.

Essa consulta não envia entrada ao provider, não ativa a sessão lida e não substitui uma mensagem quando o outro
agente precisa agir, decidir ou responder. Se a sessão mudar durante a paginação, a continuação antiga é recusada;
o leitor deve começar outra consulta para não misturar históricos diferentes.

## Um grafo prático

```text
Specification — Implementer — Reviewer
                    │            │
                  Terminal    Sticky Note
                    │
                   File
```

As linhas representam Connections sem direção persistida. Todos os Nodes fazem parte do mesmo componente alcançável.
O Implementer executa o contrato, o Reviewer produz uma avaliação independente e a Sticky Note mantém questões ou
findings visíveis para a decisão humana.

Esse desenho não é uma sequência automática. Mensagens coordenam handoffs; Specifications e outros recursos
preservam o que precisa sobreviver às sessões; você decide quando o trabalho está aceito.

## Um prompt inicial melhor

Para um Implementer:

Cole no Implementer, com uma Specification pronta para implementação, os Files relevantes e um Terminal alcançáveis. O Reviewer precisa pertencer ao mesmo grafo para receber o pedido.

```prompt
Implemente somente o escopo definido na Specification alcançável. Antes de alterar código, identifique os Files e
as verificações relevantes. Use o Terminal para produzir evidências, registre o resultado como output da
Specification e peça ao Reviewer uma avaliação independente. Pare se uma decisão necessária estiver fora do
contrato.
```

**Resultado esperado:** Uma entrega delimitada registra alterações e verificações reais, seguida de um pedido de revisão. Se faltar contexto ou uma decisão do contrato, o agente informa a pendência.

Para um Reviewer:

Cole no Reviewer depois que o Implementer identificar a entrega e estabilizar o commit ou diff. Torne a Specification e as evidências alcançáveis.

```prompt
Compare a implementação e as evidências com os critérios da Specification. Procure comportamento incorreto,
cenários ausentes, regressões e riscos operacionais. Registre findings concretos antes de sugerir mudanças e não
aprove o trabalho apenas porque os testes existentes passaram.
```

**Resultado esperado:** A revisão informa findings verificáveis ou os critérios examinados sem bloqueios encontrados. Testes existentes passando não substituem a revisão.

## Exemplo: um handoff que o Reviewer consegue verificar

Imagine uma correção no formulário de cadastro. A Specification exige que um e-mail inválido mostre uma mensagem,
que o envio seja bloqueado e que um e-mail válido continue funcionando. Use o grafo acima e mantenha Builder e
Reviewer em sessões separadas.

Pedido ao Builder:

Use no Builder após adaptar a Specification ao formulário real. Mantenha o Terminal e o Reviewer no mesmo grafo; a publicação não faz parte deste pedido.

```prompt
Implemente a validação definida na Specification. Preserve o comportamento do caminho válido. Execute os testes
relevantes no Terminal e registre os arquivos alterados, comandos e resultados. Depois envie ao Reviewer o handle
da Specification e o commit ou diff exato para revisão. Informe pendências e pare antes de publicar.
```

**Resultado esperado:** O Builder identifica a entrega e envia o contexto de revisão pela referência canônica, sem afirmar verificações que não executou.

Um handoff útil identifica a entrega em vez de copiar toda a conversa:

> A implementação está no commit indicado nos outputs da Specification. Os testes de e-mail inválido, vazio e válido
> passaram no Terminal Checks. Revise os critérios e os caminhos de falha nesse commit. Registre findings com arquivo,
> cenário e evidência; responda quando terminar. Não altere o código nesta revisão.

Pedido ao Reviewer:

Use no Reviewer quando a entrega referenciada estiver estável. Mantenha a Specification e a Sticky Note alcançáveis e autorize registrar a revisão na nota.

```prompt
Leia o contrato e examine a entrega referenciada. Verifique cada critério, reproduza os cenários relevantes e
acrescente suas conclusões à Sticky Note. Diferencie um defeito demonstrado de uma hipótese. Se encontrar um
bloqueio, explique qual comportamento falha e devolva ao Builder para correção.
```

**Resultado esperado:** Os critérios recebem uma avaliação baseada em evidências. Findings voltam ao Builder; ausência de evidência aparece como limitação, não como aprovação.

O resultado esperado é uma mudança identificável, uma revisão independente e uma decisão sua baseada em evidência.
Se o Builder ainda está alterando a entrega, espere que ele estabilize o resultado ou delimite explicitamente o que
está pronto para revisão. Dois agentes olhando revisões diferentes do código não estão avaliando a mesma entrega.

## Limites que importam

- Um CodingAgent não recebe acesso por proximidade visual; precisa existir um caminho de Connections.
- Referenciar um Node em uma mensagem não concede acesso a ele.
- Ler passivamente a sessão de outro CodingAgent não o aciona e não transfere uma decisão durável para a
  Specification.
- Um Guardrail restringe o par direto ao qual pertence; não é uma política global do Workspace.
- Mensagens coordenam trabalho, mas não devem ser o único lugar de uma decisão durável.
- Providers não oferecem necessariamente os mesmos modelos, permissões, eventos ou operações de sessão.
- Um Trigger entrega um prompt a uma sessão ativa; não amplia permissões nem garante que um efeito externo aconteça
  exatamente uma vez.
- Com `Allow workspace editing`, um CodingAgent pode controlar sessões e remover Nodes alcançáveis dentro do pedido
  autorizado. Isso não permite alterar Guardrails nem ignorar aprovações humanas. Veja os
  [limites da edição do Canvas](./coding-agents-and-canvas.md#allow-workspace-editing).

## Antes de iniciar a sessão

Confirme:

- qual responsabilidade este CodingAgent possui;
- qual resultado observável ele deve produzir;
- quais Nodes precisam estar alcançáveis;
- quais Guardrails devem existir nas Connections diretas;
- se provider, modelo e esforço combinam com o risco da tarefa;
- se você confia na pasta e no conteúdo que o provider carrega dela, e como está **Skip trust prompts**;
- onde decisões, progresso e evidências serão preservados;
- com quem ele deve conversar e em que condição deve parar.

Um CodingAgent não fica poderoso porque recebeu um prompt maior. Ele fica mais útil quando responsabilidade,
contexto, ferramentas, colaboração e limites formam um desenho coerente.

Continue em [Como escolher CodingAgents e definir papéis](./agents-and-roles.md), entenda
[como CodingAgents enxergam e constroem o Canvas](./coding-agents-and-canvas.md) ou consulte a
[matriz de Connections suportadas](./connections.md).
