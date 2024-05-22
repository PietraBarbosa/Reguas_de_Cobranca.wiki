
<img width="799" alt="Captura de Tela 2024-05-22 às 19 51 58" src="https://github.com/PietraBarbosa/Reguas_de_Cobranca/assets/70642432/d26697fe-8cf0-40e5-ad88-2365a7f00ed7">


| Classe | Descrição |
| -------------  | ------------- |
| Loja | A classe Loja é responsável por armazenar o CNPJ e a senha. A Loja recebe múltiplas Notificações e cadastra múltiplos Clientes da loja. A Loja cadastra múltiplas réguas de cobrança|
| Compra | A classe Compra é responsável por armazenar o nome do produto adquirido, data de aquisição, categoria do produto e valor de cada produto. Múltiplas compras possuem uma mesma Categoria do produto. |
| Cliente da loja | A classe Cliente da loja é responsável por armazenar o nome, CPF, data de nascimento e saldo da dívida de cada cliente. Um Cliente da loja realiza múltiplas Compras e é cadastrado pela Loja. |
| Notificação | A classe Notificação é responsável por armazenar o título e conteúdo de cada notificação. Múltiplas Notificações são enviadas para Loja. |
| Régua de cobrança | A classe Régua de cobrança é responsável por armazenar o nome e os estágios de cobrança. Uma Régua de cobrança possui múltiplos Estágios. |
| Estagio | A classe Estágio é responsável por armazenar o nome, compra do produto Tipo do produto e o total de dias em atraso. Um Estágio é possuído por uma Régua de cobrança. Um estágio possui múltiplas compras. Um Estágio possui a compra |

