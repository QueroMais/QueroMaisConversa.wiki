### Histórico

|Data|Descrição|Autor|
|-|-|-|
|17/04/18|Criação do documento |Guilherme|
|20/04/18|Atualização da Classes do documento |Hiroshi|
|21/04/18|Novas Imagens das Classes | Hiroshi|

<br></br>

## Sumário

1. [Introdução](#1-introdução)
2. [Metodologia](#2-metodologia)
3. [Termos escolhidos](#3-termos-escolhidos)
4. [Visão geral](#4-visão-geral)
* 4.1 [Todas as classes](#41-todas-as-classes)
* 4.2 [Principais classes](#42-principais-classes)
5. [Classes principais](#5-classes-principais)
* 5.1 [Spacial things](#51-spacial-things)
* 5.2 [Event](#52-event)
* 5.3 [Timeline](#53-timeline)
* 5.4 [Document](#54-document)
___
<br></br>

## Ontologia

### 1. Introdução

A palavra ontologia tem inicio do grego que significa "onto" (ser) e "logos" (estudo), o estudo do ser. Ela tem como origem aristotélica "categorias" e que foi utilizado como classificação das coisas.

Uschold e Grüninger (1996) afirmam que ontologia é o termo utilizado para se referir ao entendimento compartilhado de um determinado domínio de interesse, que pode ser utilizado como uma estrutura unificada para solucionar vários tipos de problemas, dentre eles, os relacionados ao compartilhamento do conhecimento e interoperabilidade.


Para cenários e léxicos foi feito uma ontologia e neste documento serão listadas as principais. A ontologia possui:

 - 106 Class e 171 Subclass;
 - 157 Object Property e 41 SubObjectProperty;
 - 117 Data Property e 21 SubDataProperty.


### 2. Metodologia

A metodologia utiliza a ontologia é a 101 desenvolvida pela Nalalya F. Noy e Deborah L. McGuinness. Ela foi utilizada por sua facilidade de entendimento, sua simplicidade e eficiência.

![Metodologia 101](img/ontologia/metodologia101.png)

### 3. Termos escolhidos

Alguns dos termos escolhidos são:

 - Grupo
 - Pessoa
 - Perfil
 - Número de Telefone
 - Conhece
 - Contato
 - ChatBots
 - Ligações de Voz
 - Ligações de Video
 - Conversa
 - Chat Privado
 - Chat Secreto
 - Chat de Grupo
 - Mensagens
 - Video
 - Voz
 - Texto
 - Arquivos
 - Sticker
 - Canal


### 4. Visão Geral

#### 4.1 Todas as Classes
![Metodologia 101](img/ontologia/geral.jpg)

#### 4.2 Principais Classes
![Metodologia 101](img/ontologia/geral1.jpg)

### 5. Classes principais

#### 5.1 Spacial Things

A Classe Spatial Thing define as condições de Existência de Pessoas, Eventos e Lugares

![Coisa_Existe](img/ontologia/Coisa_Existe.jpg)

#### 5.2 Event

Cada conversa é um Eventos.
Um Evento ocorre em um espaço/tempo e pode ou não ter a participação de agentes ativos ou passivos.


![Evento](img/ontologia/Evento.jpg)

#### 5.3 Timeline

Cada Evento ocorre dentro de uma linha de tempo

![Linha_Tempo](img/ontologia/Linha_Tempo.jpg)

#### 5.4 Document

Uma Conversa gera um Log que é um tipo de Documento sendo composta por mensagens
cada mensagem possui um autor, conteúdo e tempo

![Documento](img/ontologia/Documento.jpg)
