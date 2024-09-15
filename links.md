# Links

Os elementos de links em Markdown facilitam a navegação e a acessibilidade do conteúdo, permitindo que os leitores acessem recursos externos importantes e naveguem rapidamente por diferentes seções de um documento. 
Ao dominar esses recursos, você pode criar documentos mais interativos e fáceis de usar, melhorando a experiência geral do usuário.

## Hyperlinks

Para criar um link externo, coloque o texto entre colchetes (ex.: `[Wikipédia]`) e a URL entre parênteses (ex.: `(https://www.wikipedia.org)`).

Exemplo: 

Minha enciclopédia online favorita é [Wikipédia](https://www.wikipedia.org).

Sintaxe Markdown: 

Minha enciclopédia online favorita é `[Wikipédia](https://www.wikipedia.org)`.

Você pode adicionar um **título** a um link que aparecerá como uma dica quando o usuário passar o cursor sobre ele. 
Basta colocar o título entre aspas após a URL.

Exemplo: 

Minha enciclopédia online favorita é [Wikipédia](https://www.wikipedia.org "Uma enciclopédia online gratuita").

Sintaxe Markdown: 

Minha enciclopédia online favorita é `[Wikipédia](https://www.wikipedia.org "Uma enciclopédia online gratuita")`.

## Vinculação Automática de URL

Muitos processadores Markdown convertem URLs em links automaticamente.

Se você simplesmente digitar https://www.wikipedia.org, ele será transformado em um link sem precisar usar colchetes ou parênteses.

## Desativação da Vinculação Automática de URL

Para evitar que uma URL vire link automaticamente, coloque a URL entre crases.

	`https://www.wikipedia.org`

## Links internos (IDs de Títulos)

Alguns processadores de Markdown permitem adicionar IDs personalizados a títulos, o que facilita a criação de links diretos.
Para tal, basta incluir o ID entre chaves `{}` na mesma linha do título, iniciando com cerquilha `#`. 

| Exemplo                     | Sintaxe Markdown            | Sintaxe HTML            |
|-----------------------------|-----------------------------|-------------------------|
| <h3 id="id-personalizado"> Meu Título </h3> | `### Meu Título {#id-personalizado}`  | `<h3 id="id-personalizado"> Meu Título </h3>` |

Para criar links para títulos com IDs personalizados no documento, use um link padrão com um cerquilha `#` seguido do ID do título.
Esses links são comumente chamados de links âncora.

| Exemplo                     | Sintaxe Markdown                         |  Sintaxe HTML           |
|-----------------------------|-----------------------------------------|-------------------------|
| [Link interno](#id-personalizado)  | `[Link interno](#id-personalizado)`  | `<a href="#id-personalizado">Link interno</a>`  |  

> :pencil:&nbsp;**Nota:** No GitHub Flavored Markdown (GFM), não é necessário criar um ID personalizado. Basta indicar no link o '#' seguido do texto do título em minúsculas, substituindo os espaços pelo caractere '-'. <br>Exemplo: `[Link interno](#meu-titulo)`.
