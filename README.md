# 📚 Miniguia de Estudos: [Insira o Tema Principal do seu Notebook]

Este repositório contém o Caderno Temático desenvolvido como parte do desafio da DIO, explorando o uso da Inteligência Artificial (Google NotebookLM) como ferramenta de curadoria e aprendizagem ativa.

## 🎯 Contexto e Objetivos
- **Tema Escolhido:** 
  Modelo Lógico de Banco de Dados: Teoria e Mapeamento
- **Objetivos de Estudo:** 
  Material disponibilizado para estudo relacionado a matéria de Banco de Dados ofertada pela instituição Dom Helder.

## 🗂️ Curadoria de Fontes
Para alimentar o NotebookLM e garantir embasamento, foram utilizadas as seguintes fontes abertas:
1. 04 Banco de Dados - Modelo Lógico.pdf
2. 05 Banco de Dados - Normalização.pdf
3. 06 Banco de Dados - MSSQL Server.pdf
4. 07 Banco de Dados - Junções.pdf
5. 08 Banco de Dados - Constraints, subconsultas e views.pdf

## 🧠 Engenharia de Prompts e "Cicatrizes"
Durante o estudo, explorei diferentes interações com a IA. Abaixo estão documentados os testes, as respostas e os ajustes (troubleshooting) necessários:

### Teste 1: 
- **Prompt Utilizado:** *"Notebook, vamos voltar aos estudos. Preciso que você pegue os pontos principais do conteúdo dos slides 5, 6, 7 e 8. Consegue montar pra mim?"*
- **Resposta Obtida / Referência:** *Perfeito! Agora que temos acesso aos arquivos, podemos dar continuidade à construção do nosso E-commerce (nossa loja virtual), avançando da fase de planejamento para a estruturação real do banco de dados.

Aqui está o resumo dos pontos principais dos slides 5 a 8, mantendo o nosso exemplo prático:

--------------------------------------------------------------------------------

5. Normalização: Arrumando a casa para evitar bagunça (Slide 5)

A normalização é um processo de organização para evitar que os dados fiquem repetidos (inconsistência) e para economizar espaço no servidor. Pense nisso como organizar o estoque da loja de forma inteligente, dividida em "Formas Normais" (FN):

Primeira Forma Normal (1FN): Exige que os atributos sejam indivisíveis (atômicos) e de valor único (monovalorados).

Exemplo da loja: O campo "Telefone" do cliente não pode conter três números misturados. Se o cliente tiver vários telefones, cria-se uma nova tabela só para telefones ligada ao CPF do cliente.

Segunda Forma Normal (2FN): Pega a estrutura da 1FN e remove os dados que dependem apenas de uma parte da chave principal (em casos de chave composta).

Exemplo da loja: Na tabela de "Itens do Pedido", você não deve gravar o nome e o preço fixo do produto, pois eles dependem do "Código do Produto" e não do "Número do Pedido". Você separa isso criando uma tabela própria de "Mercadorias".

Terceira Forma Normal (3FN): Pega a estrutura da 2FN e remove campos que dependem de outros campos que não são chaves.

Exemplo da loja: Na tabela de "Pedidos", você não deve repetir o "Nome" e o "CNPJ" do cliente a cada compra que ele faz, pois isso pode gerar divergências de digitação. Você deixa apenas o "Código do Cliente" no pedido e cria uma tabela separada só para "Clientes".

6. Linguagem SQL e MSSQL Server: Os comandos da loja (Slide 6)

Para colocar tudo isso em prática no computador, usamos um software (como o Microsoft SQL Server) e uma linguagem padrão chamada SQL (Structured Query Language). O SQL é dividido em categorias de comandos:

DDL (Definição de Dados): Usado para construir a estrutura. É como montar as prateleiras da loja.

CREATE: Cria o banco ou as tabelas.

ALTER: Modifica a tabela (ex: adicionar uma nova coluna de "Data de Nascimento" para os clientes).

DROP: Exclui colunas ou tabelas inteiras.

DML (Manipulação de Dados): Usado para gerenciar o estoque no dia a dia.

INSERT: Cadastra um novo produto ou cliente.

UPDATE: Atualiza uma informação (ex: mudar o preço de um produto ou trocar "Silva" por "Silvio" no nome do cliente).

DELETE: Remove um registro (ex: deletar um produto que não é mais vendido).

DQL (Consulta de Dados): O comando SELECT, usado para buscar e visualizar os dados (como usar a barra de pesquisa do site). Você pode filtrar usando WHERE (onde o preço for > 100), agrupar com GROUP BY ou ordenar com ORDER BY.

