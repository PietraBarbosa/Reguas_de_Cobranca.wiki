# Cadastrar Cliente

| Identificação  | Realizar Cadastro |
| -------------  | ------------- |
| Função         | Realizar Cadastro do Cliente no Sistema |
| Atores         | Administrador da Loja  |
| Pré-condição   | Não há  |
| Pós-condição   | Armazenar os dados pessoais do usuário, assim como suas dívidas |
| Fluxo principal| 1. O cliente/usuário é cadastrado no sistema, pois fez uma compra parcelada <br> 2. O sistema pede informações necessárias como Nome Completo, CPF, Data de Nascimento, Valor da Dívida <br> 3. O Administrador da Loja insere as informações obrigatórias <br> 4. O sistema insere todas estas informações no banco de dados e armazena elas|

# Checar a Adimplência do Usuário

| Identificação  | Checar a Adimplência do Usuário |
| -------------  | ------------- |
| Função         | Verificar dívida e quantos dias em atraso |
| Atores         | Administrador da Loja e o Próprio usuário |
| Pré-condição   | Ser cadastrado no sistema e ter parcelas em aberto |
| Pós-condição   | Caso caia em teste de régua, o usuário é notificado  |
| Fluxo principal| * |

# Gerar Relatório de Usuários Inadimplentes

| Identificação  | Gerar Relatório de Usuários Inadimplentes |
| -------------  | ------------- |
| Função         | O administrador da loja, poderá gerar um relatório de todas as pessoas que estão devendo |
| Atores         | Administrador da Loja |
| Pré-condição   | Não há |
| Pós-condição   | Gera um relatório em CSV com todos os usuários inadimplentes  |
| Fluxo principal| * |

# Criar Réguas de Cobrança

| Identificação  | Criar Réguas de Cobrança |
| -------------  | ------------- |
| Função         | Criar os testes e condições para casos de dívidas |
| Atores         | Administrador da Loja |
| Pré-condição   | Não há |
| Pós-condição   | Depois de criada a régua pode ser utilizada para verificar usuários inadimplentes |
| Fluxo principal| * |


# Notificar Dono da Loja

| Identificação  | Notificar Dono da Loja |
| -------------  | ------------- |
| Função         | Notificar o dono da loja caso o usuário tenha feito o pagamento da dívida |
| Atores         | Sistema  |
| Pré-condição   | Necessário o usuário ter pago a dívida  |
| Pós-condição   | Não há  |
| Fluxo principal| * |

# Gerar Boleto/PIX/QRCODE

| Identificação  | Gerar Boleto/PIX/QRCODE |
| -------------  | ------------- |
| Função         | Gerar formas de pagamento da dívida |
| Atores         | Sistema  |
| Pré-condição   | Existir alguma dívida em aberto  |
| Pós-condição   | Confirmação do pagamento e notificação ao dono da loja  |
| Fluxo principal| * |