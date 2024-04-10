# Requisitos funcionais

RF 01 - O sistema deve permitir que lojistas criem contas usando CNPJ.<br>
RF 02 - O sistema deve permitir que qualquer lojista possa cadastrar novos clientes inadimplentes.<br>
RF 03 - O sistema deve permitir que os clientes verifiquem sua inadimplência.<br>
RF 04 - O sistema deve permitir que lojistas verifiquem a inadimplência de seus clientes.<br>
RF 05 - O sistema deve implementar as regras de cobrança definidas pelo lojista.<br>
RF 06 - O sistema deve permitir que o cliente inadimplemente pague sua divida.<br>
RF 07 - O sistema deve disponibilizar uma lista com as notificações para o lojista.<br>
RF 08 - O sistema deve notificar o cliente com a cobrança.<br>
RF 09 - O sistema deve notificar o lojista diariamente sobre clientes que quitaram suas dívidas.<br>
RF 10 - O sistema deve disponibilizar múltiplas formas de pagamento para a quitação das dívidas.<br>
RF 11 - O sistema deve disponibilizar relatórios para a loja.<br>

# Requisitos não funcionais


RNF 01 - O sistema deve responder em no maximo 3 segundos na tela de listagem de clientes inadimplentes para uma melhor experiencia e fluides na navegação.<br>
RNF 02 - O sistema deve organizar os clientes inadimplentes em ordem Descrescente para facilitar a escolha a analise de maiores devedores.<br>
RNF 03 - Durante a criação de uma conta o sisitema deve somente permitir senhas que se enquadrem na normativa do NIST Special Publication 800-63B.<br>
RNF 04 - O sistema deve ser capaz de  suportar o aumento do número de usuários e transações, sem que tenha perca de desempenho.<br>
RNF 05 - O sistema deve redirecionar o cliente para a tela de pagamento da empresa 'PagHiper' após clicar em uma forma de pagamento.<br>
RNF 06 - O sistema deve ser desenvolvido usando a linguagem de programaçao GoLang para ter o maximo de performance.<br>
RNF 07 - O sisitema deve utilizar uma arquitetura de microservissos com menssageria.<br>


# Stakeholders

- Dono de loja para que possa consultar e gerenciar os clientes que estão devendo ou ja quitaram suas dividas
- Funcionário responsável pelo financeiro da loja para que possa gerenciar os clientes que estão devendo ou ja quitaram suas dividas
- Cliente de uma loja que esteja inadimplente
- Cliente de uma loja que ja tenha quitado sua divida