7. Junções (JOIN): Cruzando os dados da loja (Slide 7)

Como a nossa loja foi "normalizada" (dividida em várias tabelas no passo 5), agora precisamos juntar essas tabelas para extrair relatórios usando um campo em comum (geralmente a chave estrangeira).

INNER JOIN (Intersecção): Traz apenas os registros que têm correspondência nas duas tabelas. Exemplo: Mostrar apenas os clientes que já fizeram algum pedido na loja.

LEFT JOIN: Traz todos os registros da tabela da "esquerda" e os correspondentes da "direita". Exemplo: Listar todos os clientes cadastrados na loja, mesmo aqueles que ainda não compraram nada (os pedidos aparecerão vazios/NULL para eles).

RIGHT JOIN: O inverso do Left Join. Exemplo: Listar todos os pedidos, mesmo aqueles que, por algum erro ou regra de negócio, não estejam vinculados a um cliente cadastrado.

FULL JOIN: Traz tudo de ambas as tabelas, independente de estarem relacionados ou não.

8. Constraints, Subconsultas e Views: Controle Avançado (Slide 8)

Para garantir que a loja funcione sem erros, usamos regras e buscas avançadas:

Constraints (Restrições): São regras rígidas aplicadas às tabelas para manter a integridade dos dados.

UNIQUE: Garante que não existam dois clientes com o mesmo CPF.

CHECK: Valida uma regra, por exemplo, não aceitar uma data de nascimento no futuro ou impedir que um produto seja cadastrado com preço negativo.

DEFAULT: Insere um valor padrão automaticamente. Se o cliente fizer uma compra e não informar a data, o sistema coloca a data de hoje (getdate) sozinho.

Subconsultas: É fazer uma pesquisa (SELECT) dentro de outra pesquisa. Em vez de pesquisar por um valor fixo, você pesquisa o resultado de outra tabela. Exemplo: "Me liste todos os produtos cujo preço seja maior que (SELECT preço do produto mais barato da loja)".

Views (Visões): É uma tabela "virtual" criada a partir de uma consulta. Ela serve para simplificar dados ou esconder informações confidenciais. Exemplo: Você pode criar uma View para a equipe de Marketing que mostra apenas o "Nome" e o "E-mail" dos clientes, ocultando da visualização deles os dados de cartão de crédito e senhas que ficam na tabela original.

Com isso, fechamos o ciclo: desenhamos a loja conceitualmente, normalizamos para não ter bagunça, usamos o SQL para construir/alimentar as tabelas, fazemos os cruzamentos (JOINs) para relatórios e blindamos o sistema com regras (Constraints)!*

- **Dificuldades (Troubleshooting):** *Necessidade de refinamento de prompt.*

### Teste 2: Detalhamento
- **Prompt Utilizado:** *Maravilha! Consegue me dar exemplos práticos de como usar os conteúdos dos slides 6, 7 e 8? Já que o slide 5 é sobre divisão de tabelas*
- **Resposta Obtida / Referência:** *Com certeza! Como você bem lembrou, no Slide 5 nós dividimos as informações em várias tabelas diferentes (Normalização) para deixar nossa loja virtual organizada e sem repetição de dados.

Agora que as tabelas estão separadas, vamos ver na prática como aplicar os comandos dos Slides 6, 7 e 8 para fazer o E-commerce funcionar:

Prática do Slide 6: Usando o SQL no dia a dia da loja

O SQL é a linguagem que usamos para "conversar" com o banco de dados. Vamos ver as três principais categorias de comandos acontecendo:

1. DDL (Criando a "prateleira"): Antes de vender, precisamos criar a tabela de clientes. Usamos o comando CREATE TABLE.

Exemplo: CREATE TABLE clientes (codcli INT PRIMARY KEY, nome VARCHAR(100), telefone VARCHAR(15)). Isso cria a tabela zerada, pronta para receber dados.

2. DML (Atendendo clientes): Um cliente novo se cadastrou no site. Usamos o INSERT para guardá-lo.

Exemplo: INSERT INTO clientes (codcli, nome) VALUES (101, 'João').

Se o João casar e mudar de sobrenome, usamos o UPDATE para consertar: UPDATE clientes SET nome = 'João da Silva' WHERE codcli = 101.

3. DQL (Tirando relatórios): Você quer ver uma lista em ordem alfabética de quem está cadastrado no site. Usamos o SELECT com ORDER BY.

Exemplo: SELECT nome, telefone FROM clientes ORDER BY nome ASC.

Prática do Slide 7: Junções (JOIN) - Cruzando os dados

