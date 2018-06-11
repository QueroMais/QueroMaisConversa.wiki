### Histórico

|Data|Descrição|Autor|
|-|-|-|
|05/06/18|Primeira versão do Forward From|Cleber, Felipe Borges, Guilherme, Mateus|
|06/06/18|Inserindo novos elementos à tabela| Cleber|

<br></br>
___

## 1. Introdução

Nosso grupo preencheu a tabela do Backward From listando todos os requisitos da aplicação, e ligando os mesmos nos artefatos como NFR, I*, Histórias de Usuários, seus Casos de Uso e quando possível nos Léxicos e Cenários, quando ligados diretamente. Após preenchê-lo, conseguimos descobrir alguns detalhes que estavam faltando nos artefatos desenvolvidos.

<br></br>


ID | Requisitos | Cenários | Léxicos | Casos de Uso | História de Usuário | NFR | I*
---|------------|----------|---------|--------------|---------------------|-----|---
1 | Enviar e receber mensagens de texto | Conversar com contato | Chat; <br> Contato; <br> Mensagens Salvas; <br> Responder mensagens; | UC24 <br> UC04 <br> UC20 | 7 | Gerenciar uma mensagem no chat: Chat | Gerenciar chat: Chat
2 | Fazer e receber chamadas de voz | ligar para um contato | | UC03 <br> Uc17 | 8 | |
3 | Criar um grupo | Convidar amigos e criar grupo | Contatos; <br> Grupo; | UC22 <br> UC19 <br> UC25 | 26 | Controlar membros do grupo: Grupo | Grupo seja administrado: Grupo
4 | Criar canal de comunicação | Criar canal | Canal; <br> Contato; <br> Usuário; <br> Telegram; | UC23 | 28 | |
5 | Enviar arquivos | Enviar arquivos | Usuário; <br> Telegram; <br> Internet cair; <br> Chat; <br> Grupo; <br> Supergrupo; <br> Canal; | UC20 | 10 | Enviar multimídia: Chat | Usabilidade: Chat
6 | Fixar uma mensagem | Fixar mensagem | Usuário; <br> Telegram; <br> Chat; <br> Grupo; <br> Supergrupo; <br> Contato; | UC20 | 31 | | Usabilidade: Gupo
7 | Mandar mensagem autodestrutiva | Selecionar timer de autodestruição de mensagem em um chat secreto | Usuário; <br> Chat; <br> Telegram; <br> Timer; | UC20 <Br> UC21 <br> UC27 | 18 | Criar mensagens temporárias: Chat | Privacidade: Chat
8 | Abrir um chat secreto | Abrir um chat secreto | Usuário; <br> Chat; <br> Contato; <br> Conectado; <br> Telegram; <br> Perfil; | UC21 | 9 | Criar mensagens temporárias: Chat | Privacidade: Chat
9 | Referenciar mensagem | | | | 12 | | |
10 | Usar criptografia ponta a ponta | Abrir um chat secreto | Usuário; <br> Chat; <br> Contato; <br> Conectado; <br> Telegram; <br> Perfil; | | 14 | Confirmar segurança ponto-a-ponto: Chat; <br> Utilizar criptografia: Api | Privacidade: Chat
11 | Personalizar perfil | Trocar foto de perfil | Usuário; <br> Foto de perfil; <br> Telegram; <br> Internet cair; | UC09 | 13 <br> 21 | Adicionar imagem de grupo: Grupo | Design do sistema: Grupo
12 | Bloquear um usuário | | | | 23 | Gerenciar lista negra: Api | Reusabilidade: Api
13 | Definir username | | | | 24 | Conferir username: Api | Usabilidade: Api
14 | Ativar/desativar notificações | Notificações | Notificação; <br> Usuário; <br> Telegram; <br> Grupo; <br> Canal; <br> Supergrupo; <br> Chat; <br> | | 25 | Ativar/desativat: Grupo | Confiabilidade: Grupo
15 | Criar um supergrupo | Criando supergrupo | Supergrupo; <br> Usuário; <br> Telegram; <br> Contato; <br> Grupo; | UC25 | 27 | | |
16 | Criar convite com link | Convidar para o grupo via link | Grupo; <br> Supergrupo; <br> Usuário; <br> Usuário; <br> Canal; <br> Telegram; <br> Link; | UC24 | 29 | Gerar link de entrada: Grupo | |
