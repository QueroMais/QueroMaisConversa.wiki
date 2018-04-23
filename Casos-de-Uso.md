### Histórico

|Data|Descrição|Autor|
|-|-|-|
|17/04/18|Criação do documento |Cleber Júnior|

## Geral:

## Diagrama Geral:

![geral](img/casos_de_uso/Geral.png)

## Especificações de casos de uso


### UC01: Fazer login
----------------------------------
**Descrição:** Este caso de uso permite o usuário acessar sua conta através de um login.

**Ator principal:** Usuário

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


### UC02: Visualizar contatos
--------------------------------

**Descrição:** Este caso de uso permite o usuário o acesso aos contatos existentes no seu celular pelo aplicativo do telegram.

**Pré condições:** Existir contatos na memória do celular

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

### UC03: Visualizar chamadas recentes:
--------------------------------------
**Descrição:** Este caso de uso permite ao usuário visualizar uma lista com o histórico de chamadas realizadas no aplicativo.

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
	FE03 - O usuário não possui chamadas pelo telegram.
		1- A lista não existe.

## Abrir chat:

### Diagrama Abrir chat:
![Abrir chat](img/casos_de_uso/Abrir_chat.png)

