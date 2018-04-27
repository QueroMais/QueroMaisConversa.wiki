### Histórico

|Data|Descrição|Autor|
|----|---------|-----|
|08/04/18|Inserindo cenários|Cleber Júnior, Felipe Borges, Lucas Pereira|
|09/04/18|Inserindo cenários|Cleber Júnior, Lucas Pereira|
|11/04/18|Inserindo cenários|Cleber Júnior, Lucas Pereira|

<br></br>

### Introdução

Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas. Assim como elicitar a parte comportamental do software, sua dinâmica e/ou seu fluxo.


## Cenários

#### Abrir um chat secreto

|**Título:**|abrir um chat secreto|
|:---------:|:--------------------|
|**Objetivo:**|Descrever o fluxo de um [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) abrindo um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) secreto para conversar com um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato)|
|**Contexto:**|Estar logado.<br/> Estar [conectado](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#online) a internet.<br/> Ter o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).
|**Atores:**|Usuários|
|**Recursos:**|Aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado no dispositivo que o [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) estiver utilizando.|
|**Exceção:**|A internet cair.<br/> O dispositivo desligar.|
|**Episódios:**|Localizar o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) em sua lista de contatos.<br/>Acessar o [perfil](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#perfil) do [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).<br/> Clicar na opção iniciar [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) secreto.<br/> Conversar com o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|

#### Adicionar à lista negra

|**Título:**|adicionar à lista negra|
|:---------:|:----------------------|
|**Objetivo:**|Adicionar um [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) à [lista negra](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#lista-negra)|
|**Contexto:**|Ser [administrador](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#administrador) do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Ter acesso ao aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Exceção:**||
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).<br/> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) entra nas configurações do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br/> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em [lista negra](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#lista-negra).<br/> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em banir [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio).<br/> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) e confirma.|

#### Adicionar um bot

|**Título:**|adicionar um bot|
|:---------:|:---------------|
|**Objetivo:**|Descrever os passos necessários para adicionar um [bot](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#bot) em um [chat](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#chat) do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Contexto:**|Ser [administrador](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#administrador) do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Atores:**|Qualquer [administrador](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#administrador) do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Recursos:**|Aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o procedimento|
|**Episódios:**|O [administrador](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#administrador) adiciona o [bot](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#bot) no [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br> **Restrição:** Ele precisa saber o [username](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#nome-de-usu%C3%A1rio) do [bot](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#bot).<br> Após isso ele precisa [digitar](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#teclar) os comandos para configurar as atividades do [bot](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#bot).|

#### Apagar contato

|**Título:**|apagar contato|
|:---------:|:-------------|
|**Objetivo:**|Apagar um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato)|
|**Contexto:**|Ter algum [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para apagar|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**||
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em apagar e confirma.|

#### Conversar com contato

|**Título:**|conversar com contato|
|:---------:|:--------------------|
|**Objetivo:**|Descrever o fluxo de uma conversa entre dois usuários|
|**Contexto:**|Ter acessoa à internet|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o envio da mensagem|
|**Episódios:**|Um [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona outro e clica em seu ícone para iniciar a conversa.<br> O outro [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) recebe uma [notificação](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#notifica%C3%A7%C3%A3o) em seu telefone.<br> Cada [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) pode escrever mensagens um para o outro nessa conversa.|

#### Convidar amigos

|**Título:**|convidar amigos|
|:---------:|:---------------|
|**Objetivo:**|Convidar amigos que não utilizam o [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Contexto:**|Ter acesso à internet.<br> Estar logado no [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).<br> Ter um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) que não utiliza o [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Acesso ao aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).<br> Amigos para convidar para o [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram).|
|**Exceção:**|A [internet cair](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#internet-cair) durante o processo|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu lateral.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção convidar amigos.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona os amigos que ele quer convidar e confirma.|

#### Convidar para o grupo via link

|**Título:**|convidar para o grupo via link|
|:---------:|:-----------------------------|
|**Objetivo:**|Criar [links](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#link) para que [usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) possam ingressar em [grupos](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo)|
|**Contexto:**|Ter acesso à internet.<br> Ser membro do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo), [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) ou [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) convidado não possuir [cadastro](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#cadastro) no [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram)|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br>O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção adicionar membro.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção convidar para o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo) via [link](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#link).<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) envia o [link](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#link) gerado para quem quiser convidar.|

#### Criando supergrupo

|**Título:**|criando supergrupo|
|:---------:|:-----------------|
|**Objetivo:**|Criar um [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo) para conseguir se comunicar com uma grande quantidade de [usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) ao mesmo tempo|
|**Contexto:**|Ter acesso à internet.<br> Ter pelo menos um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não ter nenhum [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para compor o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br> Tentar acrescentar mais que cem mil [usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) ao [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo).|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em criar [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona os contatos para compor o [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br> **Restrição:** Pode-se selecionar até 200 [usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio).<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) confirma a opção de criar [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções do [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo).<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção converter a [supergrupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#supergrupo).|

#### Criar canal

|**Título:**|criar canal|
|:---------:|:----------|
|**Objetivo:**|Criar um [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal) de comunicação para conseguir enviar informação para usuários em grande escala|
|**Contexto:**|Ter acesso à internet.<br> Ter pelo menos um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não ter nenhum [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) para compor o [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal)|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em criar [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona os contatos para compor o [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) confirma a opção de criar [canal](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#canal).|

#### Criar grupo

|**Título:**|criar grupo|
|:---------:|:----------|
|**Objetivo:**|Criar um [grupo](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#grupo) para me comunicar com mais de um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato) ao mesmo tempo|
|**Contexto:**|Ter acesso à internet.<br> Ter pelo menos um [contato](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#contato).|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#telegram) instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não ter nenhum [contato]() para compor o [grupo]()|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em [criar grupos]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona os [contatos]() para compor o [grupo]().<br> **Restrição:** Pode-se selecionar até 200 membros.|

#### Definir papel de parede

|**Título:**|definir papel de parede|
|:---------:|:----------------------|
|**Objetivo:**|Definir [papel de parede]() para um [grupo]() específico|
|**Contexto:**|Ter acesso à internet.<br> Ter uma imagem para definir como [papel de parede]().|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não possuir uma imagem para definir|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona um [grupo]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções do [grupo]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica na opção definir [papel de parede]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a imagem de [papel de parede]() e confirma.|

#### Enviar arquivos

|**Título:**|enviar arquivos|
|:---------:|:--------------|
|**Objetivo:**|Enviar arquivos de qualquer tipo de extensão|
|**Contexto:**|Ter acesso à internet.<br> Possuir um arquivo para enviar.|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair]() durante o envio do arquivo|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [chat]() que ele deseja enviar o arquivo.<br> **Restrição:** O [chat]() pode ser um [grupo](), [supergrupo](), [canal]() ou um [contato]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica na opção de enviar arquivo.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o tipo de arquivo desejado.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o arquivo.<br>O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em enviar arquivo.|

#### Enviar áudio 

|**Título:**|enviar áudio|
|:---------:|:-----------|
|**Objetivo:**|Enviar uma mensagem de voz para um [contato](), [grupo](), [supergrupo]() ou [canal]()|
|**Contexto:**|Estar [conectado]() à internet.|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair]() durante o envio da mensagem de voz|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [grupo](), [supergrupo](), [canal]() ou [contato]() que ele deseje enviar o [áudio]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) pressiona o botão de enviar [áudio]() e continua pressionando até finalizar a mensagem.<br> Ao soltar o botão de enviar [áudio]() a mensagem será enviada automaticamente.|

#### Enviar sticker

|**Título:**|enviar sticker|
|:---------:|:-------------|
|**Objetivo:**|Enviar [sticker]() para um [contato](), [grupo](), [supergrupo]() ou [canal]()|
|**Contexto:**|Estar [conectado]() à internet|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair]() durante o envio do [sticker]()|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona o [chat]() que ele deseje enviar o [sticker]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no ícone do [sticker]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona um [sticker]().|

#### Fixar mensagem

|**Título:**|fixar mensagem|
|:---------:|:---------------|
|**Objetivo:**|Fixar mensagem para destacá-la aos demais membros|
|**Contexto:**|Ter acesso à internet.<br> Ter recebido ou enviado alguma mensagem.|
|**Atores:**|[Usuários](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não existirem mensagens enviadas antes|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona um [chat]().<br> **Restrição:** O [chat]() pode ser um [grupo](), [supergrupo](), [canal]() ou um [contato]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona uma mensagem que ele queira fixar.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em fixar mensagem.|

#### ligar para um contato

|**Título:**|ligar para um contato|
|:---------:|:--------------------|
|**Objetivo:**|Descrever como será feito a chamada no [telegram]()|
|**Contexto:**||Estar [conectado]() à internet.<br> Possuir o [contato]().
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para um versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair]() durante o procedimento.|
|**Episódios:**|Clica na área de [contatos]().<br> **Restrição:** Necessita ter o [contato]() adicionado antes.<br> Seleciona o [contato]() para o qual quer ligar.<br> Clica na descrição ou menu de opções e depois clica no ícone para iniciar a chamada com o [contato]().|

#### Limpar histórico de mensagens

|**Título:**|limpar histórico de mensagens|
|:---------:|:----------------------------|
|**Objetivo:**|Limpar histórico de mensagens de um [chat]()|
|**Contexto:**|Ter conversas em um [chat]()|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Ter acesso ao aplicativo do [telegram]()|
|**Exceção:**||
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona um [chat]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clina no menu.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção limpar histórico e confirma.|

#### Notificações

|**Título:**|notificações|
|:---------:|:-----------|
|**Objetivo:**|Definir o fluxo de uma [notificação]()|
|**Contexto:**|Ter acesso à internet.<br> Ter o aplicativo instalado.<br> Ter recebido alguma mensagem.|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|Não ter acesso à internet|
|**Episódios:**|Entrar em um [grupo](), [canal]() ou [supergrupo]().<br> Receber notificações de algum [grupo](), [canal]() ou [supergrupo]().<br> **Restrição:** Para cada tipo de [chat]() existe um nível de [notificação]() diferente.|

#### Realizar chamada de vídeo com um contato

|**Título:**|realizar chamada de vídeo com um contato|
|:---------:|:---------------------------------------|
|**Objetivo:**|Descrever como é realizada uma chamada de vídeo no [telegram]().|
|**Contexto:**|Estar [conectado]() a internet.<br> Possuir o [contato]().|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Celular com [câmera]() e o aplicativo [telegram]() instalado e atualizado.|
|**Exceção:**|A [internet cair]() durante o procedimento.<br> A bateria do celular acabar durante o procedimento.|
|**Episódios:**|Clica na área de [contatos]().<br> Seleciona o [contato]() com que deseja realizar chamada de vídeo.<br> Clica na descrição ou menu de opções.<br> Clica no ícone para de iniciar chamada de vídeo com o [contato]().|

#### Sair de grupo, supergrupo ou canal

|**Título:**|sair de grupo, supergrupo ou canal|
|:---------:|:---------------------------------|
|**Objetivo:**|Sair de um [grupo](), [supergrupo]() ou [canal]()|
|**Contexto:**|Ter acesso à internet.<br> Estar em algum [grupo](), [supergrupo]() ou [canal]()|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|	Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**||
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona algum [grupo](), [supergrupo]() ou [canal]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no menu de opções do [grupo]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona a opção sair do [grupo]().|

#### Selecionar timer de autodestruição de mensagem em um chat secreto

|**Título:**|selecionar timer de autodestruição de mensagem em um chat secreto|
|:---------:|:-----------------------------|
|**Objetivo:**|Descrever o fluxo de um [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) definindo o tempo de autodestruição de uma mensagem em um [chat]() secreto.|
|**Contexto:**|Estar logado.<br> Ter o [chat]() secreto.|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado, na plataforma que o usuário estiver utilizando.|
|**Exceção:**|Dispositivo que o [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) estiver utilizando desligar.|
|**Episódios:**|Abrir menu de opções do [chat]() secreto.<br> Selecionar opção definir [timer]() de autodestruição.<br> Selecionar [timer]() de autodestruição dentre as opções disponíveis.|

#### Trocar foto de perfil

|**Título:**|trocar foto de perfil|
|:---------:|:--------------------|
|**Objetivo:**|Definir uma nova [foto de perfil]() do [usuário]()|
|**Contexto:**|Ter acesso à internet.<br> Ter uma imagem para definir como [foto de perfil]().|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade.<br> Imagem.|
|**Exceção:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) não possuir uma imagem para definir como [foto de perfil]().<br> A [internet cair]() durante o procedimento.|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica em configurações.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) clica no ícone de definir [foto de perfil]().<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) seleciona uma imagem e confirma.|

#### Validar ao logar em um novo aparelho

|**Título:**|validar ao logar em um novo aparelho|
|:---------:|:-----------------------------------|
|**Objetivo:**|Validar em duas etapas ao [logar]() em um novo aparelho através de outro aparelho já logado|
|**Contexto:**|Não estar logado no novo aparelho.<br> Ter acesso a um aparelho logado na conta desejada.<br> Os dois aparelhos conectados à internet.|
|**Atores:**|[Usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio)|
|**Recursos:**|Aparelho com acesso à internet|
|**Exceção:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) não possuir um número de telefone|
|**Episódios:**|O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) abre o aplicativo na plataforma desejada.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) insere o número do telefone.<br> O [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) insere o código recebido em um aparelho logado.<br> **Restrição:** Caso esteja logando em um celular o [usuário](https://github.com/QueroMais/QueroMaisConversa/wiki/L%C3%A9xicos#usu%C3%A1rio) receberá o código por [sms]().|
