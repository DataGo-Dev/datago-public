# 04. Conectar o número de WhatsApp

A conexão é o número de WhatsApp da empresa ligado ao Nitzap. É por ela que as mensagens dos clientes chegam ao Nitzap Headless. Este guia mostra onde ficam as conexões no portal Doctor e as opções que importam para o Headless.

## Onde fica

1. No menu lateral, clique em **Aplicativos** e abra o **Nitzap**.
2. Na seção **Canais**, ficam **Conexões**, **Servidor** e **Logs**.

<!-- print: seção Canais do painel do Nitzap -->

Antes de criar uma conexão, confira em **Servidor** se o portal está conectado ao Nitzap da sua empresa. Se não estiver, clique em **Reconectar**.

## Criar a conexão

1. Em **Conexões**, clique em **Adicionar conexão**.
2. Responda **Como deseja conectar este número?**:

| Opção | Quando usar |
| --- | --- |
| **WhatsApp (QR Code)** | API Web, não oficial. Você conecta lendo um QR Code com o celular, ou digitando um código. Quem estiver logado no portal vira o dono da conexão. |
| **WhatsApp Business** | API oficial da Meta (WABA). Você conecta pelo botão **Conectar com o Facebook**. |

<!-- print: janela "Como deseja conectar este número?" -->

O passo a passo completo de cada opção, com as telas do celular e da Meta, está no guia [Conectar um número de WhatsApp ao Nitzap](../nitzap/conexao-whatsapp.md).

## Opções da conexão que importam para o Headless

Abra a conexão na lista para ver o registro dela.

<!-- print: registro da conexão com Origem, Abrir atendimento automaticamente e Filas -->

| Opção | O que faz |
| --- | --- |
| **Origem** | Mostra onde a conexão é atendida: **Headless** ou **Salesforce**. Conexões de origem Salesforce são atendidas no Salesforce e não entram em fila. |
| **Abrir atendimento automaticamente** | Ligada, toda mensagem nova de cliente abre um atendimento. Precisa estar ligada para a fila distribuir as conversas. |
| **Abrir atendimento automaticamente em grupos** | O mesmo, para mensagens de grupos. |
| **Assinar mensagens** | Ligada, as mensagens enviadas pelo Nitzap Headless levam a assinatura. Não vale para conexões de origem Salesforce. <!-- a confirmar: o texto da assinatura --> |
| **Filas** | As filas que atendem este número. Veja o guia **05**. |

Se o número está numa fila mas a abertura automática está desligada, o portal avisa: as mensagens não abrem atendimento nem são distribuídas.

## Próximo passo

Com o número conectado, monte as filas que distribuem as conversas entre os atendentes: veja o guia **05. Filas: quem recebe as conversas**.
