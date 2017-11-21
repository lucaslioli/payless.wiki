# 1. Objetivo do teste
Este documento visa apresentar os testes da primeira versão da aplicação PayLess com usuários. Nele serão apresentadas as tarefas propostas, usuários selecionados, questionário aplicado e os resultados alcançados. Os objetivos dos testes com usuários são para identificar erros de desenvolvimento, problemas de usabilidade do software, obter sugestões de melhorias e outros problemas que possam existir.

# 2. Tarefas propostas aos usuários
Para realização dos testes foi disponibilizado um arquivo para instalação da aplicação na plataforma android. Não havendo a necessidade de realização de login no software, as atividades propostas foram as seguintes:

| Tarefa 1    | Visualizar estabelecimento no mapa |
|        ---: | :--- |
| Descrição:  | Nesta tarefa o usuário deve localizar a funcionalidade do mapa, abrir dois dos estabelecimentos, e visualizar seus dados. O tempo de execução da tarefa deve ser cronometrado.  |
| Detalhes:   | 1 - Listar os detalhes de um dos estabelecimentos do mapa; <br/> 2 - Retornar ao mapa. |

| Tarefa 2    | Filtro por produtos na lista |
|        ---: | :--- |
| Descrição:  | Nesta tarefa o usuário deve realizar uma busca por um produto na lista de produtos e abrir dois deles para verificar sua localização. O tempo de execução da tarefa deve ser cronometrado. |
| Detalhes:   | 1 - Localizar a listagem de produtos; <br/> 2 - Fazer uma busca pelo produto "Cerveja"; <br/> 3 - Selecionar uma das respostas e verificar onde ela é vendida; <br/> 4 - Retornar à listagem de produtos. |

| Tarefa 3    | Escanear uma nota fiscal |
|        ---: | :--- |
| Descrição:  | Nesta tarefa o usuário deve escanear uma nota fiscal para cadastrar suas informações. O tempo de execução da tarefa deve ser cronometrado. |
| Detalhes:   | 1 - Localizar a funcionalidade do Scanner; <br/> 2 - Escanear uma nota fiscal. |

# 3. Usuários selecionados
A aplicação dos testes foi realizada juntamente com os demais colegas da disciplina de Projeto de Software II, onde cada equipe levou sua versão de teste de suas respectivas aplicações. Os alunos foram divididos em dois grupos, onde cada aluno ficou responsável por testar cada um dos produtos do outro grupo. Desta forma, ocorreriam pelo menos 3 testes para cada equipe.

# 4. Questionário realizado
Para medir os resultados dos teste com usuário, foi disponibilizado um formulário online com três questões para cada uma das tarefas criadas, sendo elas:
1. Tempo até o usuário terminar de realizar a interação?
2. Na escala abaixo como o usuário avalia a usabilidade desta funcionalidade
   - Ruim (difícil de usar);
   - Regular;
   - Boa (relativamente fácil de usar);
   - Excelente (bastante simples e intuitiva).
3. Quais as recomendações do usuário em relação à funcionalidade?

Depois aplicação das questões relacionadas às tarefas específicas, foram realizada uma análise geral sobre a aplicação, tendo por objetivo coletar as impressões e considerações gerais do usuário em relação à aplicação e suas funcionalidades. Os questionamentos desta seção foram os seguintes:

1. Na escala abaixo como o usuário avalia de modo geral sua experiência com o aplicativo?
   - Ruim (difícil de usar);
   - Regular;
   - Boa (relativamente fácil de usar);
   - Excelente (bastante simples e intuitiva).
2. Existem funcionalidades que o aplicativo deveria contemplar que ainda não estão presentes?
3. Em relação às interfaces do aplicativo e as funcionalidades presentes quais características deveriam ser implementadas de maneira diferente?

# 5. Resultados alcançados
Através das respostas obtidas com o questionário, foi possível analisar a primeira impressão e percepção do usuário perante à aplicação. Para as questões objetivas, onde foi avaliada a usabilidade de cada tarefa de maneira geral, obtivemos as seguintes respostas:
![Respostas da Tarefa 1](http://ap.imagensbrasil.org/images/2017/11/21/tarefa-1.png)
**<p align="center">Figura 1: Respostas para a Tarefa 1</p>**
![Respostas da Tarefa 2](http://ap.imagensbrasil.org/images/2017/11/21/tarefa-2.png)
**<p align="center">Figura 2: Respostas para a Tarefa 2</p>**

A Tarefa 3 recebeu respostas iguais às da Tarefa 1, sendo assim, a apresentação deste gráfico não se torna necessária.

A partir da realização dos testes foi possível observar que a aplicação ainda tem muitas questões de usabilidade que ainda podem ser melhoradas, como por exemplo melhorar as mensagens de retorno do servidor, inclusão de loaders enquanto os conteúdos são carregados, e o esclarecimento das funcionalidades. Para a maioria dessas questões já foram criadas issues no repositório, permitindo assim um maior controle do que está sendo atualizado.

Para a avaliação geral da aplicação, foram obtidas as seguintes respostas:
![Respostas da Análise Geral](http://ap.imagensbrasil.org/images/2017/11/21/geral.png)
**<p align="center">Figura 2: Respostas para a análise geral da aplicação</p>**