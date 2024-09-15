# Imagens {#imagens}

As imagens desempenham um papel importante na comunicação visual, tornando o conteúdo mais atraente, compreensível e memorável para os leitores. 
Ao utilizar corretamente os elementos de imagens em Markdown, você pode melhorar significativamente a qualidade estética e informativa de seus documentos, 
artigos ou publicações online.

É recomendável sempre considerar a acessibilidade ao incluir imagens, fornecendo texto alternativo significativo e, quando possível, 
legendas descritivas para contextualizar visualmente o conteúdo.

## Inserindo Imagens {#inserindoimagens}

Em Markdown, você pode adicionar imagens usando a seguinte sintaxe: 

	![texto alternativo](url_da_imagem "título opcional")

- O **texto alternativo** será exibido se a imagem não puder ser carregada.
- O **título opcional** aparecerá como uma dica ao passar o ponteiro do mouse sobre a imagem.

Por exemplo, `![São Thomé das Letras](./images/DSC03135.JPG "São Thomé das Letras - MG")` insere a imagem abaixo:

![São Thomé das Letras](./images/DSC03135.JPG "São Thomé das Letras - MG")

### Vinculando Imagens

Para adicionar um link a uma imagem, coloque a sintaxe Markdown da imagem entre colchetes e, em seguida, 
adicione o link entre parênteses.

	[![texto alternativo](url_da_imagem)](url_do_link)


## Legendas de Imagens {#legendasdeimagens}

Em Markdown, não há suporte direto para legendas, mas pode-se utilizar ênfase para adicionar legendas próximas às imagens.

- Você pode colocar a legenda logo abaixo da imagem em itálico:

		![texto alternativo](url_da_imagem)
		*Texto da legenda aqui*
```	

:leftwards_arrow_with_hook:&nbsp;[Voltar ao topo](#imagens)