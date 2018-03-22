# Introdução

Como dono de casa quero escolher meu cardápio semanal a partir de uma sugestão das refeições cadastradas para que possa aproveitar melhor meu tempo

Quero que a sugestão leve em conta critérios como quantidade de repetições no último mês, ser considerada saudável ou não, possuir afinidade entre os ingredientes de outra refeição sugerida, pontuação dos familiares, considerada cara ou barata, tempo de preparo, etc.

Um prato pode ser um lanche ou uma refeição. 

Sugerir bebidas e sobremesas também.

Após a escolha do cardápio, quero que a lista de ingredientes para comprar seja gerada automaticamente.

Quero adicionar novos pratos e cadastrá-los a partir de sites externos como TudoGostoso, etc.

Um prato tem uma lista de ingredientes, um modo de preparo e um rendimento (ex. 4 porções)

Cada ingrediente tem um produto e uma quantidade.

Um produto tem um nome, marca e unidade de medida.


# Funcionalidades
- Sugerir cardápio semanal
- Gerar lista de compras
- Confirmar cardápio
- Enviar cardápio semanal para lista de emails
- Consultar histórico de cardápios 
- Cadastrar pratos
- Qualificar prato
- Pesquisar pratos
- Cadastrar opções diárias do cardápio


## Cadastro de pratos

Um prato será cadastrado com seu nome, tipo e opcionalmente uma foto (pensar em uma ilustração padrão). O tipo de prato pode ser refeição, acompanhamento, lanche, sobremesa ou bebida. Como funcionalidades adicionais podemos cadastrar uma lista de ingredientes para o prato, seu modo de preparo, sua quantidade estimada de porções e pratos relacionados com os mesmos ingredientes.

### API
- GET /pratos
- GET /pratos/{id: long}
- PUT /pratos/{id: long}
- DELETE /pratos/{id: long}
- /pratos/{id: long}/ingredientes
- /pratos/{id: long}/preparo
- /pratos/{id: long}/porcoes
- /pratos/{id: long}/relacionados

## Qualificar prato

Para a sugestão do cardápio semanal, um prato pode ser qualificado por uma série de critérios. Alguns critérios sugeridos são: qtde de utilizações no mês (gerado automaticamente), tag (saudável, fulano-gosta, beltrano-alergico), tempo de preparo, custo (caro, barato, normal). O sistema de critérios deve ser extensível, através de plugins/extensões.

### API
- GET /criterios
- GET /criterios/{codigo: string}
- GET /criterios/prato/{id: long}
- PUT /criterios/{codigo: string}/prato/{id: long}

## Pesquisa de pratos

Deve ser possível encontrar pratos por uma série de opções/filtros. Algumas sugestões: nome, tipo, ingrediente, critério qualquer, período de utilização

### API
- GET /pesquisa/pratos


## Sugerir cardápio semanal

Um cardápio será sugerido para a semana de domingo a sábado, com as opções diárias definidas previamente. Antes de gerar a sugestão é possível definir os critérios que devem ser seguidos. Se nada for definido, os critérios serão puxados da configuração padrão do sistema.

### API
- GET /cardapio/sugestao