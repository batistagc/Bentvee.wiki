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

## Diagrama de classes

[[https://github.com/batistagc/Bentvee/blob/main/diagrama_classes.png]]

## Dicionário de dados: Diagrama de classes

#### Classe: Cliente
> Atributos: Email, telefone e senha. <br>
> Funções: realizar solicitações e pagamentos.

#### Classe: Pagamento
> Atributos: Valor e situação. <br>
> Funções: Compensar o serviço realizado pelo prestador.

#### Classe: Parceiro
> Atributos: CNPJ/CPF, nome e categoria. <br>
> Funções: Realizar solicitação do cliente.

#### Classe: Solicitação
> Atributos: Nº de identificação, tipo e localização(CEP). <br>
> Funções: Comunicar a empresa e ao parceiro sobre a necessidade de realização de um serviço.

#### Classe: Agendamento
> Atributos: Dia, horário e tipo. <br>
> Funções: Acertar data de retorno do profissional parceiro para conclusão do serviço.





