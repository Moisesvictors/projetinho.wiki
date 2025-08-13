Estou fazendo a 1ª versão do meu sistema de requisição.

Aqui irei documentar e anotar duvidas e o que eu fiz durante o processo.

Necessidade: Depois de 4 anos trabalhando como Auxiliar de Almoxarife eu notei que mesmo que os métodos construtivos evoluem conforme o passar dos anos, a metodologia referente à alguns setores se mantém arcaicas e desvalorizadas.
Contudo juntei algumas necessidades que encontrei nesse tempo e que algumas linhas de código se tornariam melhores de manusear, dito isso, segue a lista de necessidades encontradas:

1ª Impressão de papel desnecessário.
2ª Falhas no levantamento do que foi utilizado.
3ª Tempo de conferência 
4ª Falta de armazenagem correta. 

Lógica do Sistema: 
O Sistema (ainda sem linguagem definida) irá fazer com que os usuários principais (Encarregados de Obras) solicite um determinado material sem precisar da necessidade de papel, e sim pelo sistema, há de ser simples pois deve atender pessoas "leigas".
Além disso a depender da função do Encarregado ele terá acesso à uma determinada lista de materiais. Por exemplo, o Encarregado da Parte Elétrica, terá acesso apenas aos materiais elétricos, e assim com os demais. 
Também quando o material for requisitado pelo encarregado, deverá apareecer em um monitor no almoxarifado: O nome do Material, a quantidade e quem a solcitação, de forma explicita e clara; Isso servirá para agilizar a separação do item.  
Por fim o sistema deve exibir um relatório mensal do que cada encarregado solicitou durante esse período. 

Aparência e Páginas: O Sistema inicialmente desenvolvido para uma construtora (mas não apenas) deve apresentar 3 principais páginas para usuários comuns, sendo elas:  Pagina de Cadastro --> Pagina de Login --> Acesso a Página de Requisição (com botão de "Sair").
Para Administrados do Sistema deverão ter 2 páginas principais, sendo elas: Pagina de Login --> Pagina de Edição à acesso de Usuários. (OS ADMINISTRADORES TEM OS MESMOS ACESSOS QUE OS USUÁRIOS); A aparência deve simples e intuitiva com espectros de cores neutras, dessa forma utilizarei como base inicial o projeto do @Augusto9260 https://github.com/Augusto9260/React-Native-Login/tree/master.

Funcionalidades e caracterisitca banco de dados: CRUD: Criar, Inserir, Atualizar, Deletar. Os materiais poderão ser inseridos em formato de tabela, sendo uma para Nome do Item, outra para código do item, outra tipo de unidade do item e por fim, quantidade do item a ser solicitado. 


Tempo: O tempo necessário para realizar o Projeto será de 4 a 6 meses, a depender da minha disponibilidade, como esse software será indenpendente, não posso me dedicar apenas à isso.


***
Acredito que com todas as caracteristicas citadas acima, hoje, 13/08/2025 iriei iniciar meu código com JavaScript e Python para a minha base; após criar a pasta irei nomea-la como "Requisição" e seguirá o seguinte padrão.

REQUISIÇÃO/
├── database.py
├── main.py
├── requirements.txt
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── monitor.html
└── venv/


