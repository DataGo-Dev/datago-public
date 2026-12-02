# 06. Turnos e papéis

O turno diz em que dias e horários cada atendente trabalha, e o papel diz o lugar dele na hierarquia e quais atendimentos ele enxerga. Os dois são definidos no portal Doctor e escolhidos no registro de cada usuário do Nitzap (guia **03**).

<!-- a confirmar: o que acontece no login de um usuário sem turno -->

## Turnos

### Onde fica

1. No menu lateral, clique em **Aplicativos** e abra o **Nitzap**.
2. Na seção **Atendimento**, clique em **Turnos**.

### Criar um turno

1. Clique em **Novo turno**.
2. Preencha o turno e salve.

<!-- print: formulário "Novo turno" com a jornada da semana -->

| Campo | O que informar |
| --- | --- |
| **Nome** | Um nome que a equipe reconheça, por exemplo "Comercial" ou "Plantão sábado". |
| **Fuso horário** | Busque pela cidade e escolha o fuso. |
| **Jornada da semana** | Para cada dia, **Trabalha** ou **Folga**. Nos dias de trabalho, a **Entrada** e o **Encerramento**, e se houver, a **Saída p/ intervalo** e o **Retorno**. |
| **Intervalo (minutos)** | A duração do intervalo. |
| **Ausência automática (minutos)** | O tempo para o atendente passar a ausente. <!-- a confirmar: o que conta como inatividade --> |
| **Tolerância (min)** | Os minutos de tolerância do turno. <!-- a confirmar: se vale na entrada, no encerramento ou nos dois --> |

Depois, escolha o turno no campo **Turno** do registro de cada usuário.

### Fora do turno

Fora do seu turno, o atendente não entra no Nitzap Headless e vê a mensagem **Você está fora do seu turno.** Quem é Super admin entra a qualquer hora.

## Papéis

### Onde fica

1. No menu lateral, clique em **Aplicativos** e abra o **Nitzap**.
2. Na seção **Organização**, clique em **Papéis**.

Os papéis montam a hierarquia da empresa: cada papel se reporta a outro.

### Criar um papel

1. Clique em **Novo papel**.
2. Preencha o papel e salve.

<!-- print: formulário "Novo papel" com a visibilidade de dados -->

| Campo | O que informar |
| --- | --- |
| **Nome** e **Descrição** | Como o papel se chama, por exemplo "Atendente" ou "Supervisor". |
| **Se reporta a** | O papel acima deste. Deixe vazio para um papel de topo. |
| **É gestor** | Marque para papéis de gestão. |
| **Visibilidade de dados** | Quais atendimentos as pessoas deste papel veem. Veja a tabela abaixo. |

| Visibilidade | O que a pessoa vê |
| --- | --- |
| **Meus** | Só os atendimentos em que é a responsável. |
| **Meus e dos colegas de fila** | Também os atendimentos dos colegas das mesmas filas. |
| **Meus e dos meus subordinados** | Também os atendimentos das pessoas dos papéis abaixo do seu. |
| **Todos do Nitzap** | Todos os atendimentos. Nas conexões em que não está, só consulta. |

Em qualquer opção, a pessoa também vê os atendimentos sem responsável das suas filas, para poder assumir, e o atendimento aberto de um contato que é dela, só para consulta.

Ver não é mexer: responder, alterar e transferir um atendimento é só de quem é o responsável, ou de um admin. Quem não tem papel fica com a visibilidade **Meus**.

Depois, escolha o papel no campo **Papel** do registro de cada usuário.

## Próximo passo

A configuração no portal está pronta. Agora o atendente pode entrar: veja o guia **07. Primeiro acesso ao Nitzap Headless**.
