---
id: settings
title: "Settings no Kavor: categorias, escopo e retenção de dados"
description: Encontre cada configuração do Kavor, saiba se ela vale para o Workspace ou para todo o Kavor e controle quanto tempo os dados ficam guardados.
kind: guide
lastReviewedAt: 2026-12-06
canonicalUrl: https://agentkavor.com/pt-br/docs/settings
---

# Settings no Kavor: categorias, escopo e retenção de dados

Settings reúne as preferências do Kavor numa janela só. A coluna da esquerda separa o que vale para o Workspace aberto
do que vale para todo o Kavor, e a página **Storage & retention** mostra quanto espaço cada tipo de dado ocupa e por
quanto tempo ele fica guardado.

## Abrir Settings

Clique no botão **Settings** no cabeçalho do Workspace. A janela abre sobre o app e fecha com **×**, **Esc** ou um
clique fora dela.

Na primeira vez, ela abre em **Details & roots**. Depois, reabre na última categoria que você usou.

Quando há uma atualização pronta, a categoria **System** mostra um ponto ciano, e o botão do cabeçalho continua com o
indicador de atualização.

## O que vale para o Workspace e o que vale para todo o Kavor

A coluna da esquerda tem dois grupos:

- **WORKSPACE**, com o nome do Workspace aberto logo abaixo. As configurações daqui valem só para esse Workspace.
- **KAVOR**. As configurações daqui valem para todos os Workspaces.

O subtítulo de cada página repete o escopo: "Applies to" seguido do nome do Workspace em Details & roots e "Applies to all
Workspaces" nas páginas do grupo Kavor.

Quando uma configuração tem escopo diferente da página onde está, ela traz o selo **This Workspace** ao lado do nome.
Hoje isso acontece só com **Workspace effects**, em Appearance & performance: os efeitos ficam guardados por Workspace,
embora a página valha para todo o Kavor.

## Categorias

