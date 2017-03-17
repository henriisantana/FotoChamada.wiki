# Gerência de Requisitos

## 1. Motivação e Propósito do Sistema 
Os requisitos foram levantados com alunos do Instituto Federal do Espírito Santo(IFES) e alguns professores da instituição, o público alvo do nosso sistema. Nosso projeto nasceu com a necessidade de automatizar o registro de alunos presentes em uma determinada disciplina, pois o sistema acadêmico atual possuí uma certa instabilidade. Com a conclusão do projeto não será necessário por exemplo, o repasse de folha para registro de presença, quando por ventura o sistema acadêmico estiver fora do ar.

## 2. Personas
As Personas do projeto foram focadas nos principais beneficiários pelos sistema, aluno e professor. 

> Son Paulo SSJ
[![Persona Paulo SSJ.png](https://s5.postimg.org/6wgx36qg7/Persona_Paulo_SSJ.png)](https://postimg.org/image/4f55vx6jn/)

> Pan
[![Persona Pan.png](https://s5.postimg.org/gfqlwndyf/Persona_Pan.png)](https://postimg.org/image/ol8nut277/)


 

## 3. Minimundo 
   O IFES é instituição de ensino no Espírito Santo, o campus Serra possuí alunos do ensino médio, técnico, superior e pós-graduação. Além disso possui alguns laboratórios voltado a extensão do ensino e pesquisa.

Como em toda instituição de ensino superior existe a necessidade em realizar chamadas, já que segundo o MEC o aluno deve ter no mínimo 75% de presença para a conclusão da disciplina. Atualmente o registro de presença é realizado pelo portal acadêmico, na qual o professor identifica sua disciplina e o sistema retorna uma lista de alunos matriculados nela. 
O problema consiste na estabilidade do sistema, comumente o professor realiza a chamada no fim de suas aulas se o sistema cair o professor será obrigado a passar uma lista de chamada para os alunos, o que gera irritação e perda de tempo por ambas as partes.
A ideia inicial é solucionar este tipo de problema, o professor utilizaria o sistema para o registro de presença dos alunos através de fotos. O sistema será capaz de identificar a pessoa cadastrada na disciplina e presente na foto carregada.


## 4. Requisitos de Usuários

### 4.1	Requisitos Funcionais (Histórias de Usuário)

| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | Eu, como professor gostaria de me cadastrar no sistema e receber uma mensagem de confirmação | alta| 5 |
| RF02 | EU, como professor gostaria de cadastrar as disciplinas na qual eu lesiono. | alta | 5 |
| RF03 | EU, como professor posso editar o registro de presenças. | média | 3 |
| RF04 | EU, como professor posso excluir disciplinas na qual eu cadastrei. | média | 3 |
| RF05 | O sistema  deverá gerar relatórios de presença | média | 3 |

### 4.2	Requisitos Não Funcionais

| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | A interface do sistema será intuitiva | Must | 2 | Facilidade de Operação | Funcionalidade |
| RNF02 | O usuário terá indicativo de login | Should | 3 | Segurança | Funcionalidade |
| RNF03 | O sistema deverá retornar mensagens ao usuário em no máximo 2 segundos | Should | 3 | Eficiência de Tempo | Funcionalidade |
| RNF04 | O relatório deverá seguir um padrão | Should | 3 | Facilidade de Operação | Funcionalidade |

### 4.3	Regras de Negócio

| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | O login do usuário expira com 5 minutos de inatividade ou ao fechar o sistema. | Alta |
| RN02 | Relatórios devem ter o logo do Ifes campus Serra | Baixa |


# Desenvolvimento do Sistema

## 1. Análise de Sistemas:

### 1.1 Subsistemas

inserir diagrama dos subsistemas UML

### 1.2 Modelagem de Casos de uso inserir diagramas dos Casos de Uso (UML) e descrever brevemente.

### 1.3  Modelagem Estrutural (Modelo Conceitual)

ATENÇÃO: USAR Notação Entidade-Relacionamentos se estiver fazendo BD2 e o **diagrama de classes** se estiver fazendo Projeto de Sistemas
![Alt text](https://github.com/discipbd2/topicos-trabalho/blob/master/sample_MC.png?raw=true "Modelo Conceitual")

### 1.4  Modelagem Comportamental

-inserir principais diagramas comportamentais da análise (principalmente, estados)

### 1.5  Dicionário de Dados

[classe/entidade]: [descrição da classe]
    
    EXEMPLO:
    CLIENTE: classe/entidade que representa as informações relativas ao cliente<br>
    CPF: atributo que representa o número de Cadastro de Pessoa Física para cada cliente da empresa.<br>
    