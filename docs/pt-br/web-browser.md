---
id: web-browser
title: "WebBrowser: desenvolva e teste na frente do agente"
description: Use o WebBrowser compartilhado do Kavor para desenvolver aplicações web, reproduzir bugs, depurar páginas e provar fluxos E2E.
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/pt-br/docs/web-browser
---

# O WebBrowser coloca a aplicação diante de você e do agente

O WebBrowser é uma superfície Chromium viva dentro do Canvas. Um CodingAgent conectado pode observar, interagir,
aguardar, depurar e testar a página que você também está vendo.

![Um CodingAgent conectado ao WebBrowser que mantém a mesma página visível para humano e agente](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)

Veja a [demonstração do WebBrowser no Kavor](https://agentkavor.com/pt-br/videos/web-browser-node) em outra aba para
acompanhar o comportamento visual enquanto lê este guia.

## O browser como ferramenta de desenvolvimento

Para desenvolver uma aplicação web, o CodingAgent precisa mais do que editar arquivos. Ele precisa abrir a aplicação,
interagir com ela, esperar estados reais e investigar o que aconteceu no browser.

Com uma Connection entre CodingAgent e WebBrowser, o agente pode trabalhar com uma superfície ampla de operações
mediadas pelo Kavor:

- **observar:** ler o estado da página, obter um snapshot de acessibilidade e capturar screenshots;
- **interagir:** clicar, preencher campos, inserir texto, pressionar teclas, selecionar opções, marcar controles,
  rolar, arrastar, enviar arquivos e responder a diálogos;
- **sincronizar:** aguardar seletor, texto, URL, carregamento, inatividade de rede ou uma condição específica;
- **depurar:** consultar mensagens do console, requests de rede e corpos de respostas retidos;
- **testar:** reproduzir um bug, executar um fluxo E2E e preservar uma evidência visual do resultado;
- **isolar cenários:** bloquear, continuar ou simular respostas de rede durante um teste controlado;
- **organizar páginas:** abrir, selecionar e fechar abas, acompanhar downloads e lidar com desafios de autenticação.

O objetivo não é esconder o browser atrás de uma automação. É tornar o estado e as ações verificáveis enquanto o agente
trabalha.

## Um loop prático para uma aplicação web

Comece com um WebBrowser e um CodingAgent no mesmo componente. Se a aplicação roda localmente, conecte também o
Terminal que inicia o servidor. Um loop pequeno pode ser:

```text
File / Specification — CodingAgent — WebBrowser
                              │
                           Terminal
```

Peça ao agente para:

1. descobrir o estado atual da página antes de agir;
2. reproduzir o caminho que falha;
3. coletar evidência no console, na rede ou em um screenshot;
4. alterar o código com o escopo definido;
5. aguardar o novo estado e repetir o fluxo;
6. registrar o resultado e os riscos restantes em uma [Sticky Note](./sticky-note.md).

Um prompt inicial pode ser:

Abra a aplicação em um WebBrowser alcançável. Informe o URL e o comportamento esperado; quando houver implementação, defina antes seu escopo na Specification.

```prompt
Abra a aplicação no WebBrowser conectado. Primeiro observe a página e reproduza o fluxo sem alterar código. Depois descreva a causa provável, proponha a menor mudança e valide o caminho completo com evidência visual e de console.
```

**Resultado esperado:** O agente começa pela reprodução e pelas evidências, não por uma alteração presumida. Se faltar autenticação ou intervenção humana, precisa informar essa condição.

## Três exemplos para desenvolver com evidência

### Reproduzir um bug de formulário

Com o servidor no Terminal e a aplicação aberta no WebBrowser, peça:

Use dados de teste em uma aplicação sob seu controle, com o servidor e o WebBrowser preparados. Autorize separadamente qualquer correção de código.

```prompt
Reproduza o envio com um e-mail inválido e depois com um endereço válido. Antes de editar código, registre o estado
dos campos, a mensagem exibida e se houve request. Após a correção autorizada, repita os dois caminhos e teste
também corrigir o endereço sem recarregar a página.
```

**Resultado esperado:** A revisão compara o caminho inválido, o válido e a recuperação, usando estado visível e rede observada em vez de apenas uma mensagem de sucesso.

O resultado esperado combina comportamento visível e requests observados. Um screenshot da mensagem sozinho não
prova que o envio foi bloqueado; a rede ajuda a verificar esse critério.

### Descobrir por que a página ficou vazia

Deixe a página com o problema aberta no WebBrowser alcançável. Cole no CodingAgent sem autorizar alteração de código neste diagnóstico.

```prompt
Observe a página, consulte os erros do console e identifique a requisição relacionada ao conteúdo ausente.
Diferencie falha de rede, resposta inesperada e erro ao renderizar. Registre o URL relevante, o status e a evidência
disponível. Se não conseguir observar o corpo da resposta, informe essa limitação.
```

**Resultado esperado:** O diagnóstico diferencia rede, resposta e renderização com os sinais retidos. Conteúdo descartado ou inacessível é declarado como limitação.

O resultado esperado é uma investigação com sinais discriminantes antes de alterar código. A ausência de conteúdo
não basta para concluir que o backend falhou.

### Validar recuperação de uma falha de rede

Em uma aplicação de teste sob seu controle, você pode pedir um cenário temporário:

Use somente em uma aplicação e ambiente de teste sob seu controle. A Specification precisa identificar a requisição e o comportamento esperado na falha.

```prompt
Simule uma resposta de erro apenas na requisição de carregamento definida na Specification. Verifique a mensagem
de falha e a opção de tentar novamente. Depois remova a regra temporária e confirme que o fluxo normal se recupera.
Preserve os resultados e encerre o teste com as regras de rede limpas.
```

**Resultado esperado:** O teste registra falha e recuperação e remove sua regra temporária. Não deixe a simulação interferindo em outras requisições.

O resultado esperado cobre falha e recuperação, com o cenário isolado. Use endpoints e dados de teste; a simulação
deve ser específica o suficiente para não alterar requisições que não pertencem ao cenário.

## O mesmo browser para o humano

Você também pode usar o WebBrowser como uma página normal dentro do Workspace: abrir uma documentação, assistir a um
vídeo ou deixar uma página de referência aberta enquanto os agents trabalham.

YouTube e outras páginas comuns são usos naturais. Serviços de streaming como Netflix podem exigir autenticação, DRM,
permissões ou condições específicas do sistema; por isso, o Kavor não promete reprodução garantida para um serviço
particular.

## Uma superfície compartilhada, não um browser invisível

O agente e o humano compartilham a mesma página viva. Isso tem consequências boas e importantes:

- você consegue ver as ações e intervir;
- o agente não possui uma janela privada que esconda o que está fazendo;
- abas persistentes e páginas apresentadas pertencem ao perfil próprio do browser do Kavor, compartilhado entre seus
  WebBrowsers;
- extensões, histórico e cookies do seu Chrome externo não são reaproveitados automaticamente;
- o conteúdo da página é tratado como não confiável e não pode redefinir as instruções do agente.

O WebBrowser também não é um serviço de browser remoto nem uma permissão geral para operar o filesystem da máquina.

### Downloads ficam no Web Browser

Um arquivo que uma página baixa é salvo na sua pasta Downloads, sem uma janela para escolher o local. O download
aparece numa barra na parte de baixo do Node, com o nome do arquivo e o progresso: **Cancel** enquanto ele roda, e
**Open** e **Show in folder** quando termina. Um download iniciado por um agente usa a mesma barra. Se o arquivo for um
app ou um script, o Kavor pergunta antes de abri-lo. Um arquivo nunca sobrescreve outro existente; a cópia nova recebe
um número, como `report (1).pdf`.

Para ser perguntado onde cada arquivo deve ser salvo, ative **Ask where to save each file** em **Settings → Web
Browser → Downloads**. A opção vem desativada. Diálogos da página, como `alert` e `confirm`, e o seletor de arquivos
continuam abrindo como janelas comuns do sistema.

### Janelas pop-up abrem ao lado do Node

Uma página que abre uma janela de login ou de pagamento recebe uma janela pop-up ancorada ao Node, e não uma nova aba,
assim a página mantém a ligação com a janela que abriu. Links comuns que abrem uma página nova continuam virando abas.
O pop-up fica acima da janela do Kavor, mas não acima de outros aplicativos. Ele fecha quando o site o fecha, quando
você clica em **Close**, ou quando a aba ou o Node fecha; Esc não o fecha.

A área de endereço do Node mostra **Popup open** com um botão **Show**, que traz o pop-up para a frente, e a aba
mostra uma marca de pop-up. Uma aba com pop-up aberto não hiberna. Um pedido de permissão feito pelo pop-up pergunta
a você ali mesmo, como qualquer outro pedido.

## Limites e cuidados

### Controle o ciclo de vida e o áudio

Nas configurações do Node, **Shutdown** encerra as páginas em execução, enquanto **Start** volta a abrir o Browser.
As abas salvas e os dados de site, como sign-ins, são preservados; formulários não enviados e outro estado apenas
em memória podem ser perdidos. Desligar não é o mesmo que apagar cookies ou excluir o Node.

**Mute browser audio** silencia todas as abas e popups daquele Browser. A escolha de áudio e a intenção explícita de
aberto ou desligado são preservadas; trocar de Workspace ou remontar a interface não deve desfazer essas escolhas.

Uma página ativa pode continuar disponível ao agente fora do Canvas visível. Isso não exige manter todas as páginas
e processos abertos: use Shutdown quando quiser encerrar aquela sessão, em vez de presumir que sair da tela a encerra.

### Site permissions

Quando uma página pede uma permissão, como câmera, microfone, localização, notificações ou um dispositivo, o Kavor
mostra um aviso no Web Browser. Nenhuma permissão é concedida sem você. A única exceção é uma página escrever texto
sanitizado na área de transferência. Todos os outros pedidos perguntam, incluindo câmera, microfone e dispositivos como
USB, HID e portas seriais. Só você pode responder: um CodingAgent não pode responder a um aviso de permissão, mesmo
quando opera a página.

O Kavor guarda sua resposta para cada site, seja ela permitida ou negada, para que o site não seja perguntado de novo.
Um site é uma origem: esquema, host e porta. `localhost:3000` e `localhost:5173` são dois sites diferentes. Quando uma
página incorpora um frame de outro site, o aviso indica os dois sites, e a resposta é guardada para esse par.

Para revisar ou revogar respostas guardadas, abra **Settings → Web Browser** e encontre **Site permissions**. Depois de
remover uma resposta, recarregue a página para ser perguntado novamente. Limpar cookies e dados de sites em **Browser
data** não remove as permissões guardadas; elas são removidas apenas em **Site permissions**.

Um pedido que termina sem a sua resposta não é guardado. Por exemplo, um pedido ainda pendente quando a aba hiberna é
negado, e o site pode perguntar de novo depois. Compartilhamento de tela não está disponível nesta versão, então uma
página não pode compartilhar sua tela no Web Browser.


### Páginas em segundo plano podem hibernar

A hibernação de páginas vem desligada. Para ligá-la, abra **Settings → Web Browser**, ligue
**Hibernate background pages** e escolha o tempo: 1 h, 2 h, 4 h, 8 h ou 24 h. Ao ligar, 2 h já vem selecionado. A
configuração vale para todos os WebBrowsers; não há uma regra por Node.

Uma aba hiberna quando, durante todo o tempo escolhido, não foi a aba visível de um WebBrowser na tela e nenhum
agente a operou. Uma aba que toca áudio, tem um download em andamento ou um diálogo aberto nunca hiberna.

- **O que fica:** o endereço, o título e o ícone da aba, e os cookies e dados de sites do perfil.
- **O que se perde:** o estado da página, como um formulário preenchido ou uma conexão ativa, e as regras de rede
  que um agente instalou nela. O histórico de voltar e avançar não é garantido. Um pedido de permissão ainda sem
  resposta é negado, e essa negação não fica lembrada.

A aba recarrega o endereço quando fica visível ou quando um agente a opera. Na tela, ela mostra o endereço e
**Reloading…** até a página aparecer; enquanto a recarga não pode começar, por exemplo com a janela escondida, mostra
**Reloads when you open it**. Uma operação de agente espera a página carregar e então roda. Se o agente precisava de
regras de rede, ele as instala de novo.

### Primeiro observe, depois aja

Antes de controlar uma página, o agente deve consultar o estado atual. Refs obtidas em um snapshot são temporárias e
podem deixar de existir depois de navegação ou alteração do DOM. Quando isso acontecer, é preciso obter um novo
snapshot em vez de insistir na referência antiga.

### Ações sensíveis continuam humanas

CAPTCHAs, passkeys, permissões do site, certificados e prompts de autenticação podem exigir sua intervenção. O agente
pode detectar ou aguardar essas situações, mas não deve fingir que uma ação humana aconteceu.

### Regras de rede são temporárias

Bloqueios e respostas simuladas valem para o cenário controlado e para a geração de página correspondente. Limpe as
regras ao terminar o teste; elas não são uma configuração permanente da aplicação.

### O perfil aceita certificados de desenvolvimento

Para alcançar servidores locais e ambientes de desenvolvimento, o perfil dedicado aceita certificados
autoassinados, expirados e emitidos por autoridades privadas. Essa escolha também reduz a proteção contra uma rede
hostil que apresente um certificado inválido. Use o perfil com consciência antes de autenticar em serviços sensíveis.

### A página pode continuar viva fora da tela

Ao trocar de Workspace na mesma janela, o Kavor preserva a página apresentada. Um CodingAgent conectado pode continuar
operando esse estado mesmo enquanto outro Workspace está visível. Fechar a aba, excluir o Node ou encerrar a sessão
encerra essa continuidade.

### Frames e páginas podem ser parciais

O snapshot de acessibilidade pode omitir conteúdo de frames cross-origin. Uma resposta de rede pode ter sido descartada
quando o histórico limitado avançou. O agente deve reportar a evidência observada, não inventar o que não conseguiu
inspecionar.

## Connection e Guardrail

O par direto `CodingAgent + WebBrowser` coloca o browser no componente alcançável do agente. O grafo pode incluir uma
Specification, Files, Terminal, Sticky Note e outros CodingAgents por caminhos válidos, mas uma proximidade visual ou
uma menção em mensagem não cria acesso.

O WebBrowser não possui um Guardrail específico próprio hoje. Isso não remove os limites de cada recurso que participa
do mesmo grafo: um File read-only continua read-only, uma sessão de Terminal mantém seus controles e uma Specification
continua obedecendo seu lifecycle.

## Continue

- Consulte a [matriz de Connections](./connections.md) para o contrato de `CodingAgent + WebBrowser`.
- Leia [como CodingAgents enxergam e constroem o Canvas](./coding-agents-and-canvas.md).
- Combine browser, código e evidências em [seu primeiro loop](./first-loop.md).
- Use uma [Specification](./specification.md) para definir o comportamento esperado antes de testar a aplicação.
