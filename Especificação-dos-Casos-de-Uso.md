# Cadastrar Cliente

| Identificação  | UC 01 – Criar conta de lojista |
| -------------  | ------------- |
| Função         | Cadastrar a conta da loja no sistema |
| Atores         | Loja  |
| Pré-condição   | 1. A loja não deve ter uma conta criada ainda<br>2. A Loja precisa ter um CNPJ |
| Pós-condição   | Não possui |
| Fluxo principal| 1. A loja preenche as informações da loja no formulário<br>2. O sistema valida as informações fornecidas<br>3. A loja envia a solicitação de criação de conta<br>4. O sistema salva as informações cadastradas|
| Fluxo alternativo  | Não possui |
| Fluxo Exceção    | Não possui |

# Cadastrar Cliente

| Identificação  | UC 02 – Cadastrar cliente inadimplente |
| -------------  | ------------- |
| Função         | Cadastra clientes que não estão com seus pagamentos em dia com a loja |
| Atores         | Cliente da Loja e Loja  |
| Pré-condição   | 1. O cliente deve estar inadimplente <br></br>2. O Loja possua os dados do cliente  |
| Pós-condição   | Não possui |
| Fluxo principal| 1. Loja preenche o formulário de cadastro de cliente inadimplente com os dados do cliente<br>2. O sistema valida as informações fornecidas<br>3. A loja pressiona o botão de cadastro<br>4. O sistema salva as informações cadastradas|
| Fluxo alternativo  | Não possui |
| Fluxo Exceção    | Não possui |

# Checar a Adimplência do Cliente

| Identificação  | UC 03 – Verificar inadimplência |
| -------------  | ------------- |
| Função         | Permite que tanto o cliente quanto Loja possam consultar seus clientes |
| Atores         | Cliente da Loja e Loja |
| Pré-condição   | Cliente e Loja devem estar logados no sistema |
| Pós-condição   | Não possui |
| Fluxo principal | 1. A loja pede as informações de clientes inadimplentes<br>2. O sistema busca e apresenta a lista de cliente inadimplentes para a loja<br>3. A loja acessa um cliente em especifico<br>4. O sistema busca os detalhes do cliente e apresenta para a loja| 
| Fluxo alternativo  | Não possui |
| Fluxo Exceção    | Não possui |

# Gerar Relatório de Clientes Inadimplentes

| Identificação  | Gerar Relatório de Clientes Inadimplentes |
| -------------  | ------------- |
| Função         | O administrador da loja, poderá gerar um relatório de todas as pessoas que estão devendo |
| Atores         | Administrador da Loja |
| Pré-condição   | Não há |
| Pós-condição   | Gera um relatório em CSV com todos os clientes inadimplentes  |
| Fluxo principal| 1- Lojista entra na página de "Contratos" e seleciona o botão "Exportar Inadimplentes" <br> 2- O documento é baixado em CSV no computador do Lojista  |

# Criar Réguas de Cobrança

| Identificação  | Criar Réguas de Cobrança |
| -------------  | ------------- |
| Função         | Criar os testes e condições para casos de dívidas |
| Atores         | Administrador da Loja |
| Pré-condição   | Não há |
| Pós-condição   | Depois de criada a régua pode ser utilizada para verificar clientes inadimplentes |
| Fluxo principal| 1- O administrador da loja entra na página "Réguas" e clica em criar/editar uma régua <br> 2- Na página de régua o mesmo preencherá formulários, referente aos estágios e casos de teste <br> 3- Uma vez preenchida a régua o lojista clica no botão "Salvar" |

# Pagar Dívida

| Identificação  | UC-06 - Pagar Dívida |
| -------------  | ------------- |
| Função         | Cliente realiza o pagamento da dívida em aberto  |
| Atores         | Cliente da Loja  |
| Pré-condição   | Cliente estar logado e existir dívida em aberto  |
| Pós-condição   | Enviar notificação de pagamento realizado com sucesso ao cliente e ao lojista e a baixa da dívida no sistema. |
| Fluxo principal| 1. Cliente verifica se possui dívidas em aberto.<br>2. Sistema retorna as dívidas existentes em aberto.<br>3. Cliente seleciona dívida que deseja realizar o pagamento.<br>4. Sistema apresenta formas de pagamento.<br>5. Cliente realiza o pagamento da dívida. |
|Fluxo Alternativo| Não há fluxo alternativo|
|Fluxo de Exceção| 1. Cliente verifica que sua dívida não aparece corretamente, deverá entrar em contato com a loja.|

# Listar Notificações

| Identificação  | UC07 - Listar Notificações |
| -------------  | ------------- |
| Função         | Disponibilizar notificação de pagamento com sucesso ao cliente e ao lojista |
| Atores         | Loja e Cliente da Loja |
| Pré-condição   | Ter sido realizado o pagamento com sucesso de uma dívida em aberto. |
| Pós-condição   | Baixa da dívida no sistema. |
| Fluxo principal| 1.	Sistema identifica o pagamento realizado pelo cliente e notifica ao Cliente e Loja de que o pagamento foi realizado.<br>2.	Cliente e Loja visualizam notificação de confirmação de pagamento.|
| Fluxo alternativo| Não há fluxo alternativo|
|Fluxo Exceção| 1. Sistema não identificou o pagamento realizado pelo cliente, neste caso não houve o envio de confirmação ao Cliente pelo sistema e será necessário o Cliente entrar em contato com a loja.|

# Gerar Boleto/PIX/QRCODE

| Identificação  | Gerar Boleto/PIX/QRCODE |
| -------------  | ------------- |
| Função         | Gerar formas de pagamento da dívida |
| Atores         | Sistema  |
| Pré-condição   | Existir alguma dívida em aberto  |
| Pós-condição   | Confirmação do pagamento e notificação ao Lojista  |
| Fluxo principal| 1- Um worker irá identificar as parcelas em aberto diariamente <br> 2- Gera a forma de pagamento delas <br> 3- Salva  a referência do S3 no banco de dados |