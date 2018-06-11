### Histórico

|Data|Descrição|Autor|
|----|---------|-----|
|08/04/18|Inserindo cenários|Cleber Júnior, Felipe Borges, Lucas Pereira|
|09/04/18|Inserindo cenários|Cleber Júnior, Lucas Pereira|
|11/04/18|Inserindo cenários|Cleber Júnior, Lucas Pereira|
|23/05/18|Inserindo cenário adicionando o bot|Felipe Borges de Souza Chaves|
|10/05/18|Sumário adicionado|Mateus Nóbrega|
|10/05/18|Modificando Introdução|Hiroshi|

<br></br>

## Sumário
1. [Introdução](#1-introdução)
2. [Cenários](#2-cenários)
* 2.1 [Abrir um chat secreto](#21-abrir-um-chat-secreto)
* 2.2 [Adicionar à lista negra](#22-adicionar-à-lista-negra)
* 2.3 [Adicionar um bot](#23-adicionar-um-bot)
* 2.4 [Apagar contato](#24-apagar-contato)
* 2.5 [Conversar com contato](#25-conversar-com-contato)
* 2.6 [Conviar amigos](#26-convidar-amigos)
* 2.7 [Convidar para o grupo via link](#27-convidar-para-o-grupo-via-link)
* 2.8 [Criar supergrupo](#28-criar-supergrupo)
* 2.9 [Criar canal](#29-criar-canal)
* 2.10 [Criar grupo](#210-criar-grupo)
* 2.11 [Criar um bot](#211-criar-um-bot)
* 2.12 [Definir papel de parede](#212-definir-papel-de-parede)
* 2.13 [Enviar arquivos](#213-enviar-arquivos)
* 2.14 [Enviar áudio](#214-enviar-áudio)
* 2.15 [Enviar sticker](#215-enviar-sticker)
* 2.16 [Fixar mensagem](#216-fixar-mensagem)
* 2.17 [Ligar para um contato](#217-ligar-para-um-contato)
* 2.18 [Limpar histórico de mensagens](#218-limpar-historico)
* 2.19 [Notificações](#219-notificações)
* 2.20 [Realizar chamada de vídeo com um contato](#220-realizar-chamada)
* 2.21 [Sair de grupo, supergrupo ou canal](#221-sair-de-chat)
* 2.22 [Selecionar timer de autodestruição de mensagem em um chat secreto](#222-selecionar-timer)
* 2.23 [Trocar foto de perfil](#223-trocar-foto-de-perfil)
* 2.24 [Validar ao logar em um novo aparelho](#224-validar)


<br></br>

## 1. Introdução

Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas. Assim como elicitar a parte comportamental do software, sua dinâmica e/ou seu fluxo. Segundo definição do dicionário Aurélio, o termo “cenário” significa: “Lugar onde ocorre algum fato, ou onde decorre a ação, ou parte da ação, de uma peça, romance, filme, etc”.


Os cenários têm como foco as atividades que as pessoas realizam nas organizações possibilitando uma perspectiva mais ampla dos problemas atuais onde o sistema será inserido, explicando porque ele é necessário. Eles proporcionam um desenvolvimento orientado a tarefas possibilitando maior usabilidade do sistema[1].

## 2. Cenários

#### 2.1 Abrir um chat secreto

|**Título:**|abrir um chat secreto|
|:---------:|:--------------------|
|**Objetivo:**|Descrever o fluxo de um [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) abrindo um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) secreto para conversar com um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato)|
|**Contexto:**|Estar logado.<br/> Estar [conectado](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#online) a internet.<br/> Ter o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).
|**Atores:**|Usuários|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado no dispositivo que o [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) estiver utilizando.|
|**Exceção:**|A internet cair.<br/> O dispositivo desligar.|
|**Episódios:**|Localizar o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) em sua lista de contatos.<br/>Acessar o [perfil](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#perfil) do [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).<br/> Clicar na opção iniciar [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) secreto.<br/> Conversar com o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|

#### 2.2 Adicionar à lista negra

|**Título:**|adicionar à lista negra|
|:---------:|:----------------------|
|**Objetivo:**|Adicionar um [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) à [lista negra](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#lista-negra)|
|**Contexto:**|Ser [administrador](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#administrador) do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Ter acesso ao aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Exceção:**||
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).<br/> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) entra nas configurações do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br/> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em [lista negra](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#lista-negra).<br/> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em banir [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio).<br/> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) e confirma.|

#### 2.3 Adicionar um bot

|**Título:**|adicionar um bot|
|:---------:|:---------------|
|**Objetivo:**|Descrever os passos necessários para adicionar um [bot](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#bot) em um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Contexto:**|Ser [administrador](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#administrador) do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Atores:**|Qualquer [administrador](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#administrador) do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o procedimento|
|**Episódios:**|O [administrador](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#administrador) adiciona o [bot](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#bot) no [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> **Restrição:** Ele precisa saber o [username](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#nome-de-usu%C3%A1rio) do [bot](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#bot).<br></br> Após isso ele precisa [digitar](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#teclar) os comandos para configurar as atividades do [bot](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#bot).|

#### 2.4 Apagar contato

|**Título:**|apagar contato|
|:---------:|:-------------|
|**Objetivo:**|Apagar um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato)|
|**Contexto:**|Ter algum [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para apagar|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**||
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em apagar e confirma.|

#### 2.5 Conversar com contato

|**Título:**|conversar com contato|
|:---------:|:--------------------|
|**Objetivo:**|Descrever o fluxo de uma conversa entre dois usuários|
|**Contexto:**|Ter acessoa à internet|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o envio da mensagem|
|**Episódios:**|Um [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona outro e clica em seu ícone para iniciar a conversa.<br></br> O outro [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) recebe uma [notificação](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#notifica%C3%A7%C3%A3o) em seu telefone.<br></br> Cada [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) pode escrever mensagens um para o outro nessa conversa.|

#### 2.6 Convidar amigos

|**Título:**|convidar amigos|
|:---------:|:---------------|
|**Objetivo:**|Convidar amigos que não utilizam o [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Contexto:**|Ter acesso à internet.<br></br> Estar logado no [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).<br></br> Ter um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) que não utiliza o [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Acesso ao aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).<br></br> Amigos para convidar para o [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o processo|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu lateral.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção convidar amigos.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona os amigos que ele quer convidar e confirma.|

#### 2.7 Convidar para o grupo via link

|**Título:**|convidar para o grupo via link|
|:---------:|:-----------------------------|
|**Objetivo:**|Criar [links](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#link) para que [usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) possam ingressar em [grupos](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Contexto:**|Ter acesso à internet.<br></br> Ser membro do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) convidado não possuir [cadastro](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#cadastro) no [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br>O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção adicionar membro.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção convidar para o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo) via [link](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#link).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) envia o [link](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#link) gerado para quem quiser convidar.|

#### 2.8 Criar supergrupo

|**Título:**|criar supergrupo|
|:---------:|:-----------------|
|**Objetivo:**|Criar um [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) para conseguir se comunicar com uma grande quantidade de [usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) ao mesmo tempo|
|**Contexto:**|Ter acesso à internet.<br></br> Ter pelo menos um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não ter nenhum [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para compor o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> Tentar acrescentar mais que cem mil [usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) ao [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo).|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em criar [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona os contatos para compor o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> **Restrição:** Pode-se selecionar até 200 [usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) confirma a opção de criar [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção converter a [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo).|

#### 2.9 Criar canal

|**Título:**|criar canal|
|:---------:|:----------|
|**Objetivo:**|Criar um [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal) de comunicação para conseguir enviar informação para usuários em grande escala|
|**Contexto:**|Ter acesso à internet.<br></br> Ter pelo menos um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não ter nenhum [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para compor o [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal)|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em criar [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona os contatos para compor o [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) confirma a opção de criar [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).|

#### 2.10 Criar grupo

|**Título:**|criar grupo|
|:---------:|:----------|
|**Objetivo:**|Criar um [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo) para me comunicar com mais de um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) ao mesmo tempo|
|**Contexto:**|Ter acesso à internet.<br></br> Ter pelo menos um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não ter nenhum [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para compor o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em [criar grupos](https://github.com/QueroMais/QueroMaisConversa/wiki/Cen%C3%A1rios#criar-grupo).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona os [contatos](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para compor o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> **Restrição:** Pode-se selecionar até 200 membros.|

#### 2.11 Criar um bot

|**Título:**|Adicionando um bot ao telegram|
|:---------:|:-----------------------------|
|**Objetivo:**|Descrever o fluxo de criar um bot|
|**Contexto:**|Desenvolver um bot|
|**Atores:**|Desenvolvedor e bot API telegram|
|**Recursos:**|Desenvolver o código do bot <br></br> Registrar o bot no bot API <br></br> Disponibilizar para o usuário os serviços do bot|
|**Exceção:**|O desenvolvedor deve registrar o bot no telegram API|

#### 2.12 Definir papel de parede

|**Título:**|definir papel de parede|
|:---------:|:----------------------|
|**Objetivo:**|Definir [papel de parede](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#papel-de-parede) para um [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo) específico|
|**Contexto:**|Ter acesso à internet.<br></br> Ter uma imagem para definir como [papel de parede](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#papel-de-parede).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não possuir uma imagem para definir|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona um [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica na opção definir [papel de parede](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#papel-de-parede).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a imagem de [papel de parede](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#papel-de-parede) e confirma.|

#### 2.13 Enviar arquivos

|**Título:**|enviar arquivos|
|:---------:|:--------------|
|**Objetivo:**|Enviar arquivos de qualquer tipo de extensão|
|**Contexto:**|Ter acesso à internet.<br></br> Possuir um arquivo para enviar.|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o envio do arquivo|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) que ele deseja enviar o arquivo.<br></br> **Restrição:** O [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) pode ser um [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo), [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal) ou um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica na opção de enviar arquivo.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o tipo de arquivo desejado.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o arquivo.<br></br>O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em enviar arquivo.|

#### 2.14 Enviar áudio 

|**Título:**|enviar áudio|
|:---------:|:-----------|
|**Objetivo:**|Enviar uma mensagem de voz para um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato), [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal)|
|**Contexto:**|Estar [conectado](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#online) à internet.|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o envio da mensagem de voz|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo), [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal) ou [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) que ele deseje enviar o [áudio](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#%C3%81udio).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) pressiona o botão de enviar [áudio](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#%C3%81udio) e continua pressionando até finalizar a mensagem.<br></br> Ao soltar o botão de enviar [áudio](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#%C3%81udio) a mensagem será enviada automaticamente.|

#### 2.15 Enviar sticker

|**Título:**|enviar sticker|
|:---------:|:-------------|
|**Objetivo:**|Enviar [sticker](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#sticker) para um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato), [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal)|
|**Contexto:**|Estar [conectado](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#online) à internet|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o envio do [sticker](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#sticker)|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) que ele deseje enviar o [sticker](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#sticker).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no ícone do [sticker](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#sticker).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona um [sticker](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#sticker).|

#### 2.16 Fixar mensagem

|**Título:**|fixar mensagem|
|:---------:|:---------------|
|**Objetivo:**|Fixar mensagem para destacá-la aos demais membros|
|**Contexto:**|Ter acesso à internet.<br></br> Ter recebido ou enviado alguma mensagem.|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não existirem mensagens enviadas antes|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat).<br></br> **Restrição:** O [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) pode ser um [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo), [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal) ou um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona uma mensagem que ele queira fixar.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em fixar mensagem.|

#### 2.17 Ligar para um contato

|**Título:**|ligar para um contato|
|:---------:|:--------------------|
|**Objetivo:**|Descrever como será feito a chamada no [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Contexto:**||Estar [conectado](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#online) à internet.<br></br> Possuir o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para um versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o procedimento.|
|**Episódios:**|Clica na área de [contatos](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).<br></br> **Restrição:** Necessita ter o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) adicionado antes.<br></br> Seleciona o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para o qual quer ligar.<br></br> Clica na descrição ou menu de opções e depois clica no ícone para iniciar a chamada com o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|

#### <a name="218-limpar-historico">2.18 Limpar histórico de mensagens</a>

|**Título:**|limpar histórico de mensagens|
|:---------:|:----------------------------|
|**Objetivo:**|Limpar histórico de mensagens de um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat)|
|**Contexto:**|Ter conversas em um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat)|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Ter acesso ao aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Exceção:**||
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clina no menu.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção limpar histórico e confirma.|

#### 2.19 
Notificações

|**Título:**|notificações|
|:---------:|:-----------|
|**Objetivo:**|Definir o fluxo de uma [notificação](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#notifica%C3%A7%C3%A3o)|
|**Contexto:**|Ter acesso à internet.<br></br> Ter o aplicativo instalado.<br></br> Ter recebido alguma mensagem.|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não ter acesso à internet|
|**Episódios:**|Entrar em um [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal) ou [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo).<br></br> Receber notificações de algum [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal) ou [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo).<br></br> **Restrição:** Para cada tipo de [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) existe um nível de [notificação](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#notifica%C3%A7%C3%A3o) diferente.|

#### <a name="220-realizar-chamada">2.20 Realizar chamada de vídeo com um contato</a>

|**Título:**|realizar chamada de vídeo com um contato|
|:---------:|:---------------------------------------|
|**Objetivo:**|Descrever como é realizada uma chamada de vídeo no [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).|
|**Contexto:**|Estar [conectado](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#online) a internet.<br></br> Possuir o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Celular com [câmera](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#c%C3%A2mera) e o aplicativo [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado.|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o procedimento.<br></br> A bateria do celular acabar durante o procedimento.|
|**Episódios:**|Clica na área de [contatos](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).<br></br> Seleciona o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) com que deseja realizar chamada de vídeo.<br></br> Clica na descrição ou menu de opções.<br></br> Clica no ícone para de iniciar chamada de vídeo com o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|

#### <a name="221-sair-de-chat">2.21 Sair de grupo, supergrupo ou canal</a>

|**Título:**|sair de grupo, supergrupo ou canal|
|:---------:|:---------------------------------|
|**Objetivo:**|Sair de um [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal)|
|**Contexto:**|Ter acesso à internet.<br></br> Estar em algum [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal)|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|	Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**||
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona algum [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção sair do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).|

#### <a name="222-selecionar-timer">2.22 Selecionar timer de autodestruição de mensagem em um chat secreto</a>

|**Título:**|selecionar timer de autodestruição de mensagem em um chat secreto|
|:---------:|:-----------------------------|
|**Objetivo:**|Descrever o fluxo de um [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) definindo o tempo de autodestruição de uma mensagem em um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) secreto.|
|**Contexto:**|Estar logado.<br></br> Ter o [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) secreto.|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado, na plataforma que o usuário estiver utilizando.|
|**Exceção:**|Dispositivo que o [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) estiver utilizando desligar.|
|**Episódios:**|Abrir menu de opções do [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) secreto.<br></br> Selecionar opção definir [timer](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#timer) de autodestruição.<br></br> Selecionar [timer](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#timer) de autodestruição dentre as opções disponíveis.|

#### 2.23 Trocar foto de perfil

|**Título:**|trocar foto de perfil|
|:---------:|:--------------------|
|**Objetivo:**|Definir uma nova [foto de perfil](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#foto-de-perfil) do [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Contexto:**|Ter acesso à internet.<br></br> Ter uma imagem para definir como [foto de perfil](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#foto-de-perfil).|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [Telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade.<br></br> Imagem.|
|**Exceção:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) não possuir uma imagem para definir como [foto de perfil](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#foto-de-perfil).<br></br> A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o procedimento.|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em configurações.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no ícone de definir [foto de perfil](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#foto-de-perfil).<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona uma imagem e confirma.|

#### <a name="224-validar">2.24 Validar ao logar em um novo aparelho</a>

|**Título:**|validar ao logar em um novo aparelho|
|:---------:|:-----------------------------------|
|**Objetivo:**|Validar em duas etapas ao [logar](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#logar) em um novo aparelho através de outro aparelho já logado|
|**Contexto:**|Não estar logado no novo aparelho.<br></br> Ter acesso a um aparelho logado na conta desejada.<br></br> Os dois aparelhos conectados à internet.|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aparelho com acesso à internet|
|**Exceção:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) não possuir um número de telefone|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) abre o aplicativo na plataforma desejada.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) insere o número do telefone.<br></br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) insere o código recebido em um aparelho logado.<br></br> **Restrição:** Caso esteja logando em um celular o [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) receberá o código por [sms](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#sms).|

### Referências
[1]Pressman R. Engenharia de Software - 6a edição - McGraw-Hill Interamericana do Brasil.