## 2. Projeto de Sistemas:
### 2.1 Projeto Arquitetural 
#### 2.1.1 Plataforma de Implementação e Tecnologias
 Tecnologia | Descrição | Propósito | 
| --- | --- | --- |
IDE - Visual Studio 2015 | Principal plataforma de desenvolvimento para aplicações C# | Ambiente de desenvolvimento de todo o sistema | 
| Face API - Microsoft Cognitive Services | API cognitiva desenvolvida pela Microsoft que provê uma série de recursos para identificação de  atributos em rostos | O sistema identificará rostos através de consultas pela API, que retornara um conjunto de atributos referente aquele rosto |
| MongoDB | Banco de dados orientado a Documentos | Os resultados retornados através da Face API é um JSON, no qual o MongoDB trabalha muito bem.|
| PostgreSQL | Banco de dados relacional _open-source_ | Registrar dados que foram gerados pelo usuário |

#### 2.1.2 Atributos de Qualidade e Táticas

 CATEGORIAS | RNF'S | TÁTICAS | 
| --- | --- | --- |
| Usabilidade | RNF01| Prover ao professor a capacidade de utilizar o sistema de forma mais eficiente. Para tal, a interface deverá ser menos poluída possível e atender diretamente seu propósito, com botões auto explicativos e em pontos estratégicos. | 
| Confiabilidade | RNF03| Prover técnicas de recuperação a falhas. O sistema deve tratar possíveis falhas que venha a ocorrer após a captura de imagens pelo dispositivo local. | 
| Segurança| RNF02,RN01| Prover de recursos de autenticação de usuário, através de login e senha para assegurar e armazenar os dados. O sistema deverá ter como tela inicial a obrigatoriedade de autenticação do usuário, para assim acessar os recursos do sistema. | 
| Manutenibilidade | RNF06 | Divisão do projetos em camadas para facilitar a migração de código com o objetivo de  futuramente portar o projeto para _mobile_ utilizando o _Xamarin_. Aproveitando boa parte do código, principalmente no que se refere a regras de negócio. |
| Confiabilidade | | Por trabalhar com dois bancos de dados o sistema deve ser capaz de manter a consistência dos dados. |


#### 2.1.3 Arquitetura de Software

O padrão MVC foi utilizado em nosso trabalho para separar o modo como à informação é processada do usuário/cliente. Como mostra o diagrama abaixo, o nosso projeto ficou dividido em 5 camadas. Na camada CIU ficam a interface do sistema, que é responsável por toda a comunicação direta com o usuário final. Na camada CCI temos a parte de controle do sistema, que é responsável por controlar toda a informação que vem da camada acima (CIU) e distribuir para as classes que tratam a lógica de negócio. A camada Model é dividida em outras três camadas: CDP, CGT, CGD. Na camada CDP temos todo o mapeamento do domínio do problema. Na camada CGT temos a lógica de negócio, ou seja, onde será tratado o problema. E por fim, na camada CGD possuímos toda a comunicação com a parte de persistência dos dados. Com a divisão do sistema em camadas a manutenção do código fica mais simples, já que cada função é designada em uma parte estabelecida.

Vale ressaltar que para melhorar ainda mais a organização do projeto e também possibilitar o acesso de dois tipos de usuários diferentes, dividimos o sistemas em dois subsistemas: subAluno e subProfessor. Deste modo, os alunos tem acesso a sua própria interface e o mesmo ocorre com o usuário professor (que nesse caso também é um administrador). 

