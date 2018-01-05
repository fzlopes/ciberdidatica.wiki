![Logo da Ciberdidática](https://uploaddeimagens.com.br/images/001/237/361/original/logotipoPreenchido.png?1515082284)

***

## Modelagem de banco de dados

&nbsp;&nbsp;&nbsp;&nbsp;Na **figura 1** exibe a modelagem de banco de dados completa,para isso iremos dividir esse diagrama em varias partes para simplificar o entendimento das tabelas e seus relacionamentos entre si.

<img src="https://uploaddeimagens.com.br/images/001/238/923/original/ERAtualizado.png?1515168331" alt="ER - Diagrama entidade relacionamento" title="Clique para ampliar">
  <p align="center"> 
    <b>Figura 1 - ER - Diagrama entidade relacionamento</b> 
  </p> 
</img>

&nbsp;&nbsp;&nbsp;&nbsp;O “Niveis de acesso de professores” exibido na **figura 2** demostra os relacionamentos de “professor”, “grupo” e “permissao”.

&nbsp;&nbsp;&nbsp;&nbsp;A tabela “professor” tem o relacionamento “Muitos pra Muitos” com a tabela “grupo” ou seja, um “professor” pode ter vários “grupo” e o “grupo” pode ter vários “professor” assim uma nova tabela é necessária para aplicar esse relacionamento “professor_grupo”. Esse relacionamento serve para definir o nível do “grupo” do “professor”, se ele é “Professor” ou “Administrador”

&nbsp;&nbsp;&nbsp;&nbsp;A tabela “grupo” tem o relacionamento “Muitos pra Muitos” com a tabela “permissao” ou seja, um “grupo” pode ter várias “permissao” e a “permissao” pode ter vários “grupo” assim uma nova tabela é necessária para aplicar esse relacionamento “grupo_permissao”. Esse relacionamento serve para definir as “permissao” de cada “grupo” compõem.


<img src="https://uploaddeimagens.com.br/images/001/237/698/original/niveisDeAcessoDeProfessores.png?1515096366" alt="Tabelas de níveis de acesso de professores" title="Clique para ampliar">
  <p align="center"> 
    <b>Figura 2 - Tabelas de níveis de acesso de professores</b> 
  </p> 
</img>

&nbsp;&nbsp;&nbsp;&nbsp;Na **figura 3** “Administração de cursos” é mostrado como foi funcionará a administração do curso, um “professor” pode cadastrar muitos “curso”. 

&nbsp;&nbsp;&nbsp;&nbsp;O “curso” possui relacionamento com diversas tabelas “tag”, “modulo”, “aluno” e “item_venda”. Seu relacionamento com a tabela “tag” serve para trabalhar em conjunto com os nomes de “curso” para facilitar a busca por cursos, exemplo: o curso tem seu nome “Java web” e dentro desse curso aborda varias outras tecnologias que trabalham ao lado do java web, com as “tag” você poderá encontrar o curso de Java web buscando por uma dessas tecnologias (“tag”) vinculada ao curso. 

&nbsp;&nbsp;&nbsp;&nbsp;O relacionamento de “curso” pra “modulo” se tem para categorizar os módulos de um curso que por sua vez se encarrega de exibir as aulas dai seu relacionamento com a tabela “aula” demostrando que um “modulo” possui muitas “aula” assim como um “curso” compõem de muitos “modulo”. 

<img src="https://uploaddeimagens.com.br/images/001/237/764/original/AdministracaoDeCursos.png?1515098472" alt="Tabelas de administração de cursos" title="Clique para ampliar">
  <p align="center"> 
    <b>Figura 3 - Tabelas de administração de cursos</b> 
  </p> 
</img>

&nbsp;&nbsp;&nbsp;&nbsp;O relacionamento de “pergunta” com “resposta” apresentado na **figura 4** se tem para prestar suporte (ajudas com duvidas e afins) relacionado diretamente a tabela de “aula”, fazendo assim, cada aula ter suas perguntas para alunos e professores prestar o suporte, uma “pergunta” esta para muitas “resposta”.

<img src="https://uploaddeimagens.com.br/images/001/238/030/original/suporteP.png?1515111227" alt="Tabelas de suporte com perguntas e respostas" title="Clique para ampliar">
  <p align="center"> 
    <b>Figura 4 - Tabelas de suporte com perguntas e respostas</b> 
  </p> 
</img>

&nbsp;&nbsp;&nbsp;&nbsp;A “Aquisição de curso” **figura 5** tem o relacionamentos das tabelas “venda” e “promocao”, tendo a tabela “venda” com um relacionamento de muitos pra muito com a tabela “curso”, assim dando a origem da tabela “item_venda” que surgem com o proposito de poder persistir varias aquisições de cursos numa única venda. 
de muitos pra muitos  

<img src="https://uploaddeimagens.com.br/images/001/238/051/original/aquisicaoDeCursoP.png?1515112058" alt="Tabelas de aquisição de curso" title="Clique para ampliar">
  <p align="center"> 
    <b>Figura 5 - Tabelas de aquisição de curso</b> 
  </p> 
</img>

&nbsp;&nbsp;&nbsp;&nbsp;Na **figura 6** encontra-se as tabelas “aluno”, “cidade” e “estado”. A tabela “aluno” tem relacionamento com a tabela “venda” que tem como objetivo persistir uma venda enquanto o relacionamento com a tabela “curso” se deve para persistir um curso associado a um “aluno”. 

&nbsp;&nbsp;&nbsp;&nbsp;O relacionamento de “aluno” com a tabela de “cidade” se tem para evitar redundância de dado na base de dados, que por sua vez tem o mesmo principio com a tabela “estado” onde um estado possui muitas cidades.

<img src="https://uploaddeimagens.com.br/images/001/238/938/original/AlunoCidadeEstadoP.png?1515169042" alt="Tabela de aluno, cidade e estado" title="Clique para ampliar">
  <p align="center"> 
    <b>Figura 6 - Tabela de aluno, cidade e estado</b> 
  </p> 
</img>
