# 19. Inteligência Artificial: chaves, agentes e o Nitzap Bot

A Inteligência Artificial do Nitzap trabalha dentro da conversa. O **Nitzap Bot** resume o atendimento, sugere respostas, lê anexos e responde perguntas do vendedor. O **Copiloto** sugere a resposta a cada mensagem do cliente, e o **piloto automático** pode responder sozinho. O administrador configura tudo uma vez em **Nitzap Config**, usando a conta de IA da própria empresa (Anthropic, OpenAI, Google Gemini e outras). Este guia passa por cada aba da configuração e mostra o resultado numa conversa.

**Como ler as imagens:** os círculos vermelhos numerados apontam para a parte da tela que está sendo explicada. O número no círculo é o mesmo da coluna **Nº** da tabela logo abaixo da imagem.

<!-- sumario:inicio -->
**Neste artigo:**

- [Como as peças se encaixam](#nitzap/inteligencia-artificial/como-as-pecas-se-encaixam)
- [Chaves](#nitzap/inteligencia-artificial/chaves)
- [Transcrição](#nitzap/inteligencia-artificial/transcricao)
- [Agentes](#nitzap/inteligencia-artificial/agentes)
- [Instruções](#nitzap/inteligencia-artificial/instrucoes)
- [Agentes por função](#nitzap/inteligencia-artificial/agentes-por-funcao)
- [Conectores](#nitzap/inteligencia-artificial/conectores)
- [Na conversa: o Nitzap Bot](#nitzap/inteligencia-artificial/na-conversa-o-nitzap-bot)
- [Copiloto e piloto automático](#nitzap/inteligencia-artificial/copiloto-e-piloto-automatico)
- [MCPs na conversa](#nitzap/inteligencia-artificial/mcps-na-conversa)
- [Problemas comuns](#nitzap/inteligencia-artificial/problemas-comuns)

<!-- sumario:fim -->

## Como as peças se encaixam

1. **Chave:** a chave de API da conta de IA da empresa. Todo uso da IA consome a cota dessa conta, cobrada pelo provedor.
2. **Agente:** um assistente com chave, modelo, instruções e as ações que ele pode fazer. Dá para ter vários, por exemplo um para o Chat e outro para o Copiloto.
3. **Agentes por função:** diz qual agente cuida de cada uso da IA (**Escrita**, **Copiloto e piloto automático** e **Chat**), para a empresa toda ou para uma função do Salesforce.
4. **Na conversa:** o vendedor usa o robô que fica ao lado do nome do contato.

**Instruções** e **Conectores** são opcionais: ensinam o agente sobre os assuntos da empresa e ligam a IA a outros sistemas.

O mínimo para começar é: cadastrar uma chave, criar um agente com essa chave e escolher o agente em **Agentes por função** > **Empresa (padrão)**.

## Chaves

Tudo fica em **Nitzap Config** > **Configuração** > **Inteligência Artificial**. Só administradores acessam essa tela. A primeira aba é a das chaves.

![Aba Chaves da Inteligência Artificial](images/ia-chaves.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Configuração:** aba do Nitzap Config. |
| 2 | **Inteligência Artificial:** onde fica toda a configuração de IA. |
| 3 | **Chaves:** as chaves de IA da empresa. |
| 4 | **Nova chave:** abre o cadastro de uma chave. |
| 5 | O nome da chave, com o provedor e o modelo padrão ao lado. |
| 6 | **Chave:** só aparecem os quatro últimos caracteres. A chave inteira fica criptografada no servidor do Nitzap e não volta para o Salesforce. |
| 7 | **Situação:** **Ativa** ou inativa. |
| 8 | **Editar** e **Excluir** a chave. Os botões aparecem ao passar o mouse na linha. |

### Cadastrar uma chave

Primeiro, crie a chave no site do provedor, na conta da empresa (por exemplo, no console da Anthropic, na plataforma da OpenAI ou no Google AI Studio). Depois, clique em **Nova chave**.

![Cadastro de uma chave de IA](images/ia-chave-nova.png)

| Nº | Campo | O que fazer |
| :---: | --- | --- |
| 1 | **Nome** | Um nome para reconhecer a chave. Ex.: **Claude da empresa**. |
| 2 | **Provedor** | **Anthropic**, **OpenAI**, **Google Gemini**, **xAI (Grok)**, **DeepSeek**, **Mistral**, **Groq**, **OpenRouter** ou **ElevenLabs**. A ElevenLabs serve só para transcrever áudios. |
| 3 | **Chave de API** | Cole a chave criada no site do provedor. |
| 4 | **Validar** | Confere a chave com o provedor e traz a lista de modelos da conta. Aparece nos provedores que listam modelos. |
| 5 | **Modelo padrão** | O modelo que os agentes usam quando não escolhem outro. **Padrão do provedor** deixa a escolha com o Nitzap. Alguns provedores exigem um modelo. |
| 6 | **Ativa** | Desligada, a chave deixa de ser usada sem precisar apagar. |
| 7 | **Salvar** | Grava a chave. |

Se a empresa usava o token do Gemini da tela antiga de IA, cadastre-o aqui como uma chave nova: a escrita e os resumos passaram a usar as chaves desta aba.

## Transcrição

Aqui se escolhe qual chave transforma os áudios em texto e se a transcrição é automática.

![Aba Transcrição](images/ia-transcricao-config.png)

| Nº | Campo | O que fazer |
| :---: | --- | --- |
| 1 | **Transcrição** | A aba de transcrição de áudio. |
| 2 | **Chave usada para transcrever** | Só aparecem as chaves que transcrevem (Google Gemini, OpenAI e ElevenLabs). **Padrão** usa a configuração antiga ou a primeira chave que transcreve. A troca salva na hora. |
| 3 | **Forçar transcrição automática para todos os usuários** | Liga a transcrição automática para todos e trava a opção individual. Recarregue as páginas abertas para aplicar. |
| 4 | **Transcrever todos os áudios automaticamente no servidor** | Todo áudio novo de conversa individual é transcrito assim que chega, mesmo que ninguém abra a conversa. Assim a busca e a IA encontram o que foi falado. |
| 5 | **Transcrever também os áudios de grupos** | Inclui os grupos. Só liga com a opção 4 ligada. Grupos movimentados aumentam bastante o consumo. |
| 6 | **Salvar Configurações** | Grava as opções 3, 4 e 5. Sem salvar, elas não valem. |

A chave da transcrição (nº 2) salva sozinha; as outras opções, só com o botão nº 6. Cada áudio transcrito consome a cota do provedor; as opções 4 e 5 são as que mais gastam, porque transcrevem tudo, inclusive o que ninguém vai ouvir. O uso da transcrição na conversa está em [Transcrição de áudio](#nitzap/omni/transcricao-de-audio), no guia do Omni.

## Agentes

O agente é quem responde: ele junta a chave, o modelo, as instruções e o que pode fazer. Crie quantos precisar.

![Aba Agentes](images/ia-agentes.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Agentes:** a lista de agentes da empresa. |
| 2 | **Novo agente:** abre o cadastro de um agente. |
| 3 | O nome do agente. |
| 4 | **Usado em:** onde o agente está ligado (ex.: **Empresa · Chat**). **Sem uso** quer dizer que ele ainda não foi escolhido em [Agentes por função](#nitzap/inteligencia-artificial/agentes-por-funcao). |
| 5 | **Chave e modelo:** a chave, o modelo e quantos conectores o agente usa. |
| 6 | **Editar** e **Excluir** o agente. Os botões aparecem ao passar o mouse na linha. |

### Cadastro do agente

![Cadastro do agente](images/ia-agente-cadastro.png)

| Nº | Campo | O que fazer |
| :---: | --- | --- |
| 1 | **Nome** | Ex.: **Atendente**, **Copiloto de vendas**. |
| 2 | **Descrição** | Opcional: para que serve o agente. |
| 3 | **Chave** | Qual chave o agente usa. **Padrão (primeira chave ativa)** usa a primeira chave ativa da aba Chaves. |
| 4 | **Modelo** | O modelo dessa chave. **Padrão da chave** usa o modelo padrão cadastrado na chave. |
| 5 | **Instruções gerais** | O que vale em toda conversa: tom, idioma, o que evitar, como se apresentar. Assuntos específicos ficam melhor na [biblioteca de instruções](#nitzap/inteligencia-artificial/instrucoes). |
| 6 | **Instruções da biblioteca** | Liga instruções e pastas da biblioteca ao agente (veja abaixo). |
| 7 | **Ferramentas do Nitzap** | O que o agente pode fazer no WhatsApp (veja abaixo). |
| 8 | **Salvar** | Grava o agente. |

**Instruções da biblioteca:** com **Adicionar instrução**, escolha uma instrução ou uma pasta inteira e diga quando o agente usa o texto.

![Instruções ligadas ao agente](images/ia-agente-instrucao.png)

| Nº | O que é |
| :---: | --- |
| 1 | A instrução ligada, com a pasta onde ela está. |
| 2 | **Quando precisar:** a IA vê só o assunto e lê o texto quando a conversa toca nele. **Sempre:** o texto vai em toda conversa. Prefira **Quando precisar**: o agente fica mais rápido e gasta menos. |
| 3 | Tira a instrução do agente. Ela continua na biblioteca. |
| 4 | **Adicionar instrução:** escolhe outra instrução ou pasta. Uma pasta traz tudo o que está dentro dela, inclusive o que for criado depois. |

**Ferramentas do Nitzap:** as ações que o agente pode fazer no WhatsApp, em três grupos: **Consultar conversas**, **Enviar ao cliente** e **Mexer nas mensagens**.

![Ferramentas do Nitzap no cadastro do agente](images/ia-agente-ferramentas.png)

| Nº | O que é |
| :---: | --- |
| 1 | Um grupo de ferramentas. Clique para abrir. À direita, quantas estão ligadas. |
| 2 | **Só consulta:** a ferramenta só lê, não muda nada. Ex.: ler o histórico, ler anexo (imagem, PDF e áudio), buscar conversas. |
| 3 | **Permitir:** roda direto. **Aprovar:** no Chat, a IA mostra o que vai fazer e espera o vendedor aprovar. |
| 4 | Liga ou desliga a ferramenta para este agente. |
| 5 | **Destrutiva:** manda algo ao cliente ou apaga. Ex.: enviar mensagem, enviar anexo, enviar modelo do WhatsApp, agendar, encaminhar. |
| 6 | As destrutivas já vêm em **Aprovar**. Deixe assim, a menos que queira que a IA mande sem perguntar. |
| 7 | **Mexer nas mensagens:** reagir, marcar como lida ou arquivar (**Altera a conversa**), editar e apagar mensagem (**Destrutiva**). |

No piloto automático ninguém aprova: **Enviar mensagem** roda direto, e as outras ferramentas em **Aprovar** ficam de fora. O Copiloto só lê a conversa.

**Conectores MCP do agente:** o agente pode consultar outros sistemas da empresa pelos conectores cadastrados na aba [Conectores](#nitzap/inteligencia-artificial/conectores).

![Conectores MCP no cadastro do agente](images/ia-agente-conectores.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Conectores MCP:** os conectores que o agente usa. Tudo roda com a conta da empresa. |
| 2 | Um conector, com quantas ferramentas dele estão ativas. Clique para abrir. |
| 3 | **Buscar ferramenta:** filtra a lista, útil em conectores com muitas ferramentas. |
| 4 | Liga ou desliga cada ferramenta do conector para este agente. |
| 5 | **Pode alterar dados:** a ferramenta grava no outro sistema. **Só consulta:** só lê. |
| 6 | **todas · inclui as futuras:** todas as ferramentas ligadas, inclusive as que o servidor adicionar depois. |
| 7 | Tira o conector do agente. |
| 8 | **Adicionar conector:** escolhe outro conector da empresa. |

## Instruções

A biblioteca guarda o que os agentes precisam saber sobre a empresa: regras de boleto, prazos de entrega, política de troca, tabela de frete. Cada instrução fica numa pasta e é ligada aos agentes no cadastro deles.

![Aba Instruções](images/ia-instrucoes.png)

| Nº | Campo | O que fazer |
| :---: | --- | --- |
| 1 | **Instruções** | A biblioteca de instruções. |
| 2 | **Nova pasta** | Cria uma pasta. Digite o nome e tecle **Enter**. |
| 3 | A pasta | Clique para abrir ou fechar. O número é quantas instruções ela tem. |
| 4 | A instrução | Clique para abrir e editar. |
| 5 | **Consultar quando** | Quando o agente deve ler este texto, em poucas palavras. Ex.: **Cliente pede boleto, segunda via, linha digitável ou fala de vencimento**. É o que a IA vê no modo **Quando precisar**. |
| 6 | **Pasta** | Move a instrução para outra pasta. |
| 7 | **Texto** | O que o agente deve saber e seguir sobre o assunto, até 12 mil caracteres. Escreva como orientaria um atendente novo. |
| 8 | **Salvar** | Grava a instrução. |
| 9 | **Excluir** | Apaga a instrução. |

Para criar uma instrução, passe o mouse na pasta e abra o menu **⋯**:

![Menu da pasta](images/ia-instrucoes-menu.png)

| Nº | O que é |
| :---: | --- |
| 1 | **⋯:** opções da pasta. |
| 2 | **Nova instrução:** cria uma instrução dentro da pasta. Digite o nome e tecle **Enter**; depois preencha os campos e salve. |
| 3 | **Nova subpasta:** cria uma pasta dentro desta. |
| 4 | **Renomear pasta.** |
| 5 | **Excluir pasta.** |

## Agentes por função

Aqui se escolhe qual agente cuida de cada uso da IA. **Empresa (padrão)** vale para todos; as funções do Salesforce (a hierarquia de papéis) podem ter agentes próprios.

![Agentes por função: padrão da empresa](images/ia-funcoes.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Agentes por função.** |
| 2 | **Empresa (padrão):** vale para quem não tem agente na própria função nem numa função acima. O número mostra quantos dos três usos têm agente. |
| 3 | As funções do Salesforce, na ordem da hierarquia. |
| 4 | **Escrita:** sugestão de resposta e correção de texto na caixa de mensagem e variações de mensagem nas campanhas. **Só a chave, sem agente** usa a chave direto, sem instruções. |
| 5 | **Copiloto e piloto automático:** sugere a resposta num balão a cada mensagem do cliente e, com o piloto ligado, responde sozinho. **Desligado** desliga para a empresa. |
| 6 | **Chat:** a conversa do vendedor com o Nitzap Bot e os resumos da transferência e de áudio, imagem e documento. |
| 7 | O agente de cada uso. |

Escolher uma função mostra o que ela usa hoje:

![Agentes por função: uma função herdando da empresa](images/ia-funcoes-heranca.png)

| Nº | O que é |
| :---: | --- |
| 1 | A função escolhida. |
| 2 | **Herdar da função acima:** sem agente próprio, a função usa o da função acima e, por fim, o da empresa. Também dá para escolher outro agente ou **Sem IA (não gasta a chave)**, que desliga o uso nesta função e nas que herdam dela. |
| 3 | **Hoje usa:** o que a função está usando de fato. |
| 4 | **(padrão da empresa)**: o agente veio do padrão da empresa. Quando vem de uma função acima, aparece o nome dela. |

Exemplo: o time de vendas usa um agente mais comercial no Chat, e o suporte usa outro, com as instruções técnicas.

## Conectores

Conectores MCP ligam a IA a outros sistemas da empresa: o próprio Salesforce, um ERP, uma base de conhecimento. Os conectores desta aba são da empresa: o administrador conecta uma vez, e todo vendedor usa essa conta. Depois, cada agente escolhe quais conectores e ferramentas usa.

![Aba Conectores](images/ia-conectores.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Conectores.** |
| 2 | **Loja de conectores:** adiciona um conector pronto ou cadastra outro pelo endereço (veja abaixo). |
| 3 | O nome e o endereço do conector. |
| 4 | **Acesso:** **Sem login** ou **OAuth da empresa**. |
| 5 | **Conexão:** **Disponível**, **Conectado** ou **Conectado como** (a conta usada). Enquanto o administrador não entra com a conta da empresa, ou quando a conexão cai, aparece o aviso e o botão **Conectar**. |
| 6 | **Usado por:** os agentes que usam o conector. |
| 7 | **Testar e ver as ferramentas:** lista o que o conector oferece. |
| 8 | **Reconectar:** entra de novo com a conta da empresa. Use quando a conexão cair ou a senha mudar. |
| 9 | **Editar.** |
| 10 | **Excluir.** |

Os botões 7 a 10 aparecem ao passar o mouse na linha.

### Loja de conectores

![Loja de conectores](images/ia-loja-conectores.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Buscar MCP:** filtra pelo nome ou pela descrição. |
| 2 | As categorias: **Prontos da DataGo**, **Tarefas e projetos**, **Vendas e atendimento** e **Documentação**. |
| 3 | **✓ Adicionado:** a empresa já tem esse conector. O botão continua valendo, para cadastrar outro do mesmo serviço, por exemplo com outra conta. |
| 4 | **Sem credencial:** o conector usa um app da DataGo. Basta salvar e entrar com a conta da empresa, sem Client ID, secret nem URL de retorno. É o caso do **Salesforce** e do **Google Agenda**. |
| 5 | **Login da conta:** o serviço pede login, e o Nitzap se registra sozinho nele quando você conecta. **Sem login:** servidor aberto, que não pede conta. |
| 6 | **Outro servidor MCP:** cadastra qualquer servidor pelo endereço (veja [Cadastrar outro servidor](#nitzap/inteligencia-artificial/cadastrar-outro-servidor)). |

Escolher um conector abre o cadastro já preenchido. Depois de **Salvar**, clique em **Conectar** na lista e entre com a conta da empresa.

### Conector do Salesforce

O conector do Salesforce dá à IA acesso aos registros da própria org: consultar, criar e atualizar.

![Cadastro do conector do Salesforce](images/ia-conector-salesforce.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Nome:** pode trocar. |
| 2 | **Endereço do servidor MCP:** já vem com o endereço da sua org. |
| 3 | **Usa o app da DataGo:** o login passa pelo app **Nitzap** da DataGo, que vale para qualquer org sem instalar nada. Não é preciso criar app no Salesforce. |
| 4 | **Ligado:** desligado, nenhum agente usa o conector. |
| 5 | **Salvar.** Depois, clique em **Conectar** na lista, entre com a conta do Salesforce que a IA deve usar e clique em **Permitir**. |

A IA trabalha com as permissões da conta que conectou: o que essa conta não vê ou não pode editar, a IA também não. Escolha uma conta com o acesso que os agentes devem ter, e ligue no agente só as ferramentas que ele precisa usar.

### Cadastrar outro servidor

Em **Outro servidor MCP**, na loja:

![Cadastro de um conector MCP](images/ia-conector-novo.png)

| Nº | Campo | O que fazer |
| :---: | --- | --- |
| 1 | **Nome** | Ex.: **ERP**, **Salesforce**. |
| 2 | **Endereço do servidor MCP** | O endereço que o fornecedor do sistema informa. Ex.: `https://exemplo.com/mcp`. |
| 3 | **Verificar** | Confere o endereço e mostra que tipo de acesso o servidor pede. |
| 4 | **Acesso** | **Sem login** (servidor aberto ou com chave no cabeçalho) ou **OAuth da empresa** (o administrador entra uma vez com a conta da empresa). |
| 5 | **URL de retorno (callback)** | Só no OAuth. Se o provedor pedir um app OAuth, cadastre lá exatamente este endereço (**Copiar**). |
| 6 | **Client ID** e **Client secret** | Opcionais. Em branco, o Nitzap se registra sozinho no provedor quando ele permite. |
| 7 | **Escopos** | Opcional, separados por espaço, quando o provedor pede. |
| 8 | **Cabeçalhos** | Opcional. Ex.: `Authorization` com `Bearer <token>` ou `X-Api-Key`. O valor fica criptografado no servidor do Nitzap. |
| 9 | **Ligado** | Desligado, nenhum agente usa o conector. |
| 10 | **Salvar** | Grava. Com OAuth, clique depois em **Conectar** na lista e entre com a conta da empresa. |

**Salesforce com app próprio:** quem prefere usar um app externo (External Client App) próprio no lugar do app da DataGo cadastra o Salesforce por aqui. No app, use a URL de retorno acima, os escopos `mcp_api` e `refresh_token`, PKCE e a opção de tokens de acesso JWT para usuários nomeados. A tela mostra essa dica quando o endereço é do Salesforce.

## Na conversa: o Nitzap Bot

Com a configuração feita, o robô aparece ao lado do nome do contato. Nos grupos, ele aparece quando o **Chat** tem agente. Clique nele para abrir o **Nitzap Bot**. Em **Abrir em janela** (menu **⋮** da conversa) e no Omni em janela, o painel já abre ao lado da conversa.

![Nitzap Bot ao lado da conversa, aba Chat](images/ia-conversa-chat.png)

| Nº | O que é |
| :---: | --- |
| 1 | O robô: abre e fecha o Nitzap Bot. |
| 2 | **Nova conversa** e **Conversas anteriores**: começa um assunto novo com a IA ou volta a um anterior. |
| 3 | A resposta da IA. Aqui, o resumo de hoje: o que o cliente quer, o que já foi combinado e o que falta. |
| 4 | **Usar** coloca o texto na caixa de mensagem para editar; **Enviar agora** manda ao cliente; **Copiar** copia. Aparecem ao passar o mouse na resposta. |
| 5 | Pedidos prontos: **Resumir** (pergunta o período: hoje, últimos 7 ou 30 dias, ou datas escolhidas), **Sugerir resposta**, **Humor** e **Traduzir**. |
| 6 | Escreva qualquer pedido ou pergunta sobre a conversa. Ex.: **o cliente já mandou o comprovante?**, **leia o PDF que ele mandou e me diga o valor**. |
| 7 | **Microfone:** fale o pedido em vez de digitar (até 2 minutos). O texto entra na caixa para revisar antes de mandar. Precisa de uma chave de transcrição (veja [Transcrição](#nitzap/inteligencia-artificial/transcricao)). |

A IA lê o histórico e os anexos da conversa (imagem, PDF e áudio) quando precisa. Pelo Chat, o vendedor também pode pedir ações, como mandar uma mensagem ao cliente; as ações em **Aprovar** aparecem com um botão para aprovar antes de acontecer.

A escrita na caixa de mensagem (**Gerar com IA** e **Correção ortográfica**) está em [Gerar com IA](#nitzap/omni/gerar-com-ia), no guia do Omni.

## Copiloto e piloto automático

Com o Copiloto ligado em **Agentes por função**, a cada mensagem nova do cliente sai um balão do robô com a resposta sugerida.

![Balão do Copiloto](images/ia-conversa-balao.png)

| Nº | O que é |
| :---: | --- |
| 1 | O robô com a bolinha vermelha: chegou sugestão nova. |
| 2 | O assunto da mensagem e o humor do cliente. |
| 3 | A resposta sugerida. Ela segue as instruções e os conectores do agente do Copiloto. |
| 4 | Fecha o balão. Ele também fecha sozinho 2 segundos depois que o vendedor começa a digitar. |
| 5 | **Ver no painel:** abre a sugestão na aba Copiloto. |
| 6 | **Usar:** coloca a resposta na caixa de mensagem para editar antes de enviar. |
| 7 | **Enviar agora:** manda a resposta ao cliente. |

Quando a sugestão tem um trecho entre colchetes para completar (ex.: **[número do pedido]**), o **Enviar agora** some e aparece o aviso para completar antes.

Na aba **Copiloto** do Nitzap Bot ficam as sugestões da conversa e as duas chaves:

![Aba Copiloto](images/ia-conversa-copiloto.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Piloto automático:** ligado, o agente do Copiloto responde o cliente sozinho nesta conversa, seguindo o que for combinado no Chat. Se o vendedor mandar uma mensagem, ele para. Sem atendimento aberto, desliga sozinho em 12 horas. |
| 2 | **Sugestões automáticas:** liga ou desliga o balão para você. Vale só para o seu usuário. |
| 3 | **Analisar agora:** pede uma sugestão na hora, sem esperar mensagem nova. |
| 4 | Quando a sugestão saiu, o assunto e o humor do cliente. |
| 5 | A resposta sugerida. Abaixo dela podem vir **Próximos passos** e **Pontos de atenção**. |
| 6 | **Usar.** |
| 7 | **Enviar agora.** |

Quando a IA entende que não cabe resposta (por exemplo, numa conversa interna), o card mostra **Sem resposta sugerida para esta mensagem.** e só os próximos passos.

O Copiloto e o piloto automático funcionam nas conversas com um cliente. Nos grupos, o robô tem o Chat e a aba MCP.

## MCPs na conversa

A aba **MCP** mostra os conectores que a IA pode usar nesta conversa: os da empresa ligados ao agente e os do próprio vendedor.

![Aba MCP](images/ia-conversa-mcp.png)

| Nº | O que é |
| :---: | --- |
| 1 | **MCPs da conversa:** ligue só os que a IA deve usar nesta conversa. |
| 2 | Liga ou desliga o conector só nesta conversa. As outras conversas não mudam. |
| 3 | Um conector com login: embaixo, a conta conectada. |
| 4 | **Gerenciar meus MCPs:** abre os MCPs pessoais do vendedor. |

Cada vendedor pode ligar os próprios MCPs, que só ele usa:

![Meus MCPs](images/ia-meus-mcps.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Adicionar MCP:** nome, endereço do servidor e acesso (**Sem login**, **Token de acesso** ou **Login OAuth**, entrando com a sua conta). Depois de conectar, o MCP aparece na aba MCP de todas as suas conversas. |
| 2 | **Pronto:** fecha a janela. |

Os MCPs da empresa continuam com o administrador, na aba [Conectores](#nitzap/inteligencia-artificial/conectores); o administrador não vê os MCPs pessoais dos vendedores. Ferramenta de MCP pessoal que altera dados pede aprovação no Chat.

## Problemas comuns

| Situação | O que fazer |
| --- | --- |
| O robô não aparece na conversa. | Confira em **Agentes por função** se **Chat** ou **Copiloto e piloto automático** tem agente para a empresa ou para a função do usuário, e se a chave do agente está **Ativa**. |
| O robô aparece, mas o balão do Copiloto não. | Veja se **Copiloto e piloto automático** não está **Desligado** em **Agentes por função** e se **Sugestões automáticas** está ligado na aba Copiloto. O balão não aparece com o Nitzap Bot aberto: a sugestão vai direto para a aba Copiloto. |
| A IA responde com erro de chave ou de cota. | A conta do provedor ficou sem crédito ou a chave foi revogada. Confira no site do provedor e, se trocar a chave, edite-a na aba **Chaves**. |
| A IA não leu um PDF ou uma imagem. | Alguns modelos não leem PDF ou imagem. Use um modelo que leia (os da Anthropic, OpenAI e Google Gemini leem) e peça de novo, de preferência numa **Nova conversa**. |
| A IA não segue uma regra da empresa. | Escreva a regra numa instrução da biblioteca, com um **Consultar quando** claro, e ligue a instrução ao agente. Regras que valem sempre vão em **Instruções gerais**. |
| O conector mostra que falta conectar ou a IA diz que a credencial foi recusada. | Clique em **Reconectar** na aba **Conectores** e entre com a conta da empresa. |
| O login do conector do Salesforce é recusado para quem não é administrador. | A Salesforce só deixa usar um app que não foi instalado na org a quem tem permissão para aprová-lo. O administrador instala o app **Nitzap** em **Configuração > Uso de OAuth do Connected Apps** (botão **Instalar**) e a pessoa conecta de novo. Com app externo próprio, confira os escopos, o PKCE e os tokens JWT para usuários nomeados. |
| Um vendedor não vê um conector na aba MCP. | O conector precisa estar ligado ao agente do Chat ou do Copiloto que vale para a função dele, no cadastro do agente. |
