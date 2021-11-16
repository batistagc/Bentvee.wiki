> #### Abaixo esta definido nosso modelo de caso de uso 

## Atores

#### Cliente
> Qualquer pessoa, cadastrada na plataforma que necessita de serviço de reparo gerais.
- Solicita serviço
- Realiza pagamento
- Solicita agendamento

#### Parceiro Bentvee!
> Profissionais de diferentes áreas relacionadas a reparos domésticos, com CNPJ ativo e cadastrados na plataforma.
- Cadastra o perfil.
- Realiza reparo.
- Cancela indicação.
- Modifica agendamento.

#### Empresa
> Funcionário da empresa Bentvee!
- Avalia perfil.


<br/><br/>

## Diagrama: Modelo de caso de uso

[[https://github.com/batistagc/Bentvee/blob/main/Diagrama_em_branco_1.png]]

<br/><br/>

## Dicionário de dados


### Usos

#### Solicita serviço
> Fornece informações como localização e os detalhes do problema por parte do cliente para localização de prestador mais adequado.

#### Realiza pagamento
> Pagamento feito por parte do cliente pelo serviço prestado.

#### Solicita agendamento
> Solicitação para retorno do profissional para conclusão do serviço, feita pelo cliente.

#### Avalia perfil
> Avaliação de cadastros de prestadores por parte de funcionário Bentvee!

#### Cadastra perfil
> Criação de perfil do prestador na plataforma da empresa.

#### Realiza reparo
> Serviço realizado pelo prestador referente a solicitação do cliente.

#### Cancela indicação
> Cancelamento da solicitação de serviço indicada pela empresa.

#### Modifica agendamento
> Criação e edição, conforme disponibilidade de agendamentos para retorno e conclusão de serviços.


## Regras de negócio

[[https://github.com/batistagc/Bentvee/blob/main/regras.png]]

## Diagrama de classes

[[https://github.com/batistagc/Bentvee/blob/main/new_diagrama_classes.png]]

[[https://github.com/batistagc/Bentvee/blob/main/diagrama_classes_2.jpg]]

## Dicionário de dados: Diagrama de classes

#### Classe: Cliente
> Atributos: Email, telefone e senha. <br>
> Funções: realizar solicitações e pagamentos.

#### Classe: Pagamento
> Atributos: Valor e status. <br>
> Funções: Compensar o serviço realizado pelo prestador.
> Generalizações: PIX, dinheiro, cartão de crédito e cartão de débito.

#### Classe: Parceiro Bentvee
> Atributos: E-mail, CNPJ/CPF, senha, telefone e categoria. <br>
> Funções: Realizar o serviço solicitado pelo cliente.

#### Classe: Serviço
> Atributos: Nº de identificação, tipo e localização. <br>
> Funções: Comunicar ao parceiro sobre a necessidade do cliente de realização de um serviço.

#### Classe: Agendamento
> Atributos: Dia, horário, Nº de identificação, localização e tipo. <br>
> Funções: Combinar data de retorno do profissional parceiro para conclusão do serviço.





