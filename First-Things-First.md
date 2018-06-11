### Histórico

Data|Descrição|Autor
-|-|-
27/03/18|First Things First 1.0|Lucas Pereira e Mateus Nóbrega
01/04/18|First Things First 2.0|Mateus Nóbrega e Lucas Hiroshi

<br></br>
## Sumário

1. [Introdução](#1-introdução)
2. [Metodologia](#2-metodologia)
3. [Versões](#3-versões)
4. [Referências](#4-referências)

<br></br>

### 1. Introdução
-----

Após a aplicação das técnicas de elicitação, vários requisitos foram elicitados para definir por onde começar a desenvolver, com o intuito de entregar desde o começo, agregando valor ao cliente. Para isso, foi necessário priorizar esses requisitos.

### 2. Metodologia
-----

Para realizar a priorização uma das técnicas escolhidas foi a First Things First, que consiste em priorizar os requisitos seguindo os seguintes passos:

- **Passo 1 -** Faça uma lista de todos os requisitos, características, ou casos de uso que você deseja priorizar em uma planilha. Todos os artefatos devem estar ao mesmo nível de abstração. Se funções estão logicamente ligadas (ou seja, você só iria implementar B se A for implementada), incluir apenas o recurso A na análise.

- **Passo 2 -** Estime o benefício relativo que cada recurso fornece ao cliente ou ao negócio em uma escala de 1 a 9, onde 1 é o menos significativo e 9 o máximo. Benefícios indicam alinhamento com os requisitos de negócio. Os representantes dos clientes são as melhores pessoas para definir esta escala.

- **Passo 3 -** Estimar a penalidade que o negócio sofreria se o recurso não for incluído. Mais uma vez, usar uma escala de 1 a 9, onde 1 significa, nenhuma penalidade e 9 indica uma grande desvantagem. Por exemplo, deixar de cumprir uma regulamentação do governo pode ser uma grande penalidade, mesmo que o benefício para o cliente seja baixo.

- **Passo 4 -** A coluna Valor Total é a soma do (Benefício Relativo * Peso Relativo) e da (Penalidade Relativa * Peso Relativo). Por padrão, benefício e pena devem ser ponderados de forma igual. Como refinamento, você pode alterar os pesos para esses dois fatores.

- **Passo 5 -** Estime o custo relativo de implementação de cada característica, em uma escala que varia de um mínimo de 1 a um máximo de 9. Os desenvolvedores devem classificar os custos com base em fatores como a complexidade de implementação, a interface de usuário necessária, a capacidade potencial de reutilização de telas ou código, e os níveis de testes e documentação necessários.

- **Passo 6 -** Os desenvolvedores estimam o grau relativo de risco técnico ou outro associado a cada requisito em uma escala de 1 a 9. Uma estimativa de 1 significa que eles podem ´programar dormindo´, enquanto que 9 indica sérias preocupações sobre a viabilidade, a disponibilidade de pessoal com o conhecimento necessário, ou o uso de ferramentas e tecnologias desconhecidas. Por padrão, o custo e o risco são ponderados igualmente, e cada um tem o mesmo peso que os definidos para benefícios e penalidades. Como refinamento, você pode alterar os pesos para esses dois fatores.

- **Passo 7 -** Calcular um número de prioridade para cada requisito. A fórmula para a coluna Prioridade é: Prioridade = valor % / (custo % * Peso custo + riscos % * Peso Risco).

- **Passo 8 -** Ordenar a lista de recursos por ordem decrescente de prioridade calculada. As características no topo da lista têm o melhor o equilíbrio entre valor, custo e risco, e, portanto, deve ter uma prioridade mais elevada execução. Os principais representantes dos clientes e desenvolvedores devem rever a planilha completa e concordar com os ratings e a sequência resultante.

### 3. Versões
------

**First Things First 1.0 -** Nossa [[primeira versão|First Things First 1.0]] do First Things First foi feita priorizando os requisitos da aplicação Telegram de forma geral.


**First Things First 2.0 -** Nossa [[segunda versão|First Things First 2.0]] do First Things First foi feita priorizando os requisitos de cada módulo definido no nosso [[MoSCoW 2.0|MoSCoW 2.0]].

### 4. Referências
-----

- [1] SIMONE DINIZ JUNQUEIRO BARBOSA, BRUNO SANTANA DA SILVA, Interação Humano-Computador, 1ª Edição, Editora Campus, 2010.
