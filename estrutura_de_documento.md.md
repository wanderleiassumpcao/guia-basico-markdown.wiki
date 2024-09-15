# Estrutura de Documento

Uma boa estruturação do documento é crucial para a clareza e a acessibilidade do conteúdo. 
Títulos bem organizados, parágrafos claramente definidos, e o uso apropriado de quebras de linha, linhas horizontais, e citações em bloco tornam o documento mais fácil de ler e entender. 
Notas de rodapé e comentários fornecem informações adicionais e esclarecimentos sem sobrecarregar o texto principal. 

Ao dominar esses elementos de estruturação em Markdown, você pode criar documentos que não são apenas informativos, mas também visualmente claros e bem organizados, proporcionando uma experiência de leitura agradável e eficaz.

## Títulos

Para criar um título, adicione sinais de cerquilha (#) antes de uma palavra ou frase. O número de cerquilhas corresponde ao nível do título.

| Exemplo de Título                 | Sintaxe em Markdown                |
|:----------------------------------|:-----------------------------------|
| <h1>Título de Nível 1</h1>        | `# Título de Nível 1`              |
| <h2>Título de Nível 2</h2>        | `## Título de Nível 2`             |
| <h3>Título de Nível 3</h3>        | `### Título de Nível 3`            |
| <h4>Título de Nível 4</h4>        | `#### Título de Nível 4`           |
| <h5>Título de Nível 5</h5>        | `##### Título de Nível 5`          |
| <h6>Título de Nível 6</h6>        | `###### Título de Nível 6`         |

Quanto mais cerquilhas você usar, menor será o nível do título. O limite é de seis cerquilhas, variando do nível 1 (#) ao nível 6 (######).

Sempre coloque um espaço entre os sinais de cerquilha e o nome do título. Você também deve colocar linhas em branco antes e depois de um título.

## Parágrafos

Para criar parágrafos, você pode usar uma linha em branco para separar uma ou mais linhas de texto.

Parágrafo 1  
`<linha em branco>`  
Parágrafo 2  

> :star:&nbsp;**Melhores práticas**: Evite recuar parágrafos usando espaços ou tabulações. Mantenha todas as linhas alinhadas à esquerda.

> :pencil:&nbsp;**Nota:** Se precisar recuar parágrafos, consulte a seção sobre como fazer recuo (tabulação).

## Quebras de Linha

Você tem duas opções para inserir uma quebra de linha em um texto em Markdown:

- Adicione dois ou mais espaços em branco ao final da linha.
- Use a tag `<br>` se houver suporte para HTML.

## Linhas Horizontais

Para criar uma linha horizontal, use três ou mais traços (---) em uma linha sozinhos.

Sempre coloque linhas em branco antes e depois das linhas horizontais.

O resultado será: 

---

## Citações em Bloco

Para criar uma citação em bloco, adicione um `>` antes de um parágrafo.

Citações em bloco podem conter vários parágrafos. Adicione um `>` nas linhas em branco entre os parágrafos.

Para criar uma citação em bloco aninhada, adicione dois `>` antes de um parágrafo.

Sempre coloque linhas em branco antes e depois das citações em bloco.

Exemplo completo: 

	> Texto citação parágrafo 1
	> 
	> Texto citação parágrafo 2
	>> Texto citação aninhada

O resultado será: 

> Texto citação parágrafo 1
> 
> Texto citação parágrafo 2
>> Texto citação aninhada

> :pencil:&nbsp;**Nota:** Citações em bloco podem incluir outros elementos em Markdown, como [estilização de texto][1] e [elementos de organização][2]. Nem todos os elementos são compatíveis — você precisará experimentar para ver quais funcionam.

## Notas de Rodapé

Notas de rodapé permitem adicionar referências sem sobrecarregar o texto. 
Para criar uma nota, use um acento circunflexo e um identificador entre colchetes (`[^1]`). 
Em seguida, adicione a nota com o mesmo identificador seguido de dois pontos e o texto correspondente (`[^1]:` Minha nota de rodapé.). 
As notas podem ser colocadas em qualquer lugar, exceto dentro de listas, citações e tabelas.

Exemplo:

	Aqui está uma referência de nota de rodapé.[^1]

	[^1]: Esta é a nota de rodapé que fornece mais informações.

Quando você cria uma nota de rodapé dessa forma, o número da nota (^[1]^) será exibido como um link clicável que leva ao texto da nota no final do documento.


## Caracteres de Escape

Para mostrar um caractere literal que seria usado para formatar texto em Markdown, adicione uma barra invertida (`\`) antes dele.

Caractere que você pode escapar:

|Caractere  | Nome                          |
|:----------|:------------------------------|
| \\        | barra invertida               |
| \`        | acento grave                  |
| \*        | asterisco                     |
| \_        | sublinhado                    |
| \{ }      | chaves                        |
| \[ ]      | colchetes                     |
| \< >      | colchetes angulares           |
| \( )      | parênteses                    |
| \#        | cerquilha                     |
| \+        | sinal de mais                 |
| \-        | sinal de menos (hífen)        |
| \.        | ponto                         |
| \!        | ponto de exclamação           |
| \|        | barra vertical                |


:leftwards_arrow_with_hook:&nbsp;[Voltar ao topo](#estruturadedocumento) 

[1]: <estilizacao_de_texto.md>
[2]: <elementos_de_organizacao.md>
[3]: <https://stackoverflow.com/questions/4823468/comments-in-markdown>
