# Tabelas {#tabelas}

Esses elementos avançados em Markdown proporcionam flexibilidade e poder para estruturar documentos de maneira eficaz. 
Permitem uma apresentação mais clara e organizada de dados tabulares, melhorando a compreensão e a usabilidade do conteúdo. 
Além disso, o uso de TOC facilita a navegação em documentos extensos, tornando a experiência do usuário mais agradável e produtiva.

## Estrutura básica de Tabelas {#estruturabasicadetabelas}

Para adicionar uma tabela, use três ou mais hífens (`---`) para criar o cabeçalho de cada coluna e pipes (`|`) para separar as colunas.
Adicione um pipe (`|`) no início e no final de cada linha para garantir a compatibilidade. 

**Exemplo de Tabela:**

| Fase            | Status       | Prazo (Dias) |
|-----------------|--------------|--------------|
| Planejamento    | Concluído    | 15           |
| Desenvolvimento | Em Andamento | 45           |
| Testes          | Pendente     | 15           |
| Implantação     | Pendente     | 2            |
| Monitoramento   | Pendente     | 10           |

**Sintaxe em Markdown:**

	| Fase            | Status       | Prazo (Dias) |
	|-----------------|--------------|--------------|
	| Planejamento    | Concluído    | 15           |
	| Desenvolvimento | Em Andamento | 45           |
	| Testes          | Pendente     | 15           |
	| Implantação     | Pendente     | 2            |
	| Monitoramento   | Pendente     | 10           |

## Alinhamento em células de Tabelas {#alinhamentoemcelulasdetabelas}

Para alinhar texto nas colunas à esquerda, à direita ou ao centro, adicione dois pontos (`:`) à esquerda, à direita ou em ambos os lados dos hifens na linha do cabeçalho.

| Fase            | Status       | Prazo (Dias) |
|:----------------|:------------:|-------------:|
| Planejamento    | Concluído    | 15           |
| Desenvolvimento | Em Andamento | 45           |
| Testes          | Pendente     | 15           |
| Implantação     | Pendente     | 2            |
| Monitoramento   | Pendente     | 10           |


**Sintaxe em Markdown:**

	| Fase            | Status       | Prazo (Dias) |
	|:----------------|:------------:|-------------:|
	| Planejamento    | Concluído    | 15           |
	| Desenvolvimento | Em Andamento | 45           |
	| Testes          | Pendente     | 15           |
	| Implantação     | Pendente     | 2            |
	| Monitoramento   | Pendente     | 10           |

## Quebras de linha em células de Tabela {#quebrasdlinhaemcelulasdetabela}

Quebras de linha podem ser inseridas com a tag HTML `<br>` dentro da célula.

:leftwards_arrow_with_hook:&nbsp;[Voltar ao topo](#tabelas)
