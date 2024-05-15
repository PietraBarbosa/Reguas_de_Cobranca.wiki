<img width="978" alt="Captura de Tela 2024-05-15 às 19 54 54" src="https://github.com/PietraBarbosa/Reguas_de_Cobranca/assets/70642432/568d439b-386f-45b3-b58a-233b3c950f6e">

Classe,Descrição
Loja,A classe Loja é responsável por armazenar o CNPJ e a senha. A Loja vende Produtos e organiza as Categorias dos produtos. A Loja cadastra Notificações e recebe Cadastro de Cliente da loja.
Produto,A classe Produto é responsável por armazenar o nome e valor de cada produto. Um Produto é vendido pela Loja e possui uma Categoria do produto.
Categoria do produto,A classe Categoria do produto é responsável por armazenar o nome da categoria. Uma Categoria do produto organiza Produtos e é possuída por um Produto.
Cliente da loja,A classe Cliente da loja é responsável por armazenar o nome, CPF, data de nascimento e saldo da dívida de cada cliente. Um Cliente da loja compra Produtos e é cadastrado pela Loja.
Notificação,A classe Notificação é responsável por armazenar o título e conteúdo de cada notificação. Uma Notificação é cadastrada pela Loja.
Regra de cobrança,A classe Regra de cobrança é responsável por armazenar o nome e os estágios de cobrança. Uma Regra de cobrança possui Estágios.
Estágio,A classe Estágio é responsável por armazenar o nome, tipo do produto (Categoria do Produto), produto relacionado e o total de dias em atraso. Um Estágio é possuído por uma Regra de cobrança.