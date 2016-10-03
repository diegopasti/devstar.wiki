# Código Fonte

### Projeto e Arquitetura
O projeto DevStar está sendo desenvolvido inteiramente orientado à objetos utilizando a linguagem Python com o framework Django com arquitetura de projeto baseada no conhecido model-view-controller. A escolha de linguagem e arquitetura para o projeto se mostrou a mais viável tendo em vista as limitações de tempo e escopo do mesmo.

### Legibilidade e manutenabilidade
A escrita do código leva em consideração diversos conceitos e boas práticas indicadas para um código limpo, a linguagem utilizada no código é basicamente o Português, salvo pequenas exceções consideradas jargões do próprio meio. 

### Persistência 
A persistência de dados é feita por um controlador do django que mapeia os modelos definidos em Python para entidades no banco de dados através de um arquivo de configuração. Nesse arquivo são especificados o tipo do banco de dado, endereço (caso esteja remoto), usuário, senha. O Object Relational Manager do Django é muito bem avaliado e possui integração com os principais bancos de dados, para os recursos mais comum a todos mas disponibiliza um canal para envios de comandos diretos para query mais elaboradas. 
Durante o carregamento do programa os conectores com o banco de dados é feito automaticamente e a partir de então o ORM Django está disponível para auxiliar na persistência dos dados.

### Testes
O projeto tem passado por muitas revisões (praticamente reescrita de quase todo o projeto) e juntamente com muitas outras atividades não previstas não foi possivel iniciar a escrita dos testes. Os testes de software devem cobrir e garantir o funcionamento do comportamento externo dos requisitos solicitados, contudo boa parte desses requisitos tem passado por continua revisão em virtude das limitações do escopo como projeto de conclusão de curso.