# Cadastrar Cliente

| Identificação  | UC-01 – Criar conta de lojista |
| -------------  | ------------- |
| Função         | Cadastrar a conta da loja no sistema |
| Atores         | Loja  |
| Pré-condição   | 1. A loja não deve ter uma conta criada ainda<br>2. A Loja precisa ter um CNPJ |
| Pós-condição   | Não possui |
| Fluxo principal| 1. A loja preenche as informações da loja no formulário<br>2. O sistema valida as informações fornecidas<br>3. A loja envia a solicitação de criação de conta<br>4. O sistema salva as informações cadastradas|
| Fluxo alternativo  | Não possui |
| Fluxo Exceção    | Não possui |

# Cadastrar Cliente

| Identificação  | UC-02 – Cadastrar cliente inadimplente |
| -------------  | ------------- |
| Função         | Cadastra clientes que não estão com seus pagamentos em dia com a loja |
| Atores         | Cliente da Loja e Loja  |
| Pré-condição   | 1. O cliente deve estar inadimplente <br></br>2. O Loja possua os dados do cliente  |
| Pós-condição   | Não possui |
| Fluxo principal| 1. Loja preenche o formulário de cadastro de cliente inadimplente com os dados do cliente<br>2. O sistema valida as informações fornecidas<br>3. A loja pressiona o botão de cadastro<br>4. O sistema salva as informações cadastradas|
| Fluxo alternativo  | Não possui |
| Fluxo Exceção    | Não possui |

# Checar a Adimplência do Cliente

| Identificação  | UC-03 – Verificar inadimplência |
| -------------  | ------------- |
| Função         | Permite que tanto o cliente quanto Loja possam consultar seus clientes |
| Atores         | Cliente da Loja e Loja |
| Pré-condição   | Cliente e Loja devem estar logados no sistema |
| Pós-condição   | Não possui |
| Fluxo principal | 1. A loja pede as informações de clientes inadimplentes<br>2. O sistema busca e apresenta a lista de cliente inadimplentes para a loja<br>3. A loja acessa um cliente em especifico<br>4. O sistema busca os detalhes do cliente e apresenta para a loja| 
| Fluxo alternativo  | Não possui |
| Fluxo Exceção    | Não possui |

# Criar Réguas de Cobrança

| Identificação  | UC-04 Criar Réguas de Cobrança |
| -------------  | ------------- |
| Função         | Criar os testes e condições para casos de dívidas |
| Atores         | Administrador da Loja |
| Pré-condição   | Não há |
| Pós-condição   | Depois de criada a régua pode ser utilizada para verificar clientes inadimplentes |
| Fluxo principal| 1- O administrador da loja entra na página "Réguas" e clica em criar/editar uma régua <br> 2- Na página de régua o mesmo preencherá formulários, referente aos estágios e casos de teste <br> 3- Uma vez preenchida a régua o lojista clica no botão "Salvar" |

# Pagar Dívida

| Identificação  | UC-05 - Pagar Dívida |
| -------------  | ------------- |
| Função         | Cliente realiza o pagamento da dívida em aberto  |
| Atores         | Cliente da Loja  |
| Pré-condição   | Cliente estar logado e existir dívida em aberto  |
| Pós-condição   | Enviar notificação de pagamento realizado com sucesso ao cliente e ao lojista e a baixa da dívida no sistema. |
| Fluxo principal| 1. Cliente verifica se possui dívidas em aberto.<br>2. Sistema retorna as dívidas existentes em aberto.<br>3. Cliente seleciona dívida que deseja realizar o pagamento.<br>4. Sistema apresenta formas de pagamento.<br>5. Cliente realiza o pagamento da dívida. |
|Fluxo Alternativo| Não há fluxo alternativo|
|Fluxo de Exceção| 1. Cliente verifica que sua dívida não aparece corretamente, deverá entrar em contato com a loja.|

# Listar Notificações

