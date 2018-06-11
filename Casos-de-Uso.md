### Histórico

|Data|Descrição|Autor|
|-|-|-|
|17/04/18|Criação do documento |Cleber Júnior|
|18/04/18|Desenvolvimento do documento | Cleber Júnior, Lucas Siqueira, Lucas Pereira|
|09/06/18|Adicionando UC08, UC09, UC10, UC11 á especificação de casos de uso do diagrama geral|Lucas Siqueira
|09/06/18|Casos de uso UC22, UC23 e UC24 adicionados|Mateus Nóbrega|
|09/06/18|Casos de uso UC04 adicionado|Cleber|
|09/06/18|Casos de uso UC05, UC06 e UC07 adicionados|Cleber|
|10/06/18|Casos de uso UC19, UC20 e UC21 adicionados|Felipe Borges|
|10/06/18|Casos de uso UC25, UC26 e UC27 adicionados|Guilherme|
|10/06/18|Adicionando UC12, UC13, UC14 e UC15 á especificação de casos de uso do diagrama geral|Lucas Pereira|


<br></br>


## Sumário

1. [Diagramas](#diagramas)
* 1.1 [Diagrama Geral](#diagrama-geral)
* 1.2 [Diagrama Abrir Chat](#diagrama-abrir-chat)
2. [Especificações dos Casos de Uso do Diagrama Geral](#esp-geral)
* 2.1 [UC01: Fazer login](#UC01)
* 2.2 [UC02: Visualizar contatos](#UC02)
* 2.3 [UC03: Visualizar chamadas recentes](#UC03)
* 2.4 [UC04: Convidar amigos](#UC04)
* 2.5 [UC05: Utilizar armazenamento em nuvem](#UC05)
* 2.6 [UC06: Visualizar chats](#UC06)
* 2.7 [UC07: Acessar perguntas frequentes](#UC07)
* 2.8 [UC08: Acessar configurações](#UC08)
* 2.9 [UC09: Gerenciar configurações de perfil](#UC09)
* 2.10 [UC10: Gerenciar configurações gerais](#UC10)
* 2.11 [UC11: Gerenciar configurações de mensagens](#UC11)
* 2.12 [UC12: Utilizar Suporte](#UC12)
* 2.13 [UC13: Vincular Conta](#UC13)
* 2.14 [UC14: Fazer Pergunta](#UC14)
* 2.15 [UC15: Acessar política de privacidade](#UC15)
* 2.16 [UC16: Compartilhar Telegram](#UC16)
* 2.17 [UC17: Realizar Chamada](#UC17)
* 2.18 [UC18: Adicionar Contato](#UC18)
* 2.19 [UC19: Gerenciar Chats](#UC19)
* 2.20 [UC20: Abrir Chat](#UC20)
* 2.21 [UC21: Criar chat secreto](#UC21)
* 2.22 [UC22: Criar Grupo](#UC22)
* 2.23 [UC32: Criar Canal](#UC23)
* 2.24 [UC24: Gerenciar Chat](#UC24)
* 2.25 [UC25: Gerenciar Grupo](#UC25)
* 2.26 [UC26: Gerenciar Canal](#UC26)
* 2.27 [UC27: Gerenciar Chat Secreto](#UC27)
3. [Especificações de casos de uso de abrir chat](#esp-abrir-chat)
* 2.28 [UC28: Abrir Chat](#UC28)
* 2.29 [UC29: Enviar mensagem de texto](#UC29)
* 2.30 [UC30: Enviar localização](#UC30)
* 2.31 [UC31: Enviar áudio](#UC31)
* 2.32 [UC32: Enviar Imagem](#UC32)
* 2.33 [UC33: Compartilhar Contato](#UC33)
* 2.34 [UC34: Enviar música](#UC34)
* 2.35 [UC35: Enviar Vídeo](#UC35)
* 2.36 [UC36: Enviar arquivo](#UC36)
* 2.37 [UC37: Stickers e emoticons](#UC37)
* 2.38 [UC38: Visualizar mensagens](#UC38)

## Diagramas

### Diagrama Geral

![geral](img/casos_de_uso/Geral.png)


### Diagrama Abrir Chat
![Abrir chat](img/casos_de_uso/Abrir_chat.png)

<br></br>

## <a name="esp-geral">Especificações dos Casos de Uso do Diagrama geral</a>


### <a name="UC01">UC01: Fazer login</a>

**Descrição:** Este caso de uso permite o usuário acessar sua conta através de um login.

**Ator principal:** Usuário.

**Pré Condições:** Conexão com a internet.

**Fluxo Principal:** Este caso de uso inicia quando o usuário se conecta pela primeira vez em um novo dispositivo.
> - **1.** - O usuário se identifica com o seu número de celular.
> - **2.** - Uma mensagem é enviada para esse número.
> - **3.** - O usuário escreve o conteúdo da mensagem que é validada pelo sistema.[FE01]
> - **4.** - É carregado o histórico de conversas do usuário.
> - **5.** - O caso de uso é encerrado.  

**Fluxo Alternativo:**

##### [FA01] O usuário não possui conta no telegram:
> - **1.** - O usuário se identifica com seu número de celular.
> - **2.** - Uma mensagem é enviada para esse número.
> - **3.** - O usuário escreve o conteúdo da mensagem que é validada pelo sistema.[FE01].
> - **4.** - É solicitado a criação do perfil do usuário
> - **5.** - O caso de uso é encerrado

**Fluxo de Exceção:**

##### FE01 - A mensagem está incorreta.
> - **1.** - O sistema exibe uma mensagem de erro.

**Condições posteriores:** O usuário está logado e apto a utilizar o sistema

<br></br>

### <a name="UC02">UC02: Visualizar contatos</a>

**Descrição:** Este caso de uso permite o usuário o acesso aos contatos existentes no seu celular pelo aplicativo do telegram.

**Ator principal:** Usuário.

**Pré condições:** Existir contatos na memória do celular.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário utiliza a opção “contatos” no menu.

> - **1.** - Uma lista de contatos é carregada.
> - **2.** - O caso de uso é encerrado.

**Fluxo alternativo:**
##### [FA02] O usuário adiciona um novo contato
> - **1.** - Uma lista de contatos é carregada.
> - **2.** - O usuário escolhe a opção de adicionar contato
> - **3.** - O usuário adiciona o nome e o número do contato.
> - **4.** - O usuário salva o contato.
> - **5.** - O caso de uso é encerrado.

**Fluxo de Exceção:**
##### FE02 - O usuário não possui contatos salvos.
> - **1.** - Nenhum contato é carregado.

**Condições posteriores:** Caso o usuário escolha um contato um chat com o mesmo é aberto.

<br></br>

### <a name="UC03">UC03: Visualizar chamadas recentes</a>

**Descrição:** Este caso de uso permite ao usuário visualizar uma lista com o histórico de chamadas realizadas no aplicativo.

**Ator principal:** Usuário.

**Pré Condições:** Conexão com a internet, existir um chat para ser aberto.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário utiliza a opção “chamadas” no menu.
> - **1.** - Uma lista de chamadas é carregada.
> - **2.** - O caso de uso é encerrado.

**Fluxo alternativo:**
##### [FA03] O usuário utiliza a lista para ligar para um usuário:
> - **1.** - Uma lista de chamadas é carregada.
> - **2.** - O usuário escolhe uma usuário da lista para ligar.
> - **3.** - A chamada é iniciada e o caso de uso é encerrado.

##### [FA04] O usuário utiliza a lista para enviar uma mensagem para um usuário:
> - **1.** - Uma lista de chamadas é carregada.
> - **2.** - O usuário escolhe o usuário da lista.
> - **3.** - Um chat é iniciado com o usuário da lista e o caso de uso é encerrado.

**Fluxo de Exceção:**
##### FE03 - O usuário não possui chamadas pelo telegram.
> - **1.** - A lista não existe.

<br></br>

### <a name="UC04">UC04: Convidar amigos</a>

**Descrição:** Este caso de uso permite ao usuário convidar um contato do seu celular para utilizar o telegram.

**Ator principal:** Usuário.

**Pré Condições:** Conexão com a internet, estar utilizando a versão do telegram para celular e possuir contatos no celular.

**Fluxo Principal:** Este fluxo se inicia quando o usuário utiliza o botão no canto superior esquerdo referente a uma lista de opções, e nessa lista seleciona a opção 'Convidar Amigos'.
> - **1.** - Uma lista com todos os contatos do usuário que não possuem cadastro no telegram.[FA05]
> - **2.** - O usuário seleciona os contatos que ele deseja convidar e confirma.
> - **3.** - O usuário é redirecionado o aplicativo de mensagem padrão do seu celular.
> - **4.** - O caso de uso é encerrado.

**Fluxo alternativo:**
##### [FA05] O usuário compartilha em suas redes sociais:
> - **1.** - O usuário seleciona a opção 'Compartilhar Telegram...'.
> - **2.** - O usuário seleciona a rede social e é redirecionado para ela.
> - **3.** - O caso de uso é encerrado.

**Fluxo de Exceção:** Não há fluxo de exceção.

<br></br>

### <a name="UC05">UC05: Utilizar armazenamento em nuvem</a>

**Descrição:** Este caso de uso permite ao usuário armazenar dados na nuvem.

**Ator principal:** Usuário, sistema.

**Pré Condições:** Conexão com a internet, estar logado em uma conta do telegram.

**Fluxo Principal:** Este fluxo se inicia quando o usuário cria ou atualiza um dado ou envia um dado.
> - **1.** - O sistema salva esse dado na nuvem do telegram.
> - **2.** - O caso de uso é encerrado.

**Fluxo alternativo:** Não há fluxo alternativo.

**Fluxo de Exceção:** Não há fluxo de exceção.

<br></br>

### <a name="UC06">UC06: Visualizar chats</a>

**Descrição:** Este caso permite ao usuário visualizar seus chats abertos.

**Ator principal:** Usuário.

**Pré Condições:** Estar logado em uma conta do telegram.

**Fluxo Principal:** Este caso se inicia quando o usuário abre o aplicativo do telegram.
> - **1.** - Uma lista com todos os chats do usuário é aberta contendo o nome dos chats, uma foto de cada chat e a última mensagem enviada no chat.
> - **2.** - O caso a de uso é encerrado.

**Fluxo alternativo:**
###### [FA06] Este caso de uso se inicia quando o usuário faz login no aplicativo do telegram.
> - **1.** - Uma lista com todos os chats do usuário é aberta contendo o nome dos chats, uma foto de cada chat e a última mensagem enviada no chat.
> - **2.** - O caso a de uso é encerrado.

**Fluxo de Exceção:** Não há fluxo de exceção.

<br></br>

### <a name="UC07">UC07: Acessar perguntas frequentes</a>

**Descrição:** Este caso de uso permite ao usuário acessar as perguntas frequentes sobre o telegram.

**Ator principal:** Usuário.

**Pré Condições:** Conexão com a internet.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário uiliza o botão no canto superior esquerdo referente a uma lista de opções, e nessa lista seleciona a opção 'Perguntas Frequentes'.
> - **1.** - Uma lista de perguntas frequentes é aberta.
> - **2.** - O usuário seleciona uma pergunta e é redirecionado para a respectiva resposta.
> - **3.** - O caso de uso é encerrado.

**Fluxo alternativo:** Não há fluxo alternativo.

**Fluxo de Exceção:** Não há fluxo de exceção.

<br></br>

### <a name="UC08">UC08: Acessar configurações</a>

**Descrição:** Este caso de uso permite ao usuário acessar as configurações do telegram.

**Ator principal:** Usuário.

**Pré Condições:** Ter uma conta no telegram.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário utiliza o botão no canto superior esquerdo referente a uma lista de opções, e nessa lista escolhe o acesso as configurações.
> - **1.** - Uma lista de opções de configurações é aberta.
> - **2.** - O caso de uso é encerrado.

**Fluxo alternativo:** Não há fluxo alternativo.

**Fluxo de Exceção:** Não há fluxo de exceção.

<br></br>

### <a name="UC09">UC09: Gerenciar configurações de perfil</a>

**Descrição:** Este caso de uso permite ao usuário gerenciar configurações de perfil.

**Ator principal:** Usuário.

**Pré Condições:** Ter uma conta no telegram.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário acessa as configurações de info.
> - **1.** - Uma lista com as infos é aberta.
> - **2.** - O usuário seleciona o dado que deseja gerenciar.
> - **3.** - É aberto uma tela especifica para cada tipo de dado.[FA07],[FA08],[FA09]
> - **4.** - O dado é alterado.
> - **5.** - O caso de uso é encerrado.

**Fluxo alternativo:**
###### [FA07] O usuário deseja atualizar o número de telefone.
> - **1.** - Uma tela de confirmação é aberta.
> - **2.** - O confirma a alteração.[FE04]
> - **3.** - Todos os dados são movidos para o novo número.

###### [FA08] O usuário deseja atualizar o nome de usuário.
> - **1.** - Uma caixa de texto é aberta para que o nome de usuário seja editado.
> - **2.** - O usuário confirma a alteração.[FE05]

###### [FA09] O usuário deseja atualizar sua bio.
> - **1.** - Uma caixa de texto é aberta para que o nome de usuário seja editado.
> - **2.** - O usuário confirma a alteração.

**Fluxo de Exceção:**

###### [FE04] O usuário cancela a alteração de número.
> - **1.** - O cancela a alteração.
> - **2.** - O dado não é alterado.
> - **3.** - O caso de uso é encerrado.

###### [FE05] O usuário escolhe um nome de usuário invalido.
> - **1.** - A alteração não pode ser concluida.
> - **2.** - O dado não é alterado.

<br></br>

### <a name="UC10">UC10: Gerenciar configurações gerais</a>

**Descrição:** Este caso de uso permite ao usuário gerenciar configurações gerais.

**Ator principal:** Usuário.

**Pré Condições:** Ter uma conta no telegram.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário acessa configurações.
> - **1.** - Uma lista com os tipos de configurações é aberta.
> - **2.** - O usuário seleciona a configuração que deseja gerenciar.
> - **3.** - É aberto uma tela especifica para cada tipo de configuração.
> - **4.** - A configuração é gerenciada.
> - **5.** - O caso de uso é encerrado.

**Fluxo alternativo:** Não há fluxo alternativo.

**Fluxo de Exceção:** Não há fluxo exceção.

<br></br>

### <a name="UC11">UC11: Gerenciar configurações de mensagens</a>

**Descrição:** Este caso de uso permite ao usuário gerenciar configurações de mensagens.

**Ator principal:** Usuário.

**Pré Condições:** Ter uma conta no telegram.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário acessa a parte de mensagens em configurações.
> - **1.** - Uma lista com as opções é aberta.
> - **2.** - Na opção que o usuário deseja gerenciar ele pode ativar ou desativa-la.[FA10],[FA11].
> - **3.** - A configuração é ativada/desativada.
> - **4.** - O caso de uso é encerrado.

**Fluxo alternativo:**
###### [FA10] O usuário deseja gerenciar stickers.
> - **1.** - Uma tela de configuração de stickers.
> - **2.** - O usuário gerencia os stickers.
> - **3.** - O caso de uso é encerrado.

##### [FA11] O usuário deseja gerenciar o tamanho do texto.
> - **1.** - Uma lista com tamanhos é aberta.
> - **2.** - O usuário escolhe o tamanho desejado entre 12 e 30.
> - **3.** - O tamanho é alterado.
> - **4.** - O caso de uso é encerrado.

**Fluxo de Exceção:** Não há fluxo exceção.

<br></br>

### <a name="UC12">UC12: Utilizar Suporte</a>

**Descrição:** Este caso de uso permite ao usuário utilizar o suporte do telegram.

**Ator principal:** Usuário.

**Pré Condições:** Conexão com a internet, estar utilizando a versão do telegram para celular.

**Fluxo Principal:** Este fluxo se inicia quando o usuário utiliza o botão no canto superior esquerdo referente a uma lista de opções, e nessa lista seleciona a opção 'Suporte'.
> - **1.** - Uma lista com as funções de suporte do telegram é exibida.
> - **2.** - O caso de uso é encerrado.

**Fluxo Alternativo:** Não há fluxo alternativo.

**Fluxo de Exceção:** Não há fluxo de exceção.

<br></br>

### <a name="UC13">UC13: Vincular Conta</a>

**Descrição:** Este caso de uso permite ao usuário vincular uma nova conta ao telegram.

**Ator principal:** Usuário.

**Pré Condições:** Conexão com a internet, estar utilizando a versão do telegram para celular e não ter atingido o número máximo(3) de contas possíveis de se adicionar ao app para cell.

**Fluxo Principal:** Este fluxo se inicia quando o usuário utiliza o botão no canto superior esquerdo referente a uma lista de opções, e toca na foto de perfil para expandir a lista de usuários ativos no app.
> - **1.** - Uma lista com os usuários ativos do telegram no cell do usuário é exibida.
> - **2.** - O usuário seleciona a opção "Adicionar nova conta".
> - **3.** - Uma nova tela requerendo o número de telefone da conta a ser adicionada é carregada.
> - **4.** - O usuário insere o número de telefone da conta a ser vinculada. [FA12]
> - **5.** - O sistema envia um sms com um código de ativação para o número de telefone fornecido pelo usuário. [FE06]
> - **6.** - Uma nova tela requerendo o código de ativação da conta a ser adicionada é carregada.
>  - **7.** - O usuário insere o código de ativação da conta.
> - **8.** - O caso de uso é encerrado.


**Fluxo alternativo:**
###### [FA12] O usuário seleciona a opção sincronizar contatos.
> - **1.** - A checkboox sincronizar contatos é marcada.
> - **2.** - O usuário retorna ao passo 5 do fluxo principal.

**Fluxo de Exceção:**

###### [FE06] O usuário insere um número de telefone invalido.
> - **1.** - O sistema verifica que o número passado pelo usuário é invalido.
> - **2.** - O usuário é redirecionado novamente ao passo 3 do fluxo principal, para que insira um número válido.

<br></br>

### <a name="UC14">UC14: Fazer Pergunta</a>

**Descrição:** Este caso de uso permite ao usuário fazer uma pergunta ao suporte do telegram.

**Ator principal:** Usuário.

**Pré Condições:** Conexão com a internet, estar utilizando a versão do telegram para celular.

**Fluxo Principal:** Este fluxo se inicia quando o usuário seleciona a opção "Fazer uma pergunta", na lista de opções de 'Suporte'.
> - **1.** - Um modal é aberto com a seguinte mensagem "Note que o suporte do telegram é feito por voluntários. Tentaremos responder o mais rápido possível, mas pode demorar um pouco. Por favor verifique a página de perguntas frequentes do Telegram: há dicas e respostas para a maioria das perguntas.", e as seguintes opções: "Ok" e "Perguntas frequentes".[FA13]
> - **2.** - O usuário seleciona a opção "Ok".
> - **3.** - Um chat com o suporte voluntário do telegram é aberto para que o usuário possa fazer sua pergunta.
> - **4.** - O caso de uso é encerrado.

**Fluxo Alternativo:**

###### [FA13] O usuário seleciona a opção perguntas frequentes.
> - **1.** - O sistema inicia o UC07.
> - **2.** - O usuário vai direto ao passo 4 do fluxo principal.

**Fluxo de Exceção:** Não há fluxo de exceção.

<br></br>

### <a name="UC15">UC15: Acessar política de privacidade</a>

**Descrição:**  Este caso de uso permite ao usuário acessar a política de privacidade do telegram.

**Ator principal:**  Usuário.

**Pré Condições:**  Conexão com a internet.

**Fluxo Principal:**  Este caso de uso se inicia quando o usuário utiliza o botão no canto superior esquerdo referente a uma lista de opções, e nessa lista seleciona a opção 'Política de Privacidade'.

> -   **1.**  - Uma página textual com a política de privacidade do telegram é aberta.
> -   **2.**  - O caso de uso é encerrado.

**Fluxo alternativo:**  Não há fluxo alternativo.

**Fluxo de Exceção:**  Não há fluxo de exceção.

<br></br>

### <a name="UC16">UC16: Compartilhar Telegram</a>

**Descrição:** .

**Ator principal:**  Usuário.

**Pré Condições:**  Conexão com a internet.

**Fluxo Principal:** O fluxo tem inicio quando o usuário acessa no menu lateral a opção de convidar amigos.

> - **1.** - O usuário seleciona a opção 'Convidar amigos'
> - **2.** - O usuário seleciona a opção 'Compartilhar Telegram...'.
> - **3.** - O usuário seleciona a rede social e é redirecionado para ela.
> - **4.** - O caso de uso é encerrado.

**Fluxo alternativo:**  Não há fluxo alternativo.

**Fluxo de Exceção:**  Não há fluxo de exceção.

<br></br>

### <a name="UC17">UC17: Realizar Chamada</a>

**Descrição:**  Este caso de uso permite ao usuário realizar uma chamada de voz.

**Ator principal:**  Usuário.

**Pré Condições:**  Conexão com a internet e possuir o contato na sua lista.

**Fluxo Principal:**  O usuário seleciona um contato.

> -   **1.**  - O usuário seleciona o ícone de chamada.
> -   **2.**  - O  outro usuário recebe a notificação de ligação e atende a chamada.
> -   **3.**  - O caso de uso é encerrado.

**Fluxo alternativo:**

##### [FA] O usuário decide cancelar a chamada
> - **1.** - O usuário seleciona o ícone de cancelar chamada.
> - **2.** - A chamada é encerrada
**Fluxo de Exceção:**  Não há fluxo de exceção.

<br></br>

### <a name="UC18">UC18: Adicionar Contato</a>

**Descrição:**  Este caso de uso permite ao usuário adicionar contatos no Telegram.

**Ator principal:**  Usuário.

**Pré Condições:**  Conexão com a internet e conhecer o número do do seu contato.

**Fluxo Principal:**  Este caso de uso tem inicio em UC02, após visualizar o usuário seleciona no ícone de  "Adicionar Contato".

> - **1.**  - O usuário preenche os campos de "Primeiro Nome" e o  campo de "Sobrenome" é opcional seleciona um país e digita o número do contato.
> - **2.**  - E seleciona o ícone de adicionar.
> - **3.** - O caso de uso é encerrado.

**Fluxo alternativo:**  Não há fluxo alternativo.

**Fluxo de Exceção:**  Não há fluxo de exceção.

<br></br>

### <a name="UC19">UC19: Gerenciar Chats</a>

**Descrição:** Esse caso de uso permite o usuário gerenciar vários chats e conversas.

**Ator principal:** Usuário.

**Pré Condições:** Ter uma conta no telegram.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário está na tela inicial do telegram.
> - **1.** - Uma lista de chats é mostrada.
> - **2.** - O usuário pode organizar o chat[FA14],[FA15].
> - **3.** - O caso de uso é encerrado.

**Fluxo alternativo:**
###### [FA14] O deseja criar um chat.
> - **1.** - Seleciona o botão de opções.
> - **2.** - Clica para iniciar o chat.

##### [FA15] O usuário deseja mutar o chat
> - **1.** - O usuário seleciona o chat.
> - **2.** - clica na opção de silenciar
> - **3.** - Escolhe o período

**Fluxo de Exceção:** Não há fluxo exceção.

<br><br>

### <a name="UC20">UC20: Abrir chat</a>

**Descrição:** Esse caso de uso descreve o fluxo para abrir um chat.

**Ator principal:** Usuário.

**Pré Condições:** Ter uma conta no telegram.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário está na tela inicial do telegram.
> - **1.** - Clica na caixa de algum chat [FA16].
> - **2.** - O chat é aberto.
> - **3.** - O caso de uso é encerrado.

**Fluxo alternativo:**
###### [FA16] Clicar na notificação do chat.
> - **1.** - A notificação aparece para o usuário.
> - **2.** - Clica para abrir o chat.

**Fluxo de Exceção:** Não há fluxo exceção.

<br></br>

### <a name="UC21">UC21: Criar chat secreto</a>

**Descrição:** Esse caso de uso descreve o fluxo para criar um chat secreto

**Ator principal:** Usuário.

**Pré Condições:** Ter uma conta no telegram.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário está na tela inicial do telegram.
> - **1.** - Seleciona opção de criar um chat secreto.
> - **2.** - Seleciona a pessoa com quem deseja criar o chat.
> - **3.** - O chat é criado
> - **4.** - O caso de uso é encerrado.

**Fluxo alternativo:** Não há fluxo alternativo

**Fluxo de Exceção:** Não há fluxo exceção.

<br></br>

### <a name="UC22">UC22: Criar Grupo</a>

**Descrição:** Este caso de uso permite ao usuário criar um grupo.

**Ator principal:** Usuário.

**Pré Condições:** Uma conta no Telegram, conexão com a internet, ter bateria no dispositivo e um contato adicionado na aplicação.

**Fluxo Principal:** Este caso de uso se inicia quando abre a aplicação.

> - **1.** - O usuário escolhe a opção "Novo Grupo".
> - **2.** - O usuário seleciona o contato.
> - **3.** - O usuário escolhe o nome do grupo.
> - **4.** - O usuário clica no botão de confirmar.
> - **5.** - O caso de uso é encerrado.

**Fluxo Alternativo:** Não há fluxo alternativo

**Condições posteriores:** O grupo é criado.

<br></br>

### <a name="UC23">UC23: Criar Canal</a>

**Descrição:** Este caso de uso permite ao usuário criar um canal.

**Ator principal:** Usuário.

**Pré Condições:** Uma conta no Telegrma, conexão com a internet e ter bateria no dispositivo.

**Fluxo Principal:** Este caso de uso se inicia quando abre a aplicação.
.
> - **1.** - O usuário escolhe a opção "Criar Canal".
> - **2.** - O usuário define o nome do canal.
> - **3.** - O usuário define se o canal é público ou privado.
> - **4.** - O usuário seleciona um contato.
> - **5.** - O usuário clica na opção de confirmar.
> - **6.** - O caso de uso é encerrado.

**Fluxo Alternativo:**
##### [FA17] O usuário não seleciona um contato:
> - **1.** - O canal é criado apenas com o usuário como único membro.
##### [FA18] O usuário seleciona a opção de canal público:
> - **1.** - O usuário define um link de convite.
> - **2.** - O caso de uso continua na etapa do fluxo principal.

**Condições posteriores:** O canal é criado.

<br></br>

### <a name="UC24">UC24: Gerenciar Chat</a>

**Descrição:** Este caso de uso permite ao usuário gerenciar um chat.

**Ator principal:** Usuário.

**Pré Condições:** Uma conta no Telegram, conexão com a internet, ter bateria no dispositivo e ter algum chat aberto.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário abre um chat.
> - **1.** - O usuário clica no botão de opções.
> - **2.** - Uma lista com as funções do chat são abertas.
> - **3.** - O usuário seleciona a função que deseja realizar.
> - **4.** - É aberto uma tela especifica para cada tipo de opção.
> - **5.** - A função é executada.
> - **6.** - O caso de uso é encerrado.

**Fluxo Alternativo:** Não há fluxo alternativo.

**Condições posteriores:** O chat é gerenciado.


### <a name="UC25">UC25: Gerenciar Grupo</a>

**Descrição:** Este caso de uso permite ao usuário gerenciar um grupo.

**Ator principal:** Usuário.

**Pré Condições:** Uma conta no Telegram, conexão com a internet, ter bateria no dispositivo e ter algum grupo criado.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário abre um grupo.
> - **1.** - O usuário clica no botão de opções.
> - **2.** - Uma lista com as funções do chat são abertas.
> - **3.** - O usuário seleciona a função que deseja realizar.
> - **4.** - É aberto uma tela especifica para cada tipo de opção.
> - **5.** - A função é executada.
> - **6.** - O caso de uso é encerrado.

**Fluxo Alternativo:** Não há fluxo alternativo.

**Condições posteriores:** O grupo é gerenciado.


### <a name="UC26">UC26: Gerenciar Canal</a>

**Descrição:** Este caso de uso permite ao usuário gerenciar um canal.

**Ator principal:** Usuário.

**Pré Condições:** Uma conta no Telegram, conexão com a internet, ter bateria no dispositivo e ter algum canal criado.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário abre um canal.
> - **1.** - O usuário clica no botão de opções.
> - **2.** - Uma lista com as funções do chat são abertas.
> - **3.** - O usuário seleciona a função que deseja realizar.
> - **4.** - É aberto uma tela especifica para cada tipo de opção.
> - **5.** - A função é executada.
> - **6.** - O caso de uso é encerrado.

**Fluxo Alternativo:** Não há fluxo alternativo.

**Condições posteriores:** O canal é gerenciado.


### <a name="UC27">UC27: Gerenciar Chat Secreto</a>

**Descrição:** Este caso de uso permite ao usuário gerenciar um chat secreto.

**Ator principal:** Usuário.

**Pré Condições:** Uma conta no Telegram, conexão com a internet, ter bateria no dispositivo e ter algum chat secreto aberto.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário abre um chat secreto.
> - **1.** - O usuário clica no botão de opções.
> - **2.** - Uma lista com as funções do chat são abertas.
> - **3.** - O usuário seleciona a função que deseja realizar.
> - **4.** - É aberto uma tela especifica para cada tipo de opção.
> - **5.** - A função é executada.
> - **6.** - O caso de uso é encerrado.

**Fluxo Alternativo:** Não há fluxo alternativo.

**Condições posteriores:** O chat secreto é gerenciado.

<br><br>


## <a name="esp-abrir-chat">Especificações de casos de uso de abrir chat</a>

### <a name="UC28">UC28: Abrir chat</a>

**Descrição:** Este caso de uso permite o usuário acessar acessar um chat privado ou de grupo.

**Ator principal:** Usuário.

**Pré Condições:** Conexão com a internet, existir um chat para ser aberto.

**Fluxo Principal:**  Este caso de uso inicia quando o usuário abre um chat no histórico de conversas.
> - **1.** - O usuário seleciona o chat no histórico.[FE08]
> - **2.** - O chat é aberto.
> - **3.** -  O caso de uso é encerrado.

**Fluxo Alternativo:**

##### [FA19] O usuário abre um chat pela lista de contatos:
> - **1.** - O usuário abre a lista de contatos.[FE07].
> - **2.** - O usuário seleciona o contato.
> - **3.** - O chat é aberto.
> - **4.** - O caso de uso é encerrado.

**Fluxo de Exceção:**

##### FE07 - O usuário não possui um contato.
> - **1.** - O sistema abre uma lista vazia.
##### FE08 - O usuário não possui um histórico de conversas.
> - **1.** - O sistema não carrega o histórico.
> - **2.** - Para abrir um chat necessita acessar os contatos.

**Condições posteriores:** Condições posteriores: O usuário pode enviar e ler mensagens.

### <a name="UC29">UC29: Enviar mensagem de texto</a>

**Descrição:** Este caso de uso permite o usuário enviar uma mensagem de texto em um chat.

**Ator principal:** Usuário.

**Pré Condições:** Existir um chat, Conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:**  Este caso de uso se inicia quando o usuário abre um chat.
> - **1.** - Uma caixa de texto é aberta com um marcador identificando onde está o cursor de onde o texto será inserido.
> - **2.** - O usuário clica na caixa de texto.
> - **3.** - Um teclado é aberto.
> - **4.** - O usuário digita o texto.
> - **5.** - O usuário envia o texto.
> - **6.** - O caso de uso é encerrado.

**Fluxo Alternativo:**

##### [FA20] O usuário envia uma mensagem copiada:
> - **1.** - O usuário clica na caixa de texto.
> - **2.** - O usuário pressiona a caixa de texto.
> - **3.** - O usuário acessa sua área de transferência.[FE09].
> - **4.** - O usuário escolhe um texto da área de transferência.
> - **5.** - O usuário envia o texto.
> - **6.** - O caso de uso é encerrado.

**Fluxo de Exceção:**

##### FE09 - O usuário não possui mensagens copiadas.
> - **1.** -  A área de transferência está vazia.

**Condições posteriores:** Condições posteriores: A mensagem é enviada.

### <a name="UC30">UC30: Enviar localização</a>

**Descrição:** Este caso de uso permite ao usuário enviar uma localização.

**Ator principal:** Usuário.

**Pré Condições:** Existir um chat, Conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:**   Este caso de uso se inicia quando o usuário utiliza o símbolo de um clip e depois a opção de localização.
> - **1.** - O usuário aperta o botão da localização.
> - **2.** - A localização atual é carregada.[FE10].
> - **3.** - O usuário envia a localização.
> - **4.** -  O caso de uso é encerrado.

**Fluxo Alternativo:**

##### [FA21] O usuário envia a localização em tempo real:
> - **1.** - O usuário aperta o botão da localização.
> - **2.** - A localização atual é carregada[FE10]
> - **3.** - O usuário envia a localização em tempo real.
> - **4.** - O caso de uso é encerrado.

**Fluxo de Exceção:**

##### FE10 - O dispositivo não possui acesso aos mapas..
> - **1.** -  O mapa não é carregado.

**Condições posteriores:** A localização é enviada.

### <a name="UC31">UC31: Enviar áudio</a>

**Descrição:** Este caso de uso permite ao usuário enviar uma mensagem de voz.

**Ator principal:** Usuário.

**Pré Condições:** Existir um chat, existir um microfone , conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário utiliza o símbolo de um microfone.
> - **1.** - O usuário pressiona o microfone.
> - **2.** - O áudio começa a ser gravado.[FE11]
> - **3.** - O usuário para de pressionar o microfone..
> - **4.** - O áudio é enviado.
> - **5.** - O caso de uso é encerrado.

**Fluxo de Exceção:**

##### FE11 - O usuário cancela o áudio.
> - **1.** -  O usuário arrasta o microfone para á esquerda.
> - **2.** - O áudio é excluido.

**Condições posteriores:** O áudio é enviado.

### <a name="UC32">UC32: Enviar Imagem</a>

**Descrição:** Este caso de uso permite ao usuário enviar uma imagem.

**Ator principal:** Usuário.

**Pré Condições:** Existir um chat, conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário utiliza o símbolo de um clip.
> - **1.** - O usuário entra na galeria.
> - **2.** - O usuário escolhe a foto.
> - **3.** - O usuário pode editar a foto..
> - **4.** - O usuário envia a foto.
> - **5.** - O caso de uso é encerrado.

**Fluxo Alternativo:**
##### [FA22] O usuário seleciona a câmera:
> - **1.** - O usuário tira uma foto[FE12].
> - **2.** - O usuário pode editar a foto..
> - **3.** - O usuário envia a foto.
> - **4.** - O caso de uso é encerrado.

**Fluxo de Exceção:**

##### FE12 - A foto tirada não agradou o usuário.
> - **1.** - O usuário volta para a câmera, a foto é excluída e uma nova foto é tirada.
> - **2.** - O caso de uso é encerrado.

**Condições posteriores:** A foto é enviada.

### <a name="UC33">UC33: Compartilhar contato</a>

**Descrição:** Este caso de uso permite ao usuário compartilhar um contato.

**Ator principal:** Usuário.

**Pré Condições:**  Existir um chat, existir um contato, conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:**  Este caso de uso se inicia quando o usuário utiliza o símbolo de um clip e em seguida a imagem de um contato.

> - **1.** - Uma lista com os contatos é aberta.
> - **2.** -O usuário escolhe o contato.
> - **3.** - O contato é enviado.
> - **4.** - O caso de uso é encerrado.

**Condições posteriores:** O contato é enviado.

### <a name="UC34">UC34: Enviar música</a>

**Descrição:** Este caso de uso permite ao usuário enviar uma música.

**Ator principal:** Usuário.

**Pré Condições:**  Existir um chat, existir uma música, conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:**  Este caso de uso se inicia quando o usuário utiliza o símbolo de um clip e em seguida de um fone de ouvido.

> - **1.** - É carregado uma lista com arquivos de áudio.
> - **2.** - O usuário escolhe o arquivo de áudio.
> - **3.** - O usuário envia o áudio.
> - **4.** - O caso de uso é encerrado.

**Condições posteriores:** O contato é enviado.

### <a name="UC35">UC35: Enviar Video</a>

**Descrição:** Este caso de uso permite ao usuário enviar um video.

**Ator principal:** Usuário.

**Pré Condições:** Existir um chat, conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário utiliza o símbolo de um clip.
> - **1.** - O usuário entra na galeria.
> - **2.** - O usuário escolhe o video.
> - **3.** - O usuário pode editar o video.
> - **4.** - O usuário envia o video.
> - **5.** - O caso de uso é encerrado.

**Fluxo Alternativo:**
##### [FA23] O usuário seleciona a câmera:
> - **1.** - O usuário grava um video[FE13].
> - **2.** - O usuário pode editar o video.
> - **3.** - O usuário envia o video.
> - **4.** - O caso de uso é encerrado.

**Fluxo de Exceção:**

##### FE13 - O video gravado não agradou o usuário.
> - **1.** - O usuário volta para a câmera, o video é excluída e um novo video é gravado.
> - **2.** - O caso de uso é encerrado.

**Condições posteriores:** O vídeo é enviado.

### <a name="UC36">UC36: Enviar arquivo</a>
**Descrição:** Este caso de uso permite ao usuário enviar um arquivo.

**Ator principal:** Usuário.

**Pré Condições:** Existir um chat, existir um arquivo, conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário utiliza o símbolo de um clip e em seguida a opção de enviar um arquivo.
> - **1.** - É carregado uma lista de arquivos recentes.
> - **2.** - O usuário escolhe o arquivo.
> - **3.** - O usuário envia o arquivo.
> - **4.** - O caso de uso é encerrado.

**Condições posteriores:** O arquivo é enviado.

### <a name="UC37">UC37: Stickers e emoticons</a>

**Descrição:** Este caso de uso permite ao usuário enviar um sticker ou emoticon.

**Ator principal:** Usuário.

**Pré Condições:** Existir um chat, conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário utiliza o símbolo de um emoticon.
.
> - **1.** - O usuário faz a opção de enviar um sticker ou um emoticon.
> - **2.** - É carregado uma lista com os strickers ou emoticons.
> - **3.** - O usuário escolhe o sticker ou emoticon.
> - **4.** - O usuário envia o sticker ou emoticon.
> - **5.** - O caso de uso é encerrado.

**Fluxo Alternativo:**
##### [FA24] O usuário adiciona texto junto com o emoticon:
> - **1.** - O usuário escreve uma mensagem.
> - **2.** - O usuário escolhe um emoticon.
> - **3.** - O usuário envia a mensagem.
> - **4.** - O caso de uso é encerrado.

**Condições posteriores:** O sticker ou emoticon é enviado.

### <a name="UC38">UC38: Visualizar mensagens</a>

**Descrição:** Este caso de uso permite ao usuário visualizar o histórico de mensagem de um chat.

**Ator principal:** Usuário.

**Pré Condições:** Existir um chat, conexão com internet e ter bateria no dispositivo.

**Fluxo Principal:** Este caso de uso se inicia quando o usuário abre um chat.
.
> - **1.** - O historico de mensagens é carregado.
> - **2.** - O caso de uso é encerrado.

**Fluxo Alternativo:**
##### [FA25] Não existe um histórico:
> - **1.** - Aparece uma mensagem informando que não existe mensagens naquele chat.
> - **2.** - O caso de uso é encerrado.

**Condições posteriores:** O histórico pode ser lido.
