### Histórico
_____________

|Data|Descrição|Autor|
|----|---------|-----|
|09/04/18|Inserindo cenário abrir chat secreto|Lucas Pereira|
||Inserindo cenário |Cleber Júnior|

### Introdução
______________

### Cenários
____________

#### Abrir um chat secreto

|**Título:**|abrir um chat secreto|
|-----------|---------------------|
|**Objetivo:**|Descrever o fluxo de um [usuário]() abrindo um [chat]() secreto para conversar com um [contato]()|
|**Contexto:**|Estar logado.<br/> Estar [conectado]() a internet.<br/> Ter o [contato]().
|**Atores:**|Usuários|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado no dispositivo que o [usuário]() estiver utilizando.|
|**Exceção:**|A internet cair.<br/> O dispositivo desligar.|
|**Episódios:**|Localizar o [contato]() em sua lista de contatos.<br/>Acessar o [perfil]() do [contato]().<br/> Clicar na opção iniciar [chat]() secreto.<br/> Conversar com o [contato]().|

#### Adicionar à lista negra

|**Título:**|adicionar à lista negra|
|-----------|---------------------|
|**Objetivo:**|Adicionar um [usuário]() à [lista negra]()|
|**Contexto:**|Ser [administrador]() do [grupo]()|
|**Atores:**|[Usuário]()|
|**Recursos:**|Ter acesso ao aplicativo do [telegram]()|
|**Exceção:**||
|**Episódios:**|O [usuário]() seleciona o [grupo](), [supergrupo]() ou [canal]().<br/> O [usuário]() entra nas configurações do [grupo]().<br/> O [usuário]() clica em [lista negra]().<br/> O [usuário]() clica em banir [usuário]().<br/> O [usuário]() seleciona o [usuário]() e confirma.|

#### Adicionar um bot

|**Título:**|adicionar um bot|
|-----------|----------------|
|**Objetivo:**|Descrever os passos necessários para adicionar um [bot]() em um [chat]() do [telegram]()|
|**Contexto:**|Ser [administrador]() do [grupo]()|
|**Atores:**|Qualquer [administrador]() do [grupo]()|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair]() durante o procedimento|
|**Episódios:**|O [administrador]() adiciona o [bot]() no [grupo]().<br> **Restrição:** Ele precisa saber o [username]() do [bot]().<br> Após isso ele precisa [digitar]() os comandos para configurar as atividades do [bot]().|

#### Apagar contato

|**Título:**|apagar contato|
|-----------|--------------|
|**Objetivo:**|Apagar um [contato]()|
|**Contexto:**|Ter algum [contato]() para apagar|
|**Atores:**|[Usuário]()|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**||
|**Episódios:**|O [usuário]() seleciona o [contato]().<br> O [usuário]() clica no menu de opções.<br> O [usuário]() clica em apagar e confirma.|

#### Conversar com contato

|**Título:**|conversar com contato|
|-----------|------------------------|
|**Objetivo:**|Descrever o fluxo de uma conversa entre dois usuários|
|**Contexto:**|Ter acessoa à internet|
|**Atores:**|[Usuários]()|
|**Recursos:**|Aplicativo do [telegram]() instalado e atualizado para uma versão que suporte essa funcionalidade|
|**Exceção:**|A [internet cair]() durante o envio da mensagem|
|**Episódios:**|Um [usuário]() seleciona outro e clica em seu ícone para iniciar a conversa.<br> O outro [usuário]() recebe uma [notificação]() em seu telefone.<br> Cada [usuário]() pode escrever mensagens um para o outro nessa conversa.|

#### Convidar amigos

|**Título:**|convidar amigos|
|-----------|---------------|
|**Objetivo:**|Convidar amigos que não utilizam o [telegram]()|
|**Contexto:**|Ter acesso à internet.<br> Estar logado no [telegram]().<br> Ter um [contato]() que não utiliza o [telegram]().|
|**Atores:**|[Usuário]()|
|**Recursos:**|Acesso ao aplicativo do [telegram]().<br> Amigos para convidar para o [telegram]().|
|**Exceção:**|A [internet cair]() durante o processo|
|**Episódios:**|O [usuário]() clica no menu lateral.<br> O [usuário]() seleciona a opção convidar amigos.<br> O [usuário]() seleciona os amigos que ele quer convidar e confirma.|

### Referências
_______________

### Template
____________

|**Título:**||
|-----------|---------------------|
|**Objetivo:**||
|**Contexto:**||
|**Atores:**||
|**Recursos:**||
|**Exceção:**||
|**Episódios:**||
