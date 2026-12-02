# 05. Filas: quem recebe as conversas

A fila junta os atendentes e os números de WhatsApp que eles atendem. Quando um cliente manda mensagem para um número da fila, o Nitzap abre o atendimento e entrega a um dos atendentes dela. Este guia mostra como criar a fila, escolher os membros e ligar os números.

<!-- a confirmar no ambiente antes de publicar: se basta ser membro da fila para receber as conversas do número, ou se a pessoa também precisa estar na conexão -->

## Onde fica

1. No menu lateral, clique em **Aplicativos** e abra o **Nitzap**.
2. Na seção **Atendimento**, clique em **Filas**.

A tela **Filas de atendimento** lista as filas, quem atende em cada uma e os números que cada fila recebe.

<!-- print: tela "Filas de atendimento" -->

## Criar a fila

1. Clique em **Nova fila**.
2. Dê um **Nome** à fila, por exemplo "Vendas" ou "Suporte".
3. Salve.

## Escolher os membros

1. Abra a fila.
2. Em **Membros da fila**, clique em **Adicionar membros** e escolha as pessoas.

<!-- print: "Membros da fila" com o botão "Adicionar membros" -->

Só entra na fila quem já foi adicionado ao Nitzap (guia **03**). Cada membro só vê a mudança na próxima vez que entrar no Nitzap Headless.

Para tirar alguém, clique em **Remover da fila**. A pessoa deixa de receber as conversas desta fila.

## Ligar os números à fila

Há dois caminhos, com o mesmo resultado:

- Na fila, em **Conexões**, escolha os números que ela atende.
- No registro da conexão (guia **04**), em **Filas**, clique em **Adicionar filas**.

Lembre de ligar **Abrir atendimento automaticamente** na conexão. Sem isso, as mensagens não abrem atendimento e a fila não distribui.

## Como o Nitzap escolhe o atendente

1. Se o contato já tem um dono, e esse dono está na fila, disponível e ativo, o atendimento vai para ele.
2. Senão, vai para o atendente da fila que está com menos atendimentos naquele momento.

## Próximo passo

Defina os horários e o que cada pessoa enxerga: veja o guia **06. Turnos e papéis**.