##### Diagrama da Arquitetura
![Alt text](https://github.com/rikes/FotoChamada/blob/master/Diagramas/ArquiteturaSoftwareUML.png?raw=true "Arquitetura de Software")

### 2.2. Projeto Detalhado
OBS: repetir as seções abaixo para cada subsistema
#### 2.2.1.   Projeto da Lógica de Negócio

#### Projeto do Domínio

Atualmente, nos institutos federais espalhados pelo país, a chamada é realizar através de um sistema online. Esse sistema é utilizado por cada professor para registrar a presença dos alunas em uma determinada turma. Porém, o sistema quando instável ou quando ocorre falta de internet, causa transtorno nos professores para realizar uma chamada. Sendo assim, nós propomos uma solução que utiliza a foto tirada com os alunos da turma para realização da chamada do dia.

No diagrama de classes abaixo, é apresentado o diagrama do domínio. O modelo foi totalmente modelado pensando na orientação a objetos na qual temos _Docente_ e _Discente_ herdando características de Pessoa, temos também o relacionamento entre diversas classes.

##### FotoChamada - Diagrama de classes
[![Diagrama de classes.png](https://s5.postimg.org/c24tkajc7/Diagrama_de_classes.png)](https://postimg.org/image/w9i9clgtf/)


####  Projeto da Aplicação
Nesta etapa apresentamos as principais ações realizadas pelo usuário acessando o sistema, o diagrama de sequência visa mostrar um fluxo básico de um caso de uso, enquanto o diagrama de estados visa demonstrar a situação dos objetos ao longo do uso do sistema . Este diagrama vai demonstrator a interação do sistema em um possível cenário real, através de classes, métodos e usuários do sistema.

##### Diagrama de Sequência - Registrar Presença
[![Registrar presença.png](https://s5.postimg.org/lo8ejqy5j/Registrar_presen_a.png)](https://postimg.org/image/v8s16mnhf/)

##### Diagrama de Sequência - Gerar Relatório 
[![Gerar relatório.png](https://s5.postimg.org/lzpuwielj/Gerar_relat_rio.png)](https://postimg.org/image/yr4130odf/)

##### Diagrama de Sequência - Cadastro de Disciplina
[![Cadastro de disciplina.png](https://s5.postimg.org/mmk68am3r/Cadastro_de_disciplina.png)](https://postimg.org/image/3u8b4pppf/)

#### Diagrama de Sequência - Alterar registro de chamada

Neste último diagrama de sequência demonstramos como um aluno pode requisitar a alteração de um registro de chamado realizado pelo professor. O objetivo é ter um formulário para o aluno justificar a sua falta, seja por não estar na sala no momento da aula ou por erro do sistema ao não conseguir identificar o usuário.
[![Sequencia - Alterar Registro de chamada.png](https://s5.postimg.org/4k9xjf0pz/Sequencia_-_Alterar_Registro_de_chamada.png)](https://postimg.org/image/nclsmzx43/)

#### Diagrama de sequência - Identificar alunos

Neste último diagrama de sequência demonstramos como o nosso sistema faz a identificação da pessoa. Importante dizer que ele não diz quem é a pessoa, pois ainda não foi realizada a persistência dos dados, ele identifica se há pessoas na foto, desenhando assim um retângulo sobre seu rosto. A identificação pode ser feita tanto carregando uma imagem como utilizando a câmera do dispositivo, lembrando que se trata de uma aplicação Universal App, podendo funcionar em toda a plataforma Microsoft (xbox, Windows Phone 10, Windows 10, Surface).

[![Sequencia - Identificar pessoas.png](https://s5.postimg.org/bcq4ereqv/Sequencia_-_Identificar_pessoas.png)](https://postimg.org/image/5bsfhos4j/)

#### 2.2.2. Projeto da Interface com Usuário
#### Projeto da Visão
Abaixo apresentamos os protótipos de telas do sistema FotoChamada <br>

##### Tela de Login
![Alt text](https://github.com/rikes/FotoChamada/blob/master/telas/Login.PNG?raw=true "Login")

##### Tela de cadastros (Aluno/Disciplina)
![Alt text](https://github.com/rikes/FotoChamada/blob/master/telas/Cadastros.PNG?raw=true "Cadastros")

##### Fluxo Básico
![Alt text](https://github.com/rikes/FotoChamada/blob/master/telas/Fluxo%20básico.PNG?raw=true "Fluxo Básico")

##### Tela de Relatório de presença
![Alt text](https://github.com/rikes/FotoChamada/blob/master/telas/Relatório.PNG?raw=true "Relatório")

Link do Projeto das telas no balsamiq: https://fotochamada.mybalsamiq.com/projects/fotochamada/grid<br>

#### Tela do projeto
A imagem a seguir mostra o protótipo do sistema, onde temos uma tela com opção de carregar uma imagem ou tira-lá utilizando a câmera do dispositivo. Ao lado da foto há um campo para exibir informações, a ideia é exibir as pessoas identificadas na foto carregada, nesta fase atual do projeto conseguimos implementar a identificação dos rostos e sua expressão.

[![PrintScreen Tela.png](https://s5.postimg.org/ad4x3pief/Print_Screen_Tela.png)](https://postimg.org/image/rqf7ikdpf/)
 

##### Projeto da Interação Humana

Conforme descrito na seção sobre a arquitetura do sistemas, optamos por utilizar o padrão MVC (Model-View-Controler). Sendo assim, conforme os diagramas abaixo, separamos as classes em diferentes níveis. Os diagramas abaixo representam as classes de visão, controle e as classes responsáveis pelo gerenciamento das tarefas. 

Optamos por utilizar apenas uma classe controladora em cada subsistema, visto que a complexidade gerenciada não torna necessário a criação de outras classes controladoras. A função desse controlador, para cada subsistema, é realizar a comunicação entre as classes de visão e as gerenciadoras de tarefas.

![Alt text](https://github.com/rikes/FotoChamada/blob/master/Diagramas/DiagramaInterfaceProfessor.png?raw=true "IU Professor")

![Alt text](https://github.com/rikes/FotoChamada/blob/master/Diagramas/DiagramaInterfaceAluno.png?raw=true "IU Aluno")

#### Estados de Navegação

##### SubSistema: subProfessor
![DiagramaEstadoRegistrarPresen%C3%A7a.png](https://github.com/rikes/FotoChamada/blob/master/Diagramas/DiagramaEstadoRegistrarPresen%C3%A7a.png?raw=true)

##### SubSistema: subAluno
[![Digrama de estados - aluno.png](https://s5.postimg.org/span14l0n/Digrama_de_estados_-_aluno.png)](https://postimg.org/image/zfr4ak86b/)

#### 2.2.3.  Projeto da Persistência de Dados

Para persistir os objetos do sistema iremos utilizar um banco de dados relacional, utilizando a API **OLE DB** desenvolvida pela Microsoft. Essa API representa uma biblioteca de interface COM que permite o acesso universal a diversas fontes de dados. Optamos por utilizar o Padrão DAO, e utilizamos a interface GenericDAO, apresentado no modelo abaixo, que já trata os principais comportamentos das classes de persistência (incluir, alterar e deletar). Usando esse padrão cada classe a ser persistida tem uma classe de persistência equivalente, responsável pela interação com o banco de dados relacional. A Figura abaixo mostra o projeto de persistência de Dados do sistema e o modelo lógico do banco de dados.

![Alt text](https://github.com/rikes/FotoChamada/blob/master/Diagramas/DiagramaPersistencia.png?raw=true "Diagrama de Persistência de dados")

##### Modelo lógico
[![Modelo lógico - Fotochamada.png](https://s5.postimg.org/62q984dbb/Modelo_l_gico_-_Fotochamada.png)](https://postimg.org/image/bqwjz0hnn/)

O script de inserção das tabelas se encontra no link abaixo:
[Script Banco de Dados - FotoChamada](https://github.com/rikes/FotoChamada/blob/master/createScript.sql)

#### 2.4.   Padrões
##### Padrões Arquiteturais
##### Padrões de Projeto

No diagrama abaixo é destacado o padrão de projeto método fábrica que foi utilizado para melhorar a coesão e diminuir o acoplamento entre as clases do sistema. O pode-se notar a classe FabricaDeFormatos cria os objetos FormatoPng, FormatoJpeg e FormatoGif tirando a dependencia entre a classes Main e essas classes. Vale ressaltar que o padrão utiliza um Interface Formato para diminiuir o acoplamento entre as classes.

##### Fábrica
![Alt text](https://github.com/felipefo/poo2/blob/master/Padroes_de_Projeto/Cria%C3%A7%C3%A3o/metodo_fabrica/ImagemMetodoFabrica/padrao_metodo_fabrica_conversao_imagem.png)