Como normalizamos o banco (Slide 5), os nomes dos clientes estão na tabela Clientes e as compras deles estão na tabela Pedidos. Para gerar a nota fiscal, precisamos juntar as duas usando o código do cliente (chave estrangeira).

INNER JOIN (Apenas quem comprou): O time de vendas quer saber o que cada cliente comprou hoje. Usamos o Inner Join para cruzar os dados, e ele só vai trazer os clientes que têm um pedido correspondente.

Exemplo: SELECT C.nome, P.datapedido FROM clientes C INNER JOIN pedidos P ON P.codcli_ped = C.codcli.

LEFT JOIN (Quem comprou + Quem só olhou): O time de marketing quer a lista de todos os clientes do site para mandar um e-mail promocional, mesmo os que criaram conta mas ainda não compraram nada. O Left Join traz todos os clientes (tabela da esquerda), e para os que não compraram, a coluna de pedidos aparecerá vazia (NULL).

Exemplo: SELECT C.nome, P.datapedido FROM clientes C LEFT JOIN pedidos P ON P.codcli_ped = C.codcli.

Prática do Slide 8: Regras, Buscas complexas e Telas Virtuais

Aqui, blindamos a loja contra erros e facilitamos o trabalho da equipe:

Constraints (As regras do sistema): Você precisa garantir que ninguém bagunce o sistema.

Exemplo de CHECK: Você cria uma regra CHECK (preco > 0) para o sistema dar erro se um funcionário tentar cadastrar um produto com preço negativo.

Exemplo de DEFAULT: Se o cliente fechar a compra, mas o sistema falhar em enviar a data do pedido, você usa DEFAULT getdate(), que preenche o campo sozinho com a data e hora do momento da compra.

Exemplo de UNIQUE: Você usa UNIQUE(cpf) para garantir que uma pessoa não consiga criar duas contas usando o mesmo CPF.

Subconsultas (Pesquisa dentro de pesquisa): Seu gerente de vendas pergunta: "Quais os nomes dos produtos que demos 10% de desconto ou mais nessa semana?". Em vez de você buscar pedido por pedido manualmente, você faz uma pergunta dentro da outra usando o operador IN.

Exemplo: SELECT * FROM Produtos WHERE IdProduto IN (SELECT IdProduto FROM DetalhePedido WHERE Desconto >= 0.10). Ele primeiro acha os IDs com desconto na tabela de detalhes, e joga o resultado para a consulta principal achar os nomes.

Views (Visões para equipes diferentes): O pessoal do telemarketing precisa ligar para os clientes. Porém, por segurança, eles não podem ter acesso à tabela real Clientes, pois lá tem CPF, endereço e senha. Você cria uma View (uma tabela virtual temporária baseada num SELECT).

Exemplo: CREATE VIEW v_telemarketing AS SELECT nome, telefone FROM clientes. Agora, o telemarketing acessa essa "View" e enxerga apenas o nome e o telefone, ocultando a complexidade e garantindo a segurança dos outros dados.*
- **Dificuldades (Troubleshooting):** *Mais clareza nas explicações.*

## 📖 Miniguia de Estudo (Entrega Final)
Aqui está o conhecimento consolidado gerado com o apoio do NotebookLM:

### Resumo Estruturado
5. Normalização: Arrumando a casa para evitar bagunça (Slide 5)

A normalização é um processo de organização para evitar que os dados fiquem repetidos (inconsistência) e para economizar espaço no servidor. Pense nisso como organizar o estoque da loja de forma inteligente, dividida em "Formas Normais" (FN):

Primeira Forma Normal (1FN): Exige que os atributos sejam indivisíveis (atômicos) e de valor único (monovalorados).

Exemplo da loja: O campo "Telefone" do cliente não pode conter três números misturados. Se o cliente tiver vários telefones, cria-se uma nova tabela só para telefones ligada ao CPF do cliente.

Segunda Forma Normal (2FN): Pega a estrutura da 1FN e remove os dados que dependem apenas de uma parte da chave principal (em casos de chave composta).

Exemplo da loja: Na tabela de "Itens do Pedido", você não deve gravar o nome e o preço fixo do produto, pois eles dependem do "Código do Produto" e não do "Número do Pedido". Você separa isso criando uma tabela própria de "Mercadorias".

Terceira Forma Normal (3FN): Pega a estrutura da 2FN e remove campos que dependem de outros campos que não são chaves.

Exemplo da loja: Na tabela de "Pedidos", você não deve repetir o "Nome" e o "CNPJ" do cliente a cada compra que ele faz, pois isso pode gerar divergências de digitação. Você deixa apenas o "Código do Cliente" no pedido e cria uma tabela separada só para "Clientes".

