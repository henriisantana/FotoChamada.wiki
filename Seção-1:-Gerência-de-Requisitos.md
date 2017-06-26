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
| RF01 | Eu, como professor, gostaria de me cadastrar no sistema. | alta| 5 |
| RF02 | EU, como professor, gostaria de cadastrar as disciplinas na qual eu lesiono para aquele período/turma. | alta | 5 |
| RF03 | Eu, como professor, desejo cadastrar uma turma referente a um semestre. | média | 3 |
| RF04 | Eu, como professor, desejo cadastrar os alunos em uma determinada disciplina . | média | 3 |
| RF05 | EU, como professor, posso excluir disciplinas na qual eu cadastrei. | média | 2 |
| RF06 | Eu, como professor, desejo excluir uma turma cadastrada anteriormente. | média | 2 |
| RF07 | Eu, como professor, desejo registrar a presença dos alunos utilizando recursos que capturam imagens . | alta | 5 |
| RF08 | EU, como professor, posso editar o registro de presenças. | alta | 4 |
| RF09 | Eu, como professor, desejo ao final do semestre obter um relatório com a relação de aluno e presença. | alta | 4 |



### 4.2	Requisitos Não Funcionais

| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | A interface do sistema será objetiva e intuitiva | Alta | 2 | Facilidade de Operação | Funcionalidade |
| RNF02 | O usuário terá indicativo de login. | Alta | 3 | Segurança | Sistema |
| RNF03 | O sistema deverá retornar mensagens ao usuário em no máximo 2 segundos | Alta | 3 | Eficiência de Tempo | Sistema |
| RNF04 | O relatório deverá seguir um padrão com informações do aluno, professor e disciplina em seu cabeçalho e seguir o formato de tabela. | Média | 3 | Facilidade de Operação | Funcionalidade |
| RNF05 | Relatórios e interface do sistema devem ter o logo do Ifes. | Média | 3 | Designer | Funcionalidade |
| RNF06 | O sistema deve  estar preparado para uma versão _mobile_ | Alta | 4 |  | Sistema |

### 4.3	Regras de Negócio


| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | O login do usuário expira com 5 minutos de inatividade ou ao fechar o sistema. | Alta |
| RN02 | O aluno precisa ter 75% de presença para ser considerado aprovado por presença. | Alta |
| RN03 | O aluno deve ter 0 ou um presença por dia. | Média |
| RN04 | O professor estará relacionado a no máximo quatro disciplinas.  | Média |
| RN05 | O relatório deverá ser em formado PDF. | Média |


# Desenvolvimento do Sistema

## 1. Análise de Sistemas:

### 1.1 Subsistemas

![DiagramaSubSistema.png](https://github.com/rikes/FotoChamada/blob/master/Diagramas/DiagramaSubSistema.png?raw=true "Subsistema")

### 1.2 Casos de Uso
#### Caso de Uso do Subsistema controleProfessor:

Registrar Presença

    1. O professor deseja acessar o sitema.
    2. O professor seleciona a turma que será registrada a presença.
    3. O professor informa o modo de registro de chamada:
        3.a. Utilizar a câmera.
        3.b. Carregar uma imagem.
    3.1 O professor não selecionou nenhuma imagem:
        3.a O professor clica no botão registrar presença.
        3.b O sistema deve enviar uma mensagem informando que não arquivo carregado.
    3.2 O sistema não reconheceu nenhum pessoa na foto:
        3.a O sistema deve enviar uma mensagem informando que não foram identificado rostos naquela foto carregada.
    4. O sistema registra a presença dos alunos cadastrados que estão na imagem.
    5. O sistema retorna uma mensagem de sucesso e volta para tela da turma selecionada.

#### Diagrama casos de uso
![DiagramaCasoUso.png](https://github.com/rikes/FotoChamada/blob/master/Diagramas/DiagramaCasoUso.png?raw=true "Caso de Uso 1")

### 1.3  Modelagem Estrutural

#### Modelo Conceitual do Sistema
![DiagramaAnalise.png](https://github.com/rikes/FotoChamada/blob/master/Diagramas/DiagramaAnalise.png?raw=true "Modelo Conceitual")

### 1.4  Modelagem Comportamental

![DiagramaEstadoRegistrarPresen%C3%A7a.png](https://github.com/rikes/FotoChamada/blob/master/Diagramas/DiagramaEstadoRegistrarPresen%C3%A7a.png?raw=true "Modelo Comportamental")

### 1.5  Dicionário de Dados

[classe/entidade]: [descrição da classe]
    
    EXEMPLO:
    CLIENTE: classe/entidade que representa as informações relativas ao cliente<br>
    CPF: atributo que representa o número de Cadastro de Pessoa Física para cada cliente da empresa.<br>
    