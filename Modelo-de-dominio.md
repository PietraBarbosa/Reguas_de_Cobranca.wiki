
<img width="755" alt="Captura de Tela 2024-05-22 às 19 43 35" src="https://github.com/PietraBarbosa/Reguas_de_Cobranca/assets/70642432/d7cdacfd-f369-44ee-823c-979f4fff8ea4">


| Classe | Descrição |
| -------------  | ------------- |
| Loja | A classe Loja é responsável por armazenar o CNPJ e a senha. A Loja vende múltiplos Produtos e organiza múltiplas Categorias dos produtos. A Loja recebe múltiplas Notificações e cadastra múltiplos Clientes da loja. A Loja cadastra múltiplas réguas de cobrança|
| Produto | A classe Produto é responsável por armazenar o nome e valor de cada produto. Múltiplos produtos possui uma mesma Categoria do produto. |
| Categoria do Produto | A classe Categoria do produto é responsável por armazenar o nome da categoria. Uma Categoria do produto possui múltiplos Produtos. Uma categoria de produto faz parte de um estágio. |
| Cliente da loja | A classe Cliente da loja é responsável por armazenar o nome, CPF, data de nascimento e saldo da dívida de cada cliente. Um Cliente da loja compra múltiplos Produtos e é cadastrado pela Loja. |
| Notificação | A classe Notificação é responsável por armazenar o título e conteúdo de cada notificação. Múltiplas Notificações são enviadas para Loja. |
| Régua de cobrança | A classe Régua de cobrança é responsável por armazenar o nome e os estágios de cobrança. Uma Régua de cobrança possui múltiplos Estágios. |
| Estagio | A classe Estágio é responsável por armazenar o nome, tipo do produto (Categoria do Produto), produto relacionado e o total de dias em atraso. Um Estágio é possuído por uma Régua de cobrança. Um estágio possui múltiplos Produtos. Um Estágio possui uma categoria do produto |