6. Linguagem SQL e MSSQL Server: Os comandos da loja (Slide 6)

Para colocar tudo isso em prática no computador, usamos um software (como o Microsoft SQL Server) e uma linguagem padrão chamada SQL (Structured Query Language). O SQL é dividido em categorias de comandos:

DDL (Definição de Dados): Usado para construir a estrutura. É como montar as prateleiras da loja.

CREATE: Cria o banco ou as tabelas.

ALTER: Modifica a tabela (ex: adicionar uma nova coluna de "Data de Nascimento" para os clientes).

DROP: Exclui colunas ou tabelas inteiras.

DML (Manipulação de Dados): Usado para gerenciar o estoque no dia a dia.

INSERT: Cadastra um novo produto ou cliente.

UPDATE: Atualiza uma informação (ex: mudar o preço de um produto ou trocar "Silva" por "Silvio" no nome do cliente).

DELETE: Remove um registro (ex: deletar um produto que não é mais vendido).

DQL (Consulta de Dados): O comando SELECT, usado para buscar e visualizar os dados (como usar a barra de pesquisa do site). Você pode filtrar usando WHERE (onde o preço for > 100), agrupar com GROUP BY ou ordenar com ORDER BY.

7. Junções (JOIN): Cruzando os dados da loja (Slide 7)

Como a nossa loja foi "normalizada" (dividida em várias tabelas no passo 5), agora precisamos juntar essas tabelas para extrair relatórios usando um campo em comum (geralmente a chave estrangeira).

INNER JOIN (Intersecção): Traz apenas os registros que têm correspondência nas duas tabelas. Exemplo: Mostrar apenas os clientes que já fizeram algum pedido na loja.

LEFT JOIN: Traz todos os registros da tabela da "esquerda" e os correspondentes da "direita". Exemplo: Listar todos os clientes cadastrados na loja, mesmo aqueles que ainda não compraram nada (os pedidos aparecerão vazios/NULL para eles).

RIGHT JOIN: O inverso do Left Join. Exemplo: Listar todos os pedidos, mesmo aqueles que, por algum erro ou regra de negócio, não estejam vinculados a um cliente cadastrado.

FULL JOIN: Traz tudo de ambas as tabelas, independente de estarem relacionados ou não.

8. Constraints, Subconsultas e Views: Controle Avançado (Slide 8)

Para garantir que a loja funcione sem erros, usamos regras e buscas avançadas:

Constraints (Restrições): São regras rígidas aplicadas às tabelas para manter a integridade dos dados.

UNIQUE: Garante que não existam dois clientes com o mesmo CPF.

CHECK: Valida uma regra, por exemplo, não aceitar uma data de nascimento no futuro ou impedir que um produto seja cadastrado com preço negativo.

DEFAULT: Insere um valor padrão automaticamente. Se o cliente fizer uma compra e não informar a data, o sistema coloca a data de hoje (getdate) sozinho.

Subconsultas: É fazer uma pesquisa (SELECT) dentro de outra pesquisa. Em vez de pesquisar por um valor fixo, você pesquisa o resultado de outra tabela. Exemplo: "Me liste todos os produtos cujo preço seja maior que (SELECT preço do produto mais barato da loja)".

Views (Visões): É uma tabela "virtual" criada a partir de uma consulta. Ela serve para simplificar dados ou esconder informações confidenciais. Exemplo: Você pode criar uma View para a equipe de Marketing que mostra apenas o "Nome" e o "E-mail" dos clientes, ocultando da visualização deles os dados de cartão de crédito e senhas que ficam na tabela original.

Com isso, fechamos o ciclo: desenhamos a loja conceitualmente, normalizamos para não ter bagunça, usamos o SQL para construir/alimentar as tabelas, fazemos os cruzamentos (JOINs) para relatórios e blindamos o sistema com regras (Constraints)!

### Glossário de Conceitos
- **[Conceito 1]:** Formas Normais.
- **[Conceito 2]:** SQL - Foco em DDL, DML e DQL.
- **[Conceito 3]:** Junções.

### 💡 Prompts Reutilizáveis para Revisão
Caso eu (ou outra pessoa) queira revisar este tema futuramente no NotebookLM, estes prompts são eficientes:
1. *"Gere um quiz de 5 perguntas de múltipla escolha sobre Linguagem SQL com base no glossário."*
2. *"Explique o conceito de Constraints, Subconsultas e Views como se eu fosse um iniciante, 
