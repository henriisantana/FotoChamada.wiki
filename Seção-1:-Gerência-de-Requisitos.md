#Gerência de Requisitos

##1	Motivação e Propósito do Sistema 
escrever os motivos, necessidades e benefícios do projeto.

##2	Personas
descrever os personas de tal forma que descreva as necessidades do usuário pelo sistema.

##3	Minimundo 
descrição breve sobre o sistema 

##4	Requisitos de Usuários
###4.1	Requisitos Funcionais (Histórias de Usuário)

| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | EU, COMO  **QUEM**, QUERO/GOSTARIA/DEVO/POSSO **O QUE**, PARA QUE/DE/PARA **PORQUE/RESULTADO**. | Must | 2 |
| RF02 | EU, COMO cliente, POSSO acessar o acerto da locadora PARA QUE consiga ver os filmes disponíveis antes de sair de casa. | Should | 3 |

###4.2	Requisitos Não Funcionais
| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | A entrada de dados de efetuar locação pelo atendente deverá ser realizada em no máximo 30 segundos | Must | 2 | Facilidade de Operação | Funcionalidade |
| RNF02 | O tempo de resposta de efetuar locação dever ser de no máximo 2 segundos a partir da entrada correta de dados | Should | 3 | Eficincia de Tempo | Funcionalidade |

###4.3	Regras de Negócio
| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | Uma reserva expira quando passadas mais do que 24h de sua comunicação para o cliente. | Must |
| RN02 | Clientes em atraso não podem efetuar nem locações nem reservas. | Should |


#Desenvolvimento do Sistema
##1.    Análise de Sistemas:
###1.1  Subsistemas
inserir diagrama dos subsistemas UML
###1.2  Modelagem de Casos de uso 
inserir diagramas dos Casos de Uso (UML) e descrever brevemente.

###1.3  Modelagem Estrutural (Modelo Conceitual)
** ATENÇO: USAR Notação Entidade-Relacionamentos se estiver fazendo BD2 e o diagrama de classes se estiver fazendo Projeto de Sistemas**
![Alt text](https://github.com/discipbd2/topicos-trabalho/blob/master/sample_MC.png?raw=true "Modelo Conceitual")
###1.4  Modelagem Comportamental
inserir principais diagramas comportamentais da análise (principalmente, estados)
###1.5  Dicionário de Dados
[classe/entidade]: [descrição da classe]
    
    EXEMPLO:
    CLIENTE: classe/entidade que representa as informações relativas ao cliente<br>
    CPF: atributo que representa o número de Cadastro de Pessoa Física para cada cliente da empresa.<br>
    