| Identificação  | UC-06 - Listar Notificações |
| -------------  | ------------- |
| Função         | Disponibilizar notificação de pagamento com sucesso ao cliente e ao lojista |
| Atores         | Loja e Cliente da Loja |
| Pré-condição   | Ter sido realizado o pagamento com sucesso de uma dívida em aberto. |
| Pós-condição   | Baixa da dívida no sistema. |
| Fluxo principal| 1.	Sistema identifica o pagamento realizado pelo cliente e notifica ao Cliente e Loja de que o pagamento foi realizado.<br>2.	Cliente e Loja visualizam notificação de confirmação de pagamento.|
| Fluxo alternativo| Não há fluxo alternativo|
|Fluxo Exceção| 1. Sistema não identificou o pagamento realizado pelo cliente, neste caso não houve o envio de confirmação ao Cliente pelo sistema e será necessário o Cliente entrar em contato com a loja.|

# Disponibilizar formas de pagamento

| Identificação  | UC-07 - Disponibilizar formas de pagamento |
| -------------  | ------------- |
| Função         | Gerar boleto ou qrcode e disponibilizar na página de pagamento de cada cliente |
| Atores         | Loja |
| Pré-condição   | 1- Cliente ser cadastrado<br>2- Cliente já ter passado por uma régua de cobrança<br>3- Cliente ter uma dívida identificada<br>4- Administrador da loja estar logado<br>5- Usuário logado ter permissão de admin |
| Pós-condição   | Hefesto deve disponibilizar o pagamento dentro das informações do usuário  |
| Fluxo principal | 1- Administrador da Loja acessa a página de clientes<br>2- Hefesto carrega uma lista de cliente<br>3- Administrador da loja acessa o cliente especifico que deseja gerar o pagamento<br>4- Hefesto carrega as informações desse cliente junto com possíveis ações<br>5- Administrador da loja clica em gerar pagamento<br>6- Hefesto carrega as parcelas em atraso<br>7- Administrador da loja seleciona as parcelas e gera o pagamento<br>8- Hefesto utilizará de um software parceiro para gerar o boleto ou QRCode<br>9- Administrador da loja é notificado |
| Fluxo Alternativo | - Não possui um fluxo alternativo |
| Fluxo Exceção | 1- No passo em que o administrador da loja vai gerar o pagamento, caso não tenha parcelas disponíveis, Hefesto comunicará ao Administrador da Loja que não foi identificado nenhum atraso, e solicitará para que o Administrador rode a régua novamente. Caso o usuário esteja realmente com atraso dentro das condições da régua, a dívida dele será identificada. <br> 2- No passo da geração do pagamento em que o Hefesto irá se comunicar com um software parceiro, caso aconteça algum erro na geração do boleto, o Administrador da loja será notificado e deverá entrar em contato com o time de suporte do Hefesto |

# Gerar Relatório de Clientes Inadimplentes

| Identificação  | UC-08 Gerar Relatório de Clientes Inadimplentes |
| -------------  | ------------- |
| Função         | Gerar Relatório de cliente adimplentes e inadimplentes |
| Atores         | Loja |
| Pré-condição   | 1- Administrador da loja estar logado<br>2- Usuário ter permissão de admin<br>3- Loja ter clientes com dividas|
| Pós-condição   | Não possui uma pós-condição  |
| Fluxo principal| 1- Administrador da Loja acessa a página de clientes<br>2- Hefesto carrega uma lista de cliente<br>3- Administrador da Loja clica no botão “Gerar Relatório”<br>4- Hefesto deverá gerar um relatório contendo todas as informações relevantes de clientes e iniciar o Download na máquina no Usuário<br>5- Administrador da loja verifica se o download foi feito com sucesso |
| Fluxo Alternativo | - Não possui um fluxo alternativo |
| Fluxo Exceção | No passo de geração de relatório, caso a geração ou o download o relatório não tenha ocorrido com sucesso, Hefesto retornará uma mensagem informando o Usuário, e pedindo para que entre em contato com o time de suporte |