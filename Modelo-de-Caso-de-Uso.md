> #### Abaixo esta definido nosso modelo de caso de uso 

## Atores

[[https://github.com/batistagc/Bentvee/blob/main/cliente-badge.png]]

[[https://github.com/batistagc/Bentvee/blob/main/empresa-badge.png]]

[[https://github.com/batistagc/Bentvee/blob/main/parceiro-badge.png]]

<br/><br/>

## Diagrama: Modelo de caso de uso

[[https://github.com/batistagc/Bentvee/blob/main/diagrama.png]]

<br/><br/>

## Dicionário de dados

### Atores

#### Cliente
> Qualquer pessoa, cadastrada na plataforma que necessita de serviço de reparo gerais.

#### Prestador de serviço
> Profissionais de diferentes áreas relacionadas a reparos domésticos, com CNPJ ativo e cadastrados na plataforma

#### Empresa
> Empresa Bentvee!

### Usos

#### Solicita serviço
> Fornece informações como localização e os detalhes do problema por parte do cliente para localização de prestador mais adequado.

#### Realiza pagamento
> Pagamento feito por parte do cliente pelo serviço prestado.

#### Modifica agendamento
> Solicitação para retorno do profissional para conclusão do serviço, feita pelo cliente.

#### Processa pagamento
> Validação e divisão das porcentagens do pagamento realizado pelo cliente.

#### Localiza prestador
> Empresa busca por cadastro de profissional parceiro mais próximo e aderente à solicitação.

#### Realiza reparo
> Serviço realizado pelo prestador referente a solicitação do cliente.

#### Manutenção do agendamento
> Criação e edição, conforme disponibilidade de agendamentos para retorno e conclusão de serviços.

#### Cadastra conta
> Criação de perfil do prestador na plataforma da empresa.

#### Cancela indicação
> Cancelamento da solicitação de serviço indicada pela empresa.

## Regras de negócio

[[https://github.com/batistagc/Bentvee/blob/main/regras.png]]

## Especificações de casos de uso

### Caso de Uso: Localiza Prestador (Gabriel Batista Cristiano)


[[https://github.com/batistagc/Bentvee/blob/main/localiza-uc.png]]


### Fluxo principal

[[https://github.com/batistagc/Bentvee/blob/main/localiza_fluxoP.png]]

### Fluxo alternativo: Passo 2 - Não há profissionais cadastrados na região.

[[https://github.com/batistagc/Bentvee/blob/main/localiza_fluxoA1.png]]

### Fluxo alternativo: Passo 2 - Não há profissionais disponíveis no momento para realizar o serviço.

[[https://github.com/batistagc/Bentvee/blob/main/localiza_fluxoA3.png]]

### Fluxo alternativo: Passo 5 - Cliente recusa a indicação de profissional indicado.

[[https://github.com/batistagc/Bentvee/blob/main/localiza_fluxoA2.png]]


### Caso de Uso: Processa Pagamento (Julia Carvalho de Souza Castro)


[[https://github.com/batistagc/Bentvee/blob/main/Group%2027.png]]


### Fluxo principal

[[https://github.com/batistagc/Bentvee/blob/main/pagamento_fluxoP.png]]

### Fluxo alternativo - Passo 2 - Pagamento não é validado.

[[https://github.com/batistagc/Bentvee/blob/main/pagamento_fluxoA1.png]]

### Fluxo alternativo do passo 3 - Solicitação não é solucionada

[[https://github.com/batistagc/Bentvee/blob/main/pagamento_fluxoA2.png]]

### Fluxo alternativo do passo 3 - Solicitação não é solucionada e primeiro profissional não pode concluir o serviço

[[https://github.com/batistagc/Bentvee/blob/main/pagamento_fluxoA3.png]]

### Fluxo alternativo do passo 3- cliente cancela solicitação após pagamento confirmado

[[https://github.com/batistagc/Bentvee/blob/main/pagamento_fluxoA4.png]]


### Caso de Uso: Solicita Serviço (Fabio Silveira Tanikawa)

[[https://github.com/batistagc/Bentvee/blob/main/solicita_uc.png]


### Fluxo principal

[[https://github.com/batistagc/Bentvee/blob/main/solicita_fluxoP.png]]

### Fluxo alternativo do Passo 2 - CEP não valido. 

[[https://github.com/batistagc/Bentvee/blob/main/solicita_fluxoA1.png]]

### Fluxo alternativo do Passo 3 - Nenhum parceiro Bentvee! qualificado encontrado. 

[[https://github.com/batistagc/Bentvee/blob/main/solicita_fluxoA2.png]]

### Fluxo alternativo do Passo 5 - Cliente não escolhe nenhum parceiro Bentvee!. 

[[https://github.com/batistagc/Bentvee/blob/main/solicita_fluxoA3.png]]

