![Logo da Ciberdidática](https://uploaddeimagens.com.br/images/001/237/361/original/logotipoPreenchido.png?1515082284)

***

&nbsp;&nbsp;&nbsp;&nbsp;Na **figura 1** exibe a modelagem de banco de dados completa,para isso iremos dividir esse diagrama em varias partes para simplificar o entendimento das tabelas e seus relacionamentos entre si.

<img src="https://uploaddeimagens.com.br/images/001/237/658/original/er2.png?1515094148" alt="ER - Diagrama entidade relacionamento" title="Clique para ampliar">
  <p align="center"> 
    <b>Figura 1 - ER - Diagrama entidade relacionamento</b> 
  </p> 
</img>

&nbsp;&nbsp;&nbsp;&nbsp;O “Niveis de acesso de professores” exibido na **figura 2** demostra os relacionamentos de “professor”, “grupo” e “permissao”.

&nbsp;&nbsp;&nbsp;&nbsp;A tabela “professor” tem o relacionamento “Muitos pra Muitos” com a tabela “grupo” ou seja, um “professor” pode ter vários “grupo” e o “grupo” pode ter vários “professor” assim uma nova tabela é necessária para aplicar esse relacionamento “professor_grupo”. Esse relacionamento serve para definir o nível do “grupo” do “professor”, se ele é “Professor” ou “Administrador”

&nbsp;&nbsp;&nbsp;&nbsp;A tabela “grupo” tem o relacionamento “Muitos pra Muitos” com a tabela “permissao” ou seja, um “grupo” pode ter várias “permissao” e a “permissao” pode ter vários “grupo” assim uma nova tabela é necessária para aplicar esse relacionamento “grupo_permissao”. Esse relacionamento serve para definir as “permissao” de cada “grupo” compõem.


<img src="https://uploaddeimagens.com.br/images/001/237/698/original/niveisDeAcessoDeProfessores.png?1515096366" alt="Níveis de acesso de professores" title="Clique para ampliar">
  <p align="center"> 
    <b>Figura 2 - Níveis de acesso de professores</b> 
  </p> 
</img>

“ ”
&nbsp;&nbsp;&nbsp;&nbsp;