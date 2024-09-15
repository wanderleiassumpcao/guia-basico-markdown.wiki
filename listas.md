# Listas {#listas}

Markdown oferece várias maneiras de organizar e estruturar informações por meio de listas, o que é essencial para tornar o conteúdo mais organizado e fácil de seguir. 
Existem quatro principais tipos de listas suportadas em Markdown: listas ordenadas, listas não ordenadas, listas de definição e listas de tarefas.

## Listas Ordenadas {#listasordenadas}

Em Markdown, listas ordenadas são criadas iniciando cada item com um número seguido de um ponto (`1. Item um`, `2. Item dois`, etc.).
Os números não precisam estar em ordem numérica, mas a lista deve começar com o número um.

| Exemplo de Lista | Sintaxe em Markdown |
|:-----------------|:--------------------|
|  1. Planejamento<br>  2. Desenvolvimento<br>  3. Testes |`1. Planejamento`<br>`2. Desenvolvimento`<br>`3. Testes` |

### Iniciando Itens de Lista Não Ordenada com Números

Para começar um item de lista não ordenada com um número seguido de ponto, use uma barra invertida (`\`) para escapar o ponto.

| Exemplo                                  | Sintaxe Markdown                               |
|:-----------------------------------------|:-----------------------------------------------|
| - 2021\. Um ano desafiador!              | `- 2021\. Um ano desafiador!`                  |
| - 2022 teve uma recuperação incrível.    | `- 2022 teve uma recuperação incrível.`        |


## Listas Não Ordenadas {#listasnaoordenadas}

Em Markdown, a forma mais comum para criar listas não ordenadas é iniciando cada item com um hífen (`-`).  

| Exemplo de Lista | Sintaxe em Markdown |
|:-----------------|:--------------------|
|<ul><li>Python</li><li>JavaScript</li><li>C++</li></ul>     |`- Python`<br>`- JavaScript`<br>`- C++` |

Indente um ou mais itens para criar uma lista aninhada.

| Exemplo de Lista | Sintaxe em Markdown |
|:-----------------|:--------------------|
|  <ul><li>Linguagens de programação<ul><li>Python</li><li>JavaScript</li><li>C++</li></ul></li><li>Linguagens de marcação<ul><li>HTML</li><li>XML</li><li>Markdown</li></ul></li></ul> | `- Linguagens de programação`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- Python`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- JavaScript`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- C++`<br>`- Linguagens de marcação`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- HTML`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- XML`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- Markdown` |

## Adicionando Elementos nas Listas {#adicionandoelementosnaslistas}

Para adicionar outro elemento a uma lista, mantendo a continuidade, indente o elemento com quatro espaços ou uma tabulação, 
conforme mostrado nos exemplos a seguir. Você pode adicionar parágrafos, citações em bloco, blocos de código, imagens ou até mesmo outras listas.

**Parágrafos:**

| Exemplo de Lista | Sintaxe em Markdown |
|:-----------------|:--------------------|
| <ul><li>Este é o primeiro item da lista.</li><li><p>Aqui está o segundo item da lista.</p><p>Preciso adicionar um parágrafo aqui.</p></li><li>E aqui está o terceiro item da lista.</li></ul> | `- Este é o primeiro item da lista.`<br>`- Aqui está o segundo item da lista.`<br><br>&nbsp;&nbsp;&nbsp;&nbsp;`Preciso adicionar um parágrafo aqui.`<br><br>`- E aqui está o terceiro item da lista.`<br> |

**Citações em bloco:**

| Exemplo de Lista | Sintaxe em Markdown |
|:-----------------|:--------------------|
| <ul><li>Este é o primeiro item da lista.</li><li><p>Aqui está o segundo item da lista.</p><blockquote><p>Uma citação ficaria ótima aqui.</p></blockquote></li><li>E aqui está o terceiro item da lista.</li></ul> | `- Este é o primeiro item da lista.`<br>`- Aqui está o segundo item da lista.`<br><br>&nbsp;&nbsp;&nbsp;&nbsp;`> Uma citação ficaria ótima aqui.`<br><br>`- E aqui está o terceiro item da lista.`<br> |

**Blocos de código:**

Blocos de código são normalmente indentados com quatro espaços ou uma tabulação. Quando estão em uma lista, indente-os com oito espaços ou duas tabulações.

| Exemplo de Lista | Sintaxe em Markdown |
|:-----------------|:--------------------|
| <ol><li>Instale a aplicação.</li><li><p>Configure o arquivo de configuração:</p><pre><code>[Geral]&#10;nome=meu-projeto &#10;versao=1.0.0 &#10;descricao=Um projeto de exemplo</code></pre></li><li>Salve o arquivo e reinicie a aplicação.</li></ol> | `1. Instale a aplicação`<br>`2. Configure o arquivo de configuração:`<br><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[Geral]`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`nome=meu-projeto`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`versao=1.0.0`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`descricao=Um projeto de exemplo`<br><br>`3. Salve o arquivo e reinicie a aplicação.`<br> |

**Imagens:**

| Exemplo de Lista | Sintaxe em Markdown |
|:-----------------|:--------------------|
| <ol><li>Escolha um local adequado.</li><li><p>Prepare seu equipamento.</p>![Vigília em São Thomé das Letras](./images/vigil_img255x143.JPG)<br>*São Thomé das Letras - MG*</li><li>Seja paciente e observador.</li></ol> | `1. Escolha um local adequado.`<br>`2. Prepare seu equipamento.`<br><br>&nbsp;&nbsp;&nbsp;&nbsp;`![Vigília em São Thomé das Letras](./images/vigil_img255x143.JPG)`<br>&nbsp;&nbsp;&nbsp;&nbsp;`*São Thomé das Letras - MG*`<br><br>`3. Seja paciente e observador.`<br> |


**Listas:**

Você pode aninhar uma lista não ordenada em uma lista ordenada ou vice-versa.

| Exemplo de Lista | Sintaxe em Markdown |
|:-----------------|:--------------------|
| <ol><li>Configurar o equipamento.</li><li>Estabelecer a vigília.<ul><li>Analisar movimentos no céu.</li><li>Registrar observações.</li></ul></li><li>Compartilhar as descobertas.</li></ol> | `1. Configurar o equipamento`<br>`2. Estabelecer a vigília`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- Analisar movimentos no céu`<br>&nbsp;&nbsp;&nbsp;&nbsp;`- Registrar observações`<br>`3. Compartilhar as descobertas` |

:leftwards_arrow_with_hook:&nbsp;[Voltar ao topo](#listas)

