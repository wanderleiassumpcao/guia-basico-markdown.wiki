# Código {#codigo}

Markdown é amplamente utilizado para a documentação técnica, tutoriais e blogs, especialmente quando se trata de conteúdo relacionado a programação. 
Dois dos elementos mais importantes para apresentar código em Markdown são o código inline e os blocos de código. 
Esses elementos permitem que você destaque e organize trechos de código de maneira clara e eficaz.

## Código Inline {#codigoinline}

Para indicar uma palavra ou frase como código, coloque-a entre acentos graves (`).

| Exemplo                             | Sintaxe em Markdown                |
|-------------------------------------|------------------------------------|
| Na linha de comando digite `dir /s` | Na linha de comando digite \`dir /s` |


## Blocos de Código {#blocosdecodigo}

Para criar blocos de código, indente cada linha do bloco com pelo menos quatro espaços ou uma tabulação.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#include <stdio.h>  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;int main() {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("Olá, Mundo!\n");  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 0;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  

A saída renderizada fica assim:

	#include <stdio.h>

	int main() {
		printf("Olá, Mundo!\n");
		return 0;
	}


Alternativamente, você pode criar blocos de código sem indentar as linhas usando blocos de código delimitados por três acentos graves.

\```  
#include <stdio.h>  

int main() {  
&nbsp;&nbsp;&nbsp;&nbsp;printf("Olá, Mundo!\n");  
&nbsp;&nbsp;&nbsp;&nbsp;return 0;  
}  
\```  

A saída renderizada fica igual:

```
#include <stdio.h>

int main() {
	printf("Olá, Mundo!\n");
	return 0;
}
```

**Destaque de Sintaxe**

Muitos processadores de Markdown suportam destaque de sintaxe para blocos de código delimitados. 
Esse recurso permite adicionar cores de destaque para a linguagem em que seu código foi escrito. 
Para adicionar destaque de sintaxe, especifique uma linguagem ao lado dos acentos graves antes do bloco de código delimitado.

\```c  
#include <stdio.h>  

int main() {  
&nbsp;&nbsp;&nbsp;&nbsp;printf("Olá, Mundo!\n");  
&nbsp;&nbsp;&nbsp;&nbsp;return 0;  
}  
\```  

A saída renderizada fica assim:

```c
#include <stdio.h>

int main() {
	printf("Olá, Mundo!\n");
	return 0;
}
```

Geralmente as seguintes linguagens são suportadas:

- `javascript`: JavaScript
- `python`: Python
- `java`: Java
- `c`: C
- `cpp`: C++
- `csharp`: C#
- `ruby`: Ruby
- `php`: PHP
- `html`: HTML
- `css`: CSS
- `sql`: SQL
- `json`: JSON
- `yaml`: YAML
- `markdown`: Markdown
- `shell`: Shell
- `typescript`: TypeScript
- `go`: Go
- `swift`: Swift
- `r`: R
- `haskell`: Haskell


> :pencil:&nbsp;**Nota**: A lista exata de linguagens suportadas pode variar. Recomendo consultar a documentação do processador de Markdown específico que você está usando (como GitHub, GitLab, Jekyll, etc.) para ver quais linguagens são suportadas e se há alguma configuração especial necessária.

### Escapando acentos graves em código

Se a palavra ou frase que você deseja marcar como código incluir um ou mais acentos graves, 
você pode escapá-la colocando a palavra ou frase entre dois acentos graves duplos (<code>``</code>)

| Exemplo                        | Sintaxe Markdown                        |
|:-------------------------------|:----------------------------------------|
| ``Se `flag` for verdadeiro.``  | \`\`Se \`flag\` for verdadeiro.\`\`     |



:leftwards_arrow_with_hook:&nbsp;[Voltar ao topo](#codigo)

[1]: <caracteres_especiais_e_html.md#caracteresdeescape>
