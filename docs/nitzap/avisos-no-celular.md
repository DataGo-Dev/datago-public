# 14. Avisos no celular (notificações push)

Quem usa o Nitzap pelo app **Salesforce** no celular recebe uma notificação a cada mensagem nova e a cada ligação do WhatsApp, mesmo com o app fechado. Tocar na notificação abre a aba **Nitzap Celular**, que é o Nitzap Omni no celular.

Para funcionar, o administrador do Salesforce faz uma configuração única na org (passos 1 a 3), e cada usuário confere o próprio celular (passo 4). Disponível a partir da versão **1.774.0** do pacote; a conexão do passo 1 pelo login do administrador, a partir da **1.780.0**.

**Como ler as imagens:** os círculos vermelhos numerados apontam para a parte da tela que está sendo explicada. O número no círculo é o mesmo da coluna **Nº** da tabela logo abaixo da imagem.

<!-- sumario:inicio -->
**Neste artigo:**

- [Como funciona](#nitzap/avisos-no-celular/como-funciona)
- [Lista de conferência](#nitzap/avisos-no-celular/lista-de-conferencia)
- [1. Conectar o Salesforce ao Nitzap](#nitzap/avisos-no-celular/1-conectar-o-salesforce-ao-nitzap)
- [2. Configurações de entrega de notificações](#nitzap/avisos-no-celular/2-configuracoes-de-entrega-de-notificacoes)
- [3. Aba Nitzap Celular no menu do app](#nitzap/avisos-no-celular/3-aba-nitzap-celular-no-menu-do-app)
- [4. No celular de cada usuário](#nitzap/avisos-no-celular/4-no-celular-de-cada-usuario)
- [Problemas comuns](#nitzap/avisos-no-celular/problemas-comuns)
- [Se a empresa usa um app conectado próprio](#nitzap/avisos-no-celular/se-a-empresa-usa-um-app-conectado-proprio)

<!-- sumario:fim -->

## Como funciona

| | **Mensagem** | **Ligação** |
| --- | --- | --- |
| **Quando avisa** | Quando chega mensagem de um contato numa conversa individual do WhatsApp ou do chat do site. | Quando a ligação começa a tocar no Nitzap (conexões com [chamadas de voz](#nitzap/chamadas-de-voz) ligadas). |
| **Título** | O nome do contato no Salesforce. Se ele não estiver cadastrado, o nome do WhatsApp ou o número. | **📞 Ligação de** e o nome do contato. |
| **Texto** | O começo da mensagem. | **Ligação de voz pelo WhatsApp.** |
| **Quem recebe** | Os [membros da conexão](#nitzap/conexao-whatsapp/adicionar-membros) da conversa, como no Omni do computador. | Os mesmos. |

- **Uma notificação por conversa a cada 3 minutos.** Se o cliente manda várias mensagens seguidas, chega uma notificação só. O Salesforce limita quantas notificações uma org pode mandar por hora, e isso evita gastar esse limite com a mesma conversa.
- **Grupos não avisam.**
- **As preferências do Omni valem também no celular.** Quem silenciou os chats individuais não recebe aviso de mensagem, e quem silenciou as chamadas não recebe aviso de ligação. Veja o [passo 4](#nitzap/avisos-no-celular/4-no-celular-de-cada-usuario).
- **Pode demorar um pouco.** A notificação passa pelo serviço de push da Apple ou do Google e costuma chegar em alguns segundos. Às vezes leva mais de um minuto.
- **Não aparece no sino do computador**, porque lá o Omni já avisa com som e alerta.

## Lista de conferência

Use esta lista para conferir uma org que ainda não recebe as notificações. Os detalhes de cada item estão nos passos abaixo.

| Passo | O que conferir | Quem faz |
| :---: | --- | --- |
| 1 | Em **Nitzap Config > Configuração > Integração**, o cartão **Credenciais Salesforce** mostrando **Conectado como** um administrador. | Administrador do Salesforce |
| 2 | Em **Configurações de entrega de notificações**, os tipos **Nitzap: Nova mensagem** e **Nitzap: Ligação** com **Celular** e os aplicativos **Salesforce for Android** e **Salesforce for iOS** marcados. | Administrador do Salesforce |
| 3 | A aba **Nitzap Celular** no menu de navegação do app Salesforce. | Administrador do Salesforce |
| 4 | Cada usuário com o app Salesforce instalado e logado, notificações do app permitidas no celular e as preferências do Omni sem silenciar o que ele quer receber. | Cada usuário |

Quem usa um app conectado próprio no lugar do passo 1 confere também os itens de [Se a empresa usa um app conectado próprio](#nitzap/avisos-no-celular/se-a-empresa-usa-um-app-conectado-proprio).

## 1. Conectar o Salesforce ao Nitzap

O servidor do Nitzap fica sabendo da mensagem e pede ao Salesforce para avisar o celular. Para isso, um administrador do Salesforce conecta a org ao Nitzap uma vez, com o próprio login. Não é preciso criar aplicativo conectado.

![Credenciais Salesforce antes de conectar](images/config-credenciais-conectar.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Nitzap Config > Configuração.** |
| 2 | **Integração.** |
| 3 | O estado da conexão. Aqui, **Não conectado**. |
| 4 | **Conectar com Salesforce:** entre com um usuário **Administrador do sistema** na janela que abre e clique em **Permitir**. O cartão muda para **Conectado como**. |
| 5 | **Ou use um app conectado próprio:** só para quem já configurou assim antes; veja [Se a empresa usa um app conectado próprio](#nitzap/avisos-no-celular/se-a-empresa-usa-um-app-conectado-proprio). |

A mesma conexão serve para o bot e o agente (Einstein Bot e Agentforce) e para o fechamento do atendimento por falta de resposta. Se a empresa já conectou por causa deles, este passo está feito. O que o Salesforce pede no login, quem deve conectar e o que fazer em orgs que restringem IPs estão em [Credenciais Salesforce](#nitzap/nitzap-config/credenciais-salesforce).

## 2. Configurações de entrega de notificações

Este é o passo que mais passa despercebido. O Salesforce cria todo tipo de notificação personalizada com os aplicativos do celular **desmarcados**. Assim, o aviso sai da org mas não chega a nenhum celular, e nada mostra erro.

1. Em **Configuração**, pesquise **Configurações de entrega de notificações** na **Busca rápida**.
2. Role até **Tipos de notificação personalizada**.

![Tipos de notificação personalizada](images/celular-entrega-lista.png)

| Nº | O que é |
| :---: | --- |
| 1 | Os dois tipos do Nitzap: **Nitzap: Ligação** e **Nitzap: Nova mensagem**. |
| 2 | **Aplicativos móveis:** precisa mostrar **Salesforce for Android, Salesforce for iOS** nos dois. Se estiver vazio, o aviso não chega ao celular. |
| 3 | O menu da linha. Clique e escolha **Editar**. |

Na janela **Editar configurações de entrega**:

![Editar configurações de entrega](images/celular-entrega-editar.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Celular:** marcado. Já vem marcado pelo pacote. |
| 2 | **Salesforce for Android** e **Salesforce for iOS:** marque os dois. |
| 3 | **Salvar.** |

Faça o mesmo em **Nitzap: Ligação**. **Desktop** fica desmarcado, porque no computador quem avisa é o Omni.

Os tipos **Nitzap Conexao Desconectada** e **Transferencia de Atendimento** também são do Nitzap. Se quiser receber esses avisos no celular, marque os aplicativos neles também.

## 3. Aba Nitzap Celular no menu do app

A notificação abre a aba **Nitzap Celular**. Ela vem no pacote e já aparece para quem tem o conjunto de permissões **Nitzap 2.0**, mas precisa estar no menu do app Salesforce.

1. Em **Configuração**, pesquise **Navegação do Salesforce** na **Busca rápida**.
2. Em **Itens do Menu de Navegação**:

![Navegação do Salesforce](images/celular-navegacao.png)

| Nº | O que é |
| :---: | --- |
| 1 | Em **Disponível**, selecione **Nitzap Celular**. |
| 2 | **Adicionar:** passa a aba para **Selecionado**. Com **Para cima**, leve a aba até as quatro primeiras posições para ela aparecer na barra de baixo do app. |
| 3 | **Salvar.** |

Se a empresa tinha criado uma aba própria com o Omni para usar no celular (por exemplo, **NitzapMobile**), troque pela **Nitzap Celular**. É ela que a notificação abre.

## 4. No celular de cada usuário

Cada pessoa que vai receber os avisos confere:

- **App Salesforce instalado e logado** com o próprio usuário. A notificação vai para o usuário do Salesforce, não para o número de WhatsApp.
- **Notificações do app Salesforce permitidas no celular.** No Android: **Configurações > Apps > Salesforce > Notificações**. No iPhone: **Ajustes > Notificações > Salesforce**.
- **Membro da conexão** da conversa no Nitzap.
- **Preferências do Omni** (botão **Preferências** no Omni do computador; veja [Preferências](#nitzap/omni/preferencias)):

| Preferência do Omni | Efeito no celular |
| --- | --- |
| **Silenciar todos os chats individuais** | Não chega aviso de mensagem. |
| **Receber notificações apenas de quem eu estiver atendendo** | Só chega aviso das conversas com atendimento aberto no seu nome. |
| **🔕 Silenciar chamadas de voz (não tocar)** | Não chega aviso de ligação. |

## Problemas comuns

| Situação | O que fazer |
| --- | --- |
| Não chega aviso para ninguém. | Confira os passos 1 a 3, nessa ordem. Se estiver tudo certo, peça ao suporte da DataGo para olhar o registro do servidor: ele mostra por que o Salesforce recusou o aviso. |
| Os avisos chegavam e pararam para todos. | Abra o cartão **Credenciais Salesforce** ([passo 1](#nitzap/avisos-no-celular/1-conectar-o-salesforce-ao-nitzap)). Se o administrador que conectou foi desativado ou perdeu o perfil de administrador, clique em **Reconectar** e entre com outro administrador. |
| O aviso parece sair, mas não chega a nenhum celular. | Confira a coluna **Aplicativos móveis** no [passo 2](#nitzap/avisos-no-celular/2-configuracoes-de-entrega-de-notificacoes). |
| Chega para algumas pessoas e não para outras. | Confira o [passo 4](#nitzap/avisos-no-celular/4-no-celular-de-cada-usuario) no celular de quem não recebe: login no app, permissão de notificação, conexão e preferências do Omni. |
| Chegou o aviso da primeira mensagem e não das seguintes. | É esperado: cada conversa avisa no máximo uma vez a cada 3 minutos. |
| O aviso chega com atraso. | A entrega passa pela Apple ou pelo Google e pode levar de alguns segundos a mais de um minuto. |
| Tocar no aviso não abre o Nitzap. | Confira se a aba **Nitzap Celular** está no menu do app ([passo 3](#nitzap/avisos-no-celular/3-aba-nitzap-celular-no-menu-do-app)) e se o usuário tem o conjunto **Nitzap 2.0**. |
| Mensagem de grupo não avisa. | É esperado: só conversas individuais avisam. |
| Com app conectado próprio: o Salesforce não deixa atribuir o **Nitzap 2.0** ao usuário de integração (*"A licença do usuário não permite Acesso à página do Visualforce"*). | Esse usuário recebe o **Nitzap: Servidor**, não o Nitzap 2.0. Veja [Conjunto de permissões Nitzap: Servidor](#nitzap/avisos-no-celular/conjunto-de-permissoes-nitzap-servidor). |

## Se a empresa usa um app conectado próprio

Antes da versão 1.780.0, o Nitzap entrava na org com as chaves de um aplicativo cliente externo criado pela própria empresa, salvas em **Nitzap Config > Configuração > Integração**, em **Ou use um app conectado próprio** (**Consumer Key** e **Consumer Secret**). Quem já configurou assim não precisa mudar nada: o aviso continua funcionando com esse app. Para deixar de depender dele, faça o [passo 1](#nitzap/avisos-no-celular/1-conectar-o-salesforce-ao-nitzap): a conexão pelo login tem prioridade sobre o app próprio.

Com o app próprio, além dos passos 2 a 4, confira os itens abaixo.

### Aplicativo cliente externo

No Salesforce, abra **Configuração**, pesquise **Gerenciador de aplicativo de cliente externo** na **Busca rápida** e clique no aplicativo cujas chaves estão no Nitzap Config.

#### Escopo e fluxo de credenciais do cliente

Na aba **Configurações**, abra **Configurações do OAuth**. Para mudar alguma coisa, clique em **Editar** no alto da aba.

![Aplicativo cliente externo: escopo e fluxo](images/celular-app-escopo.png)

| Nº | O que conferir |
| :---: | --- |
| 1 | Em **Escopos OAuth selecionados**, o escopo **Gerenciar os dados do usuário por meio de APIs (api)**. Só ele é necessário para o aviso. Se a empresa usa o bot ou o agente, mantenha os outros escopos que já estão lá. |
| 2 | **Habilitar fluxo de credenciais do cliente** marcado. |

#### Usuário de Executar como

Na aba **Políticas**, abra **Políticas de OAuth**. Para mudar, clique em **Editar**.

![Aplicativo cliente externo: políticas](images/celular-app-politicas.png)

| Nº | O que conferir |
| :---: | --- |
| 1 | **Habilitar fluxo de credenciais do cliente** marcado. |
| 2 | **Executar como (nome de usuário):** o usuário com que o servidor do Nitzap entra na org. A Salesforce recomenda um usuário de integração, com a licença **Salesforce Integration**. É esse usuário que recebe o conjunto de permissões **Nitzap: Servidor**, logo abaixo. |

#### Notificações por push do aplicativo: deixe desmarcado

Na aba **Configurações**, a seção **Configurações de notificações por push** **não** é necessária:

![Configurações de notificações por push desmarcadas](images/celular-app-push.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Habilitar push:** deixe **desmarcado**. Essa opção serve para quem publica um app de celular próprio na loja da Apple ou do Google, e por isso pede o Bundle ID e a chave da Apple. O Nitzap usa o app **Salesforce** oficial, que já recebe as notificações da org sem essa configuração. |

### Conjunto de permissões Nitzap: Servidor

O usuário de **Executar como** precisa de permissão para chamar o Nitzap dentro do Salesforce. O pacote traz o conjunto de permissões **Nitzap: Servidor** só para isso: ele libera o aviso no celular e o fechamento do atendimento por falta de resposta do bot, e nada além disso. Ele cabe na licença **Salesforce Integration**.

1. Em **Configuração**, pesquise **Conjuntos de permissões** na **Busca rápida** e abra **Nitzap: Servidor**.
2. Clique em **Gerenciar atribuições**.
3. Clique em **Adicionar atribuição**, marque o usuário de **Executar como** e confirme.

![Atribuições do conjunto Nitzap: Servidor](images/celular-conjunto-servidor.png)

| Nº | O que é |
| :---: | --- |
| 1 | **Adicionar atribuição:** escolha o usuário de **Executar como** do aplicativo. |
| 2 | O usuário atribuído aparece na lista de **Atribuições atuais**. |

Não use o conjunto **Nitzap 2.0** nesse usuário. Ele é o conjunto de quem atende pelo Nitzap, e a licença Salesforce Integration recusa a atribuição com a mensagem *"A licença do usuário não permite Acesso à página do Visualforce"*.
