---
id: "gh-issue-28"
title: "Um multiplexador de terminal tradicional"
kind: "research-source"
domain: "uncategorized"
tags:
  - "domain/uncategorized"
  - "source/ai"
ai_provider: "Unknown"
source_issue: 28
source_url: "https://github.com/DevComputaria/knowledge-vault/issues/28"
created: "2026-12-31"
status: "captured"
evidence_status: "unverified"
---

# Um multiplexador de terminal tradicional

> [!info] Proveniência
> Captura integral da Issue [#28](https://github.com/DevComputaria/knowledge-vault/issues/28). O conteúdo e as referências ainda não foram verificados.

**Domínio:** [[../../30-mocs/domain-uncategorized|uncategorized]]

## Pesquisa original

O reel de Christian Torres (), publicado em 29 de dezembro de 2026, mostra uma espécie de centro de comando para dezenas de agentes de IA rodando no terminal ao mesmo tempo. Ele teve cerca de 2,6 mil curtidas e 1,3 mil comentários, impulsionado principalmente pela chamada para comentar uma palavra-chave e receber a oferta de instalação.
O que aparece no vídeo

É uma gravação da tela de um MacBook em ambiente escuro, com zoom e navegação sobre um grafo enorme de janelas de terminal conectadas por linhas. Cada nó parece ser um agente ou uma equipe de agentes, e a interface alterna entre a visão geral da frota e o conteúdo de agentes específicos.
| Tempo | Texto sobreposto | Tradução |
| --- | --- | --- |
| 0s a 6s | I built a custom Rust terminal multiplexer so my CLI agents can manage each other | Eu construí um multiplexador de terminal customizado em Rust para meus agentes de CLI gerenciarem uns aos outros |
| 7s a 11s | Real Mission Control: Agent delegation, isolated workspaces, and a built-in review gate | Mission Control de verdade: delegação entre agentes, workspaces isolados e uma etapa de revisão integrada |
| 12s a 16s | 63k+ GitHub contributions in 2026. Comment "AGENT" to get this installed for your team | Mais de 63 mil contribuições no  em 2026. Comente "AGENT" para ter isso instalado para sua equipe |
Nos detalhes da interface dá para ler elementos que vão além de um simples divisor de terminais: Orbit e Tree como modos de visualização, busca por agente, contadores como 137 não roteados e 291 no total, além de uma barra inferior com algo próximo de 285 abas, Command Center, Floor e Mission Control. Também aparecem agentes com papéis como Claude AF, Exbie Design-Lead, Exbie Chat-Composer, Claude Mesh Render e Studio Design Lead Specialist, vários com cronômetro de execução.

Outro detalhe importante é que os logs mencionam mesh inbox, Agent Forum, arquivos de governança, SOP, CLAUDE.md e versões de papéis de agente. Isso sugere que, por trás da interface, existe um protocolo de mensagens entre agentes, com caixa de entrada, fórum, regras de governança e registro de aprovações, e não apenas várias janelas abertas lado a lado.

A ideia por trás da ferramenta

Um multiplexador de terminal tradicional, como o tmux, permite dividir a tela, manter sessões vivas e alternar entre processos. A proposta aqui é adicionar uma camada de orquestração para agentes de CLI, como Claude Code e ferramentas semelhantes, com três promessas centrais.

Delegação entre agentes: um agente líder pode quebrar uma tarefa, distribuir partes para agentes subordinados e acompanhar o retorno sem o humano precisar abrir cada terminal manualmente.
Workspaces isolados: cada agente trabalha em seu próprio espaço, o que reduz conflito de arquivos, branches e contexto quando vários agentes editam o mesmo projeto.
Review gate: antes de concluir ou mesclar, o trabalho passa por uma etapa de revisão, que pode ser feita por outro agente especialista ou pelo humano.

Na prática, é a tentativa de transformar o uso de agentes de codificação em uma estrutura parecida com uma empresa de software: liderança, especialistas, revisores, caixa de mensagens, governança e painel de controle. O vídeo mostra inclusive referências a merge, aprovação de especialista e mensagens aguardando decisão, o que reforça essa metáfora organizacional.

O que o vídeo prova e o que não prova

O reel prova bem a existência de uma interface densa, com navegação por grafo, muitos terminais simultâneos e agentes nomeados por função. Também deixa claro que o autor usa esse ambiente de forma intensa, com sessões longas, mensagens internas e regras próprias de operação.

O que ele não prova é a qualidade do resultado. Não há demonstração de uma tarefa completa do início ao fim, nem dados sobre custo de tokens, taxa de erro, conflitos de merge, consumo de memória, segurança das permissões ou qualidade do código entregue. Um dos frames mostra inclusive o modo de bypass de permissões ativado em um agente Claude, o que levanta uma pergunta óbvia para uso em equipe: quem aprova comandos perigosos quando dezenas de agentes estão rodando em paralelo?

A alegação de mais de 63 mil contribuições no GitHub em 2026 também precisa ser lida com cautela. Contribuição no GitHub não equivale a código útil revisado, porque agentes podem gerar commits, branches, comentários, issues e pull requests em volume altíssimo. O número funciona mais como prova social de intensidade de uso do que como métrica de produtividade real.

Reação nos comentários

A recepção foi dividida. Grande parte dos comentários é de pessoas escrevendo Agent ou pedindo detalhes por DM, e o autor responde prometendo enviar informações. Ao mesmo tempo, uma parcela relevante demonstra ceticismo, chamando a ferramenta de reinvenção do tmux, questionando se aquilo é uso real ou encenação visual, e citando alternativas como Rex, t3 code e Mao.dev.

As perguntas técnicas mais úteis giram em torno de consumo de RAM, persistência entre sistemas operacionais e diferença prática para simplesmente rodar várias conversas do Claude dentro do VS Code. Essas perguntas são o ponto fraco do reel, porque a interface impressiona, mas o diferencial real estaria no protocolo de delegação, no isolamento e na revisão, justamente as partes menos demonstradas.

Leitura final

O conteúdo é menos um lançamento de produto aberto e mais uma peça de geração de leads para instalação consultiva em equipes. Não aparece link público de repositório, preço, documentação, licença ou instruções de instalação no próprio reel. A chamada é comentar AGENT, entrar no funil e receber a oferta por mensagem.

Como conceito, ele aponta para uma direção real do mercado: sair do agente único no terminal e ir para frotas de agentes com hierarquia, mensagens, isolamento e revisão. Como prova, porém, o vídeo ainda é principalmente visual. Para avaliar se há substância, seria preciso ver uma tarefa real sendo delegada, executada em workspaces separados, revisada, mesclada e auditada, com custo e tempo expostos.

Quer que eu monte um comparativo dessa proposta com tmux, Zellij e as alternativas citadas nos comentários?


A comparação fica mais clara quando separamos as camadas: a proposta do reel tenta juntar multiplexador, protocolo de mensagens entre agentes e governança, enquanto as cinco alternativas públicas ocupam posições diferentes nessa pilha.
tmux

Base universal e scriptável para sessões persistentes, sem inteligência nativa sobre agentes.
Zellij

Multiplexador moderno, com layouts, painéis flutuantes e caixa de entrada de status dos agentes.
Rex

Terminal nativo com servidor persistente, acesso remoto e CLI que agentes conseguem dirigir.
T3 Code

Plano de controle multiprovedor organizado por tarefas, threads, diffs e pull requests.
MAO

Canvas visual onde agentes reais são conectados por fios e coordenados por um orquestrador.
Na conversa social sobre essas ferramentas, Rex aparece associado a uso remoto e móvel, enquanto T3 Code é descrito como uma interface especialmente polida para vários agentes.

Capacidades centrais
| Ferramenta | Delegação entre agentes | Isolamento | Revisão |
| --- | --- | --- | --- |
| Proposta do reel | Alta no discurso, com hierarquia, mesh inbox e fórum de agentes | Workspaces isolados alegados, sem detalhe público do mecanismo | Review gate alegado, com aprovações visíveis nos logs |
| tmux | Manual ou por scripts que digitam em painéis e leem a tela | Nenhum isolamento próprio de código | Manual, por script ou pelo fluxo normal de pull request |
| Zellij | Não distribui tarefas, mas mostra quem está trabalhando, esperando ou falhou | Layouts e painéis organizam o trabalho, sem isolar branches por si só | Caixa de entrada destaca aprovações pendentes, sem revisar código |
| Rex | CLI e skill permitem que um agente abra abas, execute comandos e leia resultados | Depende do fluxo adotado, geralmente worktrees criados fora do terminal | Um agente coordenador pode conferir e mesclar, mas isso não é um gate nativo da base |
| T3 Code | Delegação formal para subagente de outro provedor, modelo ou máquina | Worktree próprio por thread quando solicitado | Diffs, aprovações e pull requests fazem parte do fluxo, com revisão delegável |
| MAO | Orquestrador recruta agentes, conecta nós e distribui tarefas | Camadas separadas por worktree do Git | Fluxos repetíveis podem incluir construção, checagem, revisão e aprovação humana |
O tmux cria sessões, janelas e painéis persistentes que sobrevivem a desconexões. Sua automação clássica usa comandos para digitar em um painel, capturar seu conteúdo e esperar sinais, o que permite construir orquestração por cima, mas não entrega semântica de tarefa, papel ou aprovação.

O Zellij avançou justamente na observabilidade: layouts descrevem painéis, abas, comandos e plugins, e a caixa de entrada lista agentes por estado em todas as sessões. Ele sabe que um agente precisa de você, mas não decide qual agente deve fazer o quê.

O Rex fica um nível acima do multiplexador tradicional porque combina aplicativo nativo, servidor e CLI programável. Com uma camada adicional como rex-agent, um orquestrador pode acompanhar Claude Code e Codex lado a lado, com fila e limite de agentes simultâneos.

O T3 Code não tenta ser o terminal principal. Ele roda um servidor perto dos repositórios, inicia os agentes oficiais e entrega clientes desktop, web e móveis. A delegação pode escolher outro provedor ou modelo, um worktree isolado ou uma máquina vinculada.

O MAO é o concorrente conceitual mais próximo do reel. Cada nó é um terminal real em um canvas, os agentes trocam tarefas por conexões e um orquestrador pode iniciar e coordenar os demais. Seus fluxos em Markdown podem passar por resultados como aprovado, mudanças solicitadas, passou ou falhou, com pergunta ao humano antes de enviar.

Operação e adoção
| Ferramenta | Persistência e remoto | Plataformas | Abertura e custo |
| --- | --- | --- | --- |
| Proposta do reel | Desconhecidos publicamente | Demonstração em Mac, sem matriz pública de suporte | Instalação consultiva, sem repositório ou preço público no reel |
| tmux | Sessões destacáveis e retomáveis, fortes em SSH | Ambientes Unix e servidores | Código aberto e gratuito |
| Zellij | Sessões gerenciáveis, com restauração e visão consolidada de status | Foco em terminal desktop | Código aberto e gratuito |
| Rex | Servidor local ou remoto, com clientes que retomam sessões | Aplicativo para Mac e dispositivos móveis da , servidor para outros sistemas | Gratuito, mas de código fechado |
| T3 Code | Servidor local ou em máquina vinculada, acessível por vários clientes | Desktop, web e móvel | Código aberto sob licença MIT e gratuito |
| MAO | Canvas desktop e coordenação de equipes remotas | Mac, Windows e Linux | Código fechado, pagamento único em torno de US$ 20, com preço regional |
A distribuição atual do Rex ainda é assimétrica: o aplicativo principal está no Mac e em iPhone e iPad, enquanto Linux, FreeBSD e Windows recebem principalmente o servidor. Já o T3 Code se apresenta como aplicativo gratuito e aberto para controlar agentes já instalados e assinados pelo usuário. O MAO cobra uma vez, mantém código fechado e oferece período de teste.

Onde cada um ganha

Base para construir o próprio sistema: tmux, porque é simples, onipresente em servidores e fácil de automatizar com shell, worktrees e scripts próprios.
Multiplexador agradável sem virar plataforma: Zellij, porque layouts, painéis flutuantes, plugins e caixa de entrada resolvem a dor de acompanhar muitos agentes sem impor um modelo de orquestração.
Terminal persistente entre máquinas e celular: Rex, porque o servidor mantém sessões vivas e a CLI foi pensada para scripts e agentes dirigirem painéis.
Gestão de tarefas multiprovedor: T3 Code, porque threads, delegação, worktrees, diffs e pull requests já vêm organizados como fluxo de produto.
Canvas visual com fios e orquestrador: MAO, porque ele entrega publicamente grande parte da metáfora visual e operacional mostrada no reel.
Governança extrema de frota: proposta do reel apenas se o protocolo mesh, os papéis, o fórum, as regras de governança e a revisão forem realmente superiores e demonstráveis em escala.

Veredito sobre a crítica dos comentários

Dizer que  apenas reinventou o tmux é parcialmente injusto. Painéis e abas são commodity, mas identidade de agente, caixa de mensagens, fórum, governança, delegação hierárquica e review gate pertencem a outra camada.

Ao mesmo tempo, a crítica acerta no ônus da prova. MAO já mostra canvas, orquestrador, worktrees e fluxos de revisão. T3 Code já mostra delegação multiprovedor e isolamento. Rex já mostra terminal programável e persistência remota. Zellij já mostra status consolidado dos agentes. Portanto, o diferencial do reel não pode ser só a imagem de centenas de terminais conectados.

Para superar esse conjunto, a proposta precisaria demonstrar uma tarefa completa com delegação, isolamento, revisão, merge, custo de tokens, recuperação de falha, limites de permissão e trilha de auditoria. Sem isso, ela parece uma camada privada e muito personalizada sobre ideias que o mercado já está empacotando de forma pública.

Quer que eu monte agora uma arquitetura equivalente usando apenas ferramentas públicas, com coordenador, worktrees e review gate?

## Referências informadas

Nenhuma referência informada.

## Captura bruta da Issue

<details>
<summary>Exibir corpo original</summary>

O reel de Christian Torres (), publicado em 29 de dezembro de 2026, mostra uma espécie de centro de comando para dezenas de agentes de IA rodando no terminal ao mesmo tempo. Ele teve cerca de 2,6 mil curtidas e 1,3 mil comentários, impulsionado principalmente pela chamada para comentar uma palavra-chave e receber a oferta de instalação.
O que aparece no vídeo

É uma gravação da tela de um MacBook em ambiente escuro, com zoom e navegação sobre um grafo enorme de janelas de terminal conectadas por linhas. Cada nó parece ser um agente ou uma equipe de agentes, e a interface alterna entre a visão geral da frota e o conteúdo de agentes específicos.
| Tempo | Texto sobreposto | Tradução |
| --- | --- | --- |
| 0s a 6s | I built a custom Rust terminal multiplexer so my CLI agents can manage each other | Eu construí um multiplexador de terminal customizado em Rust para meus agentes de CLI gerenciarem uns aos outros |
| 7s a 11s | Real Mission Control: Agent delegation, isolated workspaces, and a built-in review gate | Mission Control de verdade: delegação entre agentes, workspaces isolados e uma etapa de revisão integrada |
| 12s a 16s | 63k+ GitHub contributions in 2026. Comment "AGENT" to get this installed for your team | Mais de 63 mil contribuições no  em 2026. Comente "AGENT" para ter isso instalado para sua equipe |
Nos detalhes da interface dá para ler elementos que vão além de um simples divisor de terminais: Orbit e Tree como modos de visualização, busca por agente, contadores como 137 não roteados e 291 no total, além de uma barra inferior com algo próximo de 285 abas, Command Center, Floor e Mission Control. Também aparecem agentes com papéis como Claude AF, Exbie Design-Lead, Exbie Chat-Composer, Claude Mesh Render e Studio Design Lead Specialist, vários com cronômetro de execução.

Outro detalhe importante é que os logs mencionam mesh inbox, Agent Forum, arquivos de governança, SOP, CLAUDE.md e versões de papéis de agente. Isso sugere que, por trás da interface, existe um protocolo de mensagens entre agentes, com caixa de entrada, fórum, regras de governança e registro de aprovações, e não apenas várias janelas abertas lado a lado.

A ideia por trás da ferramenta

Um multiplexador de terminal tradicional, como o tmux, permite dividir a tela, manter sessões vivas e alternar entre processos. A proposta aqui é adicionar uma camada de orquestração para agentes de CLI, como Claude Code e ferramentas semelhantes, com três promessas centrais.

Delegação entre agentes: um agente líder pode quebrar uma tarefa, distribuir partes para agentes subordinados e acompanhar o retorno sem o humano precisar abrir cada terminal manualmente.
Workspaces isolados: cada agente trabalha em seu próprio espaço, o que reduz conflito de arquivos, branches e contexto quando vários agentes editam o mesmo projeto.
Review gate: antes de concluir ou mesclar, o trabalho passa por uma etapa de revisão, que pode ser feita por outro agente especialista ou pelo humano.

Na prática, é a tentativa de transformar o uso de agentes de codificação em uma estrutura parecida com uma empresa de software: liderança, especialistas, revisores, caixa de mensagens, governança e painel de controle. O vídeo mostra inclusive referências a merge, aprovação de especialista e mensagens aguardando decisão, o que reforça essa metáfora organizacional.

O que o vídeo prova e o que não prova

O reel prova bem a existência de uma interface densa, com navegação por grafo, muitos terminais simultâneos e agentes nomeados por função. Também deixa claro que o autor usa esse ambiente de forma intensa, com sessões longas, mensagens internas e regras próprias de operação.

O que ele não prova é a qualidade do resultado. Não há demonstração de uma tarefa completa do início ao fim, nem dados sobre custo de tokens, taxa de erro, conflitos de merge, consumo de memória, segurança das permissões ou qualidade do código entregue. Um dos frames mostra inclusive o modo de bypass de permissões ativado em um agente Claude, o que levanta uma pergunta óbvia para uso em equipe: quem aprova comandos perigosos quando dezenas de agentes estão rodando em paralelo?

A alegação de mais de 63 mil contribuições no GitHub em 2026 também precisa ser lida com cautela. Contribuição no GitHub não equivale a código útil revisado, porque agentes podem gerar commits, branches, comentários, issues e pull requests em volume altíssimo. O número funciona mais como prova social de intensidade de uso do que como métrica de produtividade real.

Reação nos comentários

A recepção foi dividida. Grande parte dos comentários é de pessoas escrevendo Agent ou pedindo detalhes por DM, e o autor responde prometendo enviar informações. Ao mesmo tempo, uma parcela relevante demonstra ceticismo, chamando a ferramenta de reinvenção do tmux, questionando se aquilo é uso real ou encenação visual, e citando alternativas como Rex, t3 code e Mao.dev.

As perguntas técnicas mais úteis giram em torno de consumo de RAM, persistência entre sistemas operacionais e diferença prática para simplesmente rodar várias conversas do Claude dentro do VS Code. Essas perguntas são o ponto fraco do reel, porque a interface impressiona, mas o diferencial real estaria no protocolo de delegação, no isolamento e na revisão, justamente as partes menos demonstradas.

Leitura final

O conteúdo é menos um lançamento de produto aberto e mais uma peça de geração de leads para instalação consultiva em equipes. Não aparece link público de repositório, preço, documentação, licença ou instruções de instalação no próprio reel. A chamada é comentar AGENT, entrar no funil e receber a oferta por mensagem.

Como conceito, ele aponta para uma direção real do mercado: sair do agente único no terminal e ir para frotas de agentes com hierarquia, mensagens, isolamento e revisão. Como prova, porém, o vídeo ainda é principalmente visual. Para avaliar se há substância, seria preciso ver uma tarefa real sendo delegada, executada em workspaces separados, revisada, mesclada e auditada, com custo e tempo expostos.

Quer que eu monte um comparativo dessa proposta com tmux, Zellij e as alternativas citadas nos comentários?


A comparação fica mais clara quando separamos as camadas: a proposta do reel tenta juntar multiplexador, protocolo de mensagens entre agentes e governança, enquanto as cinco alternativas públicas ocupam posições diferentes nessa pilha.
tmux

Base universal e scriptável para sessões persistentes, sem inteligência nativa sobre agentes.
Zellij

Multiplexador moderno, com layouts, painéis flutuantes e caixa de entrada de status dos agentes.
Rex

Terminal nativo com servidor persistente, acesso remoto e CLI que agentes conseguem dirigir.
T3 Code

Plano de controle multiprovedor organizado por tarefas, threads, diffs e pull requests.
MAO

Canvas visual onde agentes reais são conectados por fios e coordenados por um orquestrador.
Na conversa social sobre essas ferramentas, Rex aparece associado a uso remoto e móvel, enquanto T3 Code é descrito como uma interface especialmente polida para vários agentes.

Capacidades centrais
| Ferramenta | Delegação entre agentes | Isolamento | Revisão |
| --- | --- | --- | --- |
| Proposta do reel | Alta no discurso, com hierarquia, mesh inbox e fórum de agentes | Workspaces isolados alegados, sem detalhe público do mecanismo | Review gate alegado, com aprovações visíveis nos logs |
| tmux | Manual ou por scripts que digitam em painéis e leem a tela | Nenhum isolamento próprio de código | Manual, por script ou pelo fluxo normal de pull request |
| Zellij | Não distribui tarefas, mas mostra quem está trabalhando, esperando ou falhou | Layouts e painéis organizam o trabalho, sem isolar branches por si só | Caixa de entrada destaca aprovações pendentes, sem revisar código |
| Rex | CLI e skill permitem que um agente abra abas, execute comandos e leia resultados | Depende do fluxo adotado, geralmente worktrees criados fora do terminal | Um agente coordenador pode conferir e mesclar, mas isso não é um gate nativo da base |
| T3 Code | Delegação formal para subagente de outro provedor, modelo ou máquina | Worktree próprio por thread quando solicitado | Diffs, aprovações e pull requests fazem parte do fluxo, com revisão delegável |
| MAO | Orquestrador recruta agentes, conecta nós e distribui tarefas | Camadas separadas por worktree do Git | Fluxos repetíveis podem incluir construção, checagem, revisão e aprovação humana |
O tmux cria sessões, janelas e painéis persistentes que sobrevivem a desconexões. Sua automação clássica usa comandos para digitar em um painel, capturar seu conteúdo e esperar sinais, o que permite construir orquestração por cima, mas não entrega semântica de tarefa, papel ou aprovação.

O Zellij avançou justamente na observabilidade: layouts descrevem painéis, abas, comandos e plugins, e a caixa de entrada lista agentes por estado em todas as sessões. Ele sabe que um agente precisa de você, mas não decide qual agente deve fazer o quê.

O Rex fica um nível acima do multiplexador tradicional porque combina aplicativo nativo, servidor e CLI programável. Com uma camada adicional como rex-agent, um orquestrador pode acompanhar Claude Code e Codex lado a lado, com fila e limite de agentes simultâneos.

O T3 Code não tenta ser o terminal principal. Ele roda um servidor perto dos repositórios, inicia os agentes oficiais e entrega clientes desktop, web e móveis. A delegação pode escolher outro provedor ou modelo, um worktree isolado ou uma máquina vinculada.

O MAO é o concorrente conceitual mais próximo do reel. Cada nó é um terminal real em um canvas, os agentes trocam tarefas por conexões e um orquestrador pode iniciar e coordenar os demais. Seus fluxos em Markdown podem passar por resultados como aprovado, mudanças solicitadas, passou ou falhou, com pergunta ao humano antes de enviar.

Operação e adoção
| Ferramenta | Persistência e remoto | Plataformas | Abertura e custo |
| --- | --- | --- | --- |
| Proposta do reel | Desconhecidos publicamente | Demonstração em Mac, sem matriz pública de suporte | Instalação consultiva, sem repositório ou preço público no reel |
| tmux | Sessões destacáveis e retomáveis, fortes em SSH | Ambientes Unix e servidores | Código aberto e gratuito |
| Zellij | Sessões gerenciáveis, com restauração e visão consolidada de status | Foco em terminal desktop | Código aberto e gratuito |
| Rex | Servidor local ou remoto, com clientes que retomam sessões | Aplicativo para Mac e dispositivos móveis da , servidor para outros sistemas | Gratuito, mas de código fechado |
| T3 Code | Servidor local ou em máquina vinculada, acessível por vários clientes | Desktop, web e móvel | Código aberto sob licença MIT e gratuito |
| MAO | Canvas desktop e coordenação de equipes remotas | Mac, Windows e Linux | Código fechado, pagamento único em torno de US$ 20, com preço regional |
A distribuição atual do Rex ainda é assimétrica: o aplicativo principal está no Mac e em iPhone e iPad, enquanto Linux, FreeBSD e Windows recebem principalmente o servidor. Já o T3 Code se apresenta como aplicativo gratuito e aberto para controlar agentes já instalados e assinados pelo usuário. O MAO cobra uma vez, mantém código fechado e oferece período de teste.

Onde cada um ganha

Base para construir o próprio sistema: tmux, porque é simples, onipresente em servidores e fácil de automatizar com shell, worktrees e scripts próprios.
Multiplexador agradável sem virar plataforma: Zellij, porque layouts, painéis flutuantes, plugins e caixa de entrada resolvem a dor de acompanhar muitos agentes sem impor um modelo de orquestração.
Terminal persistente entre máquinas e celular: Rex, porque o servidor mantém sessões vivas e a CLI foi pensada para scripts e agentes dirigirem painéis.
Gestão de tarefas multiprovedor: T3 Code, porque threads, delegação, worktrees, diffs e pull requests já vêm organizados como fluxo de produto.
Canvas visual com fios e orquestrador: MAO, porque ele entrega publicamente grande parte da metáfora visual e operacional mostrada no reel.
Governança extrema de frota: proposta do reel apenas se o protocolo mesh, os papéis, o fórum, as regras de governança e a revisão forem realmente superiores e demonstráveis em escala.

Veredito sobre a crítica dos comentários

Dizer que  apenas reinventou o tmux é parcialmente injusto. Painéis e abas são commodity, mas identidade de agente, caixa de mensagens, fórum, governança, delegação hierárquica e review gate pertencem a outra camada.

Ao mesmo tempo, a crítica acerta no ônus da prova. MAO já mostra canvas, orquestrador, worktrees e fluxos de revisão. T3 Code já mostra delegação multiprovedor e isolamento. Rex já mostra terminal programável e persistência remota. Zellij já mostra status consolidado dos agentes. Portanto, o diferencial do reel não pode ser só a imagem de centenas de terminais conectados.

Para superar esse conjunto, a proposta precisaria demonstrar uma tarefa completa com delegação, isolamento, revisão, merge, custo de tokens, recuperação de falha, limites de permissão e trilha de auditoria. Sem isso, ela parece uma camada privada e muito personalizada sobre ideias que o mercado já está empacotando de forma pública.

Quer que eu monte agora uma arquitetura equivalente usando apenas ferramentas públicas, com coordenador, worktrees e review gate?

</details>