| Categoria | Grupo | O que reúne |
| --- | --- | --- |
| **Details & roots** | Workspace | **Workspace details** (nome exibido no cabeçalho e no seletor de Workspaces, e a pasta raiz do Workspace), **Documentation roots** e **Diagrams folder**. |
| **Appearance & performance** | Kavor | O **Performance profile**, que limita os efeitos opcionais em todo o Kavor, e os **Workspace effects**, guardados por Workspace. **Reduced**, e **Auto** quando a renderização é limitada, também mantém 2.000 linhas de histórico nos Terminals novos e não mostra imagens dentro dos terminais. |
| **Agents** | Kavor | A hibernação de CodingAgents ociosos. |
| **Web Browser** | Kavor | **Browser data**, para limpar histórico, arquivos em cache, cookies e dados de sites do perfil compartilhado dos Web Browsers, **Site permissions** (a lista de respostas guardadas, revisada e revogada ali), e a hibernação de páginas em segundo plano. |
| **Storage & retention** | Kavor | Os limites de retenção de cada tipo de dado e a limpeza manual. Veja [Storage & retention](#storage-retention). |
| **Privacy** | Kavor | A prévia da última resposta do agente nas notificações do sistema e o envio de análises anônimas de uso e desempenho. |
| **System** | Kavor | **Background operation**, **Software update** (incluindo **Include unstable releases**) e as informações do build. |

Mudar uma configuração de lugar não mudou o comportamento dela: cada uma continua salva e aplicada como antes.

Para as roots e a pasta de Diagrams, veja [Specification](./specification.md#organize-specifications-e-diagrams-com-documentation-roots)
e [Diagrams](./diagrams.md). As contas de provedor ficam no grupo **Accounts** do cabeçalho, não em Settings; veja
[CodingAgent Accounts](./coding-agent-accounts.md).

## Storage & retention

O Kavor limita, por padrão, quanto dado guarda. Sem essa limpeza, mensagens antigas, backups de migração e caches
crescem sem parar. A retenção já vem ligada num perfil novo, e você pode mudar cada limite nesta página.

### O que cada linha controla

| Linha | Padrão | Opções |
| --- | --- | --- |
| **Messages between CodingAgents** (com os destinatários de cada mensagem) | 180 dias | 30, 90, 180 ou 365 dias, ou Forever |
| **Channel messages** | 180 dias | 30, 90, 180 ou 365 dias, ou Forever |
| **Migration backups** | Os 3 mais recentes | Last 1, Last 3 ou Last 5 |
| **Web Browser cache** (cache HTTP e de código do perfil compartilhado) | 1 GB | 256 MB, 512 MB, 1 GB ou 2 GB |
| **Kavor Code Cache and GPU caches** | 512 MB no total | 256 MB, 512 MB ou 1 GB |
| **Terminal recovery and history of deleted Nodes** | Removidos na próxima limpeza | Sem opção |
| **Crash reports** | 30 dias | 7, 30 ou 90 dias |

Como cada limite funciona:

- **A idade de uma mensagem conta a partir da criação dela.** Uma mensagem entre CodingAgents mais velha que o limite é
  apagada com seus destinatários.
- **Channel messages** incluem os registros de processamento dos Channels e a transcrição do Agent. Uma mensagem
  removida sai com o pedido ao Agent, a resposta do Agent e os registros de anexos. A expiração de anexos do WhatsApp
  em sete dias continua igual.
- **Migration backups** são as cópias `kavor.before-schema-v*` que o Kavor cria antes de migrar o banco. Ficam as mais
  recentes, dentro do limite. Outros arquivos `kavor.before-*`, como cópias que você fez à mão, nunca são tocados.
- **Um cache acima do limite é esvaziado por inteiro**, porque não dá para remover só as entradas mais antigas.
- **O Kavor Code Cache e os caches de GPU** ficam abertos enquanto o Kavor roda. Quando passam do limite, são esvaziados
  na próxima vez que o Kavor inicia. O tamanho deles cai depois desse reinício, e a linha não mostra espaço liberado
  pela limpeza.
- **O que restou de um Terminal apagado**, a recuperação e o histórico, sai na próxima limpeza.

O espaço liberado dentro do banco do Kavor é reaproveitado pelo próprio banco. Por isso, a página informa o que foi
apagado, e o arquivo do banco não diminui de tamanho.

### Nunca é apagado

- uma mensagem com entrega retida, na fila ou ainda não entregue;
- uma conversa de Channel não concluída, como uma pergunta pendente;
- uma mensagem citada no histórico de respostas de uma entrega não concluída, ou numa troca de provedor em andamento,
  até que isso termine;
- cookies e dados de sites do Web Browser;
- a recuperação e o histórico de um Terminal que ainda existe;
- o backup que o Kavor está restaurando ou do qual está migrando.

O rodapé da página resume essa lista.

### Quando uma mensagem antiga já foi removida

Uma mensagem mais nova pode responder a outra que a retenção já apagou. A mensagem mais nova continua lá; no histórico
de respostas, o lugar da antiga mostra **Earlier message removed by retention**. A leitura da sessão ou da mensagem
continua funcionando.

Responder diretamente a uma mensagem removida falha com um erro dizendo que a mensagem não existe mais, e nada é
enviado. Isso vale para mensagens entre CodingAgents e para Channel messages.

### Quando a limpeza roda

A primeira limpeza roda 10 minutos depois que o Kavor inicia, e as seguintes a cada 24 horas. Ela roda em segundo
plano, sem travar a interface nem atrasar a entrega de mensagens.

Um limite alterado vale a partir da próxima limpeza. Até lá, a linha mostra **Applies at the next cleanup**. Mudar um
limite não pede confirmação, porque nada é apagado nesse momento.

### Limpar agora

1. Abra **Settings → Storage & retention**.
2. Clique em **Clean up now**.

Enquanto a limpeza roda, o botão fica desativado e mostra **Cleaning up…**. Quando ela termina, o topo da página mostra
algo como "Last cleanup: today 09:12 · freed 412 MB". Na tabela, o tamanho de cada linha é atualizado e, abaixo dele,
aparece quanto aquela linha liberou, como "−120 MB last cleanup".

Antes da primeira limpeza, o topo mostra **No cleanup yet**. Um tamanho que ainda está sendo medido aparece como "—",
e um tamanho que não pode ser lido aparece como **Unavailable**.

### Se a limpeza falhar

O topo mostra **Last cleanup failed** com o motivo. Os dados ficam como estavam: a limpeza nunca apaga só uma parte de
uma mensagem e dos seus destinatários. A falha em uma linha não impede a limpeza das outras.

## Limites

- A retenção não apaga as transcrições nativas dos CLIs de provedor, como as do Claude Code ou do Codex.
- Cookies e dados de sites só saem quando você usa **Browser data**, em **Web Browser**.
- O arquivo do banco do Kavor não encolhe depois de uma limpeza; o espaço é reaproveitado por dentro.
