Se você está familiarizado com C#, sabe que um namespace agrega várias classes com um propósito comum. O propósito do Spartacus.Database é fornecer ferramentas para permitir o acesso a vários bancos de dados diferentes, da mesma forma. Isso é feito através de abstração. 

Usando esse namespace, você poderá escrever aplicativos que funcionarão em muitos bancos de dados diferentes, mudando apenas a linha de código que informa qual banco de dados será utilizado. É claro, você poderá implementar um arquivo de configuração para essa finalidade. 

No momento, a Spartacus.Database conecta-se diretamente aos seguintes SGBDs (Sistemas Gerenciadores de Bancos de Dados): 

* Firebird; 
* PostgreSQL; 
* MySQL; 
* SQLite;
* Oracle.

Também é possível conectar-se a muitos outros bancos de dados via ODBC e OLEDB. 

Nesse artigo vamos iniciar o desenvolvimento de uma agenda que armazena suas informações num banco de dados, usando a biblioteca Spartacus. Rodaremos os exemplos no Linux, mas deve funcionar de forma semelhante no Windows. 

Para começar, você precisará fazer o seguinte: 


###1) Baixe a biblioteca Spartacus

Sempre publico a versão mais recente da biblioteca Spartacus na [minha página](http://williamivanski.com.br/spartacus.html). Entre lá e baixe a versão atualizada. 
É um pacote zip, então você precisa baixar em algum lugar do seu computador e depois descompactar usando o seu descompactador preferido. 


###2) Baixe o arquivo de banco de dados de exemplo

Criei um arquivo de banco de dados de exemplo chamado "basecadastro.db", que poderá ser baixado por [este link](http://williamivanski.com.br/spartacus/ex01/basecadastro.db). Você precisa fazer o download em algum local temporário no seu computador. 

Estou assumindo que você já tem uma certa familiaridade com bancos de dados. Esse arquivo que você baixou já tem 3 tabelas povoadas (não se preocupe, mostrarei como criar um arquivo de banco de dados no próximo artigo): 

- **PAISES**, com as colunas PAIS_ST_CODIGO e PAIS_ST_NOME; 
- **ESTADOS**, com as colunas UF_IN_CODIGO, UF_ST_SIGLA e UF_ST_NOME; 
- **MUNICIPIOS**, com as colunas UF_IN_CODIGO, MUN_IN_CODIGO e MUN_ST_NOME. 

Note a padronização no nome das colunas. São 3 partes, separadas por underline. A primeira é o apelido da tabela, a segunda é o tipo do campo (no caso, ST para string e IN para inteiro) e a terceira parte é o nome do campo propriamente dito, que deve descrever brevemente o objetivo do campo. 


###3) Crie um novo projeto em sua IDE de preferência

Você pode utilizar o MonoDevelop (se estiver usando Linux) ou o Visual C# Express (se estiver usando Windows). Também é possível compilar os fontes manualmente, sem necessidade de IDE. Também estou assumindo que você já instalou o Mono (se estiver usando Linux) ou o .NET (se estiver usando Windows). Mais detalhes sobre isso no meu [Curso de Programação C# para iniciantes](http://williamivanski.com.br/curso.html). 

Eu estarei utilizando o MonoDevelop. Criei um projeto novo chamado "Exemplo01" em uma solução nova chamada "ExemplosSpartacus", conforme imagem abaixo. 

![](http://artigos.65133.x6.nabble.com/file/n4/imagem01.png;cid=1426885184517-249)


###4) Referencie a biblioteca Spartacus no seu projeto

Agora você precisa incluir a biblioteca Spartacus no seu programa. No MonoDevelop, embaixo do nome do seu projeto há uma pastinha chamada "References". Clique nessa pastinha com o botão direito do mouse e em seguida clique em "Edit References". 

Clique na aba ".Net Assembly" e navegue pelas pastas para encontrar onde você descompactou o arquivo zip da Spartacus. Procure o arquivo "Spartacus.dll", clique para selecionar, clique em "Add" para adicionar e clique em OK. 

![](http://artigos.65133.x6.nabble.com/file/n4/imagem02.png;cid=1426885184517-249)

O procedimento é análogo se você estiver usando o Visual C# Express ou Visual Studio. 

Se você conseguiu vincular corretamente, seu projeto deverá estar assim: 

![](http://artigos.65133.x6.nabble.com/file/n4/imagem03.png;cid=1426885184517-249)

**Importante**: Se você está utilizando Linux, você precisará instalar o SQLite. Para Debian e derivados, basta fazer o seguinte comando como root: 

`aptitude install sqlite3`

Se estiver usando Windows, apenas tenha certeza de que o arquivo "sqlite3.dll" esteja presente na pasta "bin/Debug" do seu projeto. 


###5) Referencie os pacotes "System.Data" e "System.Xml"

Clique com o botão direito do mouse na pasta "References" do seu projeto. Clique na aba "Packages". Marque os pacotes System.Data e System.Xml. Em seguida clique em OK. 

Se você conseguiu vincular corretamente, seu projeto deverá estar assim: 

![](http://artigos.65133.x6.nabble.com/file/n4/imagem05.png;cid=1426885184517-249)


###6) Mova o arquivo "basecadastro.db" para dentro da pasta "bin/Debug"

Compile o seu projeto uma vez apertando F8. Agora mova o arquivo "basecadastro.db" que você baixou lá no passo 2 para dentro da pasta bin/Debug do seu projeto. Essa pasta contém o arquivo executável do seu projeto, o arquivo Spartacus.dll e todas as dependências da Spartacus. Deve ficar como na imagem: 

![](http://artigos.65133.x6.nabble.com/file/n4/imagem04.png;cid=1426885184517-249)


###7) Programe em C# !

Agora tudo está configurado para você conseguir conectar-se ao banco de dados. Você precisará declarar um objeto genérico de conexão ao banco de dados, dessa forma: 

`Spartacus.Database.Generic v_database;`

Essa variável será o objeto de conexão genérico com qualquer banco de dados. Ela é uma classe abstrata. Agora escreva: 

`v_database = new Spartacus.Database.Sqlite("basecadastro.db");`

A linha acima instancia o objeto de conexão com banco de dados SQLite, sendo que será conectado ao arquivo "basecadastro.db". Tudo numa linha só! :) 

Em seguida, vamos mostrar na tela todos os estados da tabela ESTADOS. Para isso, basta escrever o seguinte: 

`foreach (System.Data.DataRow r in v_database.Query("select * from estados", null).Rows)`
        `Console.WriteLine("{0} {1} {2}", r[0].ToString(), r[1].ToString(), r[2].ToString());`

Vamos entender cada pedacinho desse trecho de código. 

- `select * from estados` é o código SQL puro, que busca no banco os dados da tabela ESTADOS; 
- `v_database.Query()` é o método da Spartacus que executa uma consulta SQL no banco de dados. Esse método retorna uma System.Data.DataTable, que é um objeto padrão do C# para representar dados; 
- `v_database.Query("select * from estados", null).Rows` contém todas as linhas retornadas pelo banco de dados, ou seja, todos os Estados, um para cada linha; 
- `System.Data.DataRow r` representa uma única linha da tabela de retorno. O comando foreach faz com que, a cada passada, a variável `r` assuma uma linha diferente; 
- `r[0].ToString()` é o valor da primeira coluna, `r[1].ToString()` é o valor da segunda coluna, e `r[2].ToString()` é o valor da terceira coluna. 

O código completo é esse: 

`Spartacus.Database.Generic v_database;`

`v_database = new Spartacus.Database.Sqlite("basecadastro.db");`

`foreach (System.Data.DataRow r in v_database.Query("select * from estados", null).Rows)`
        `Console.WriteLine("{0} {1} {2}", r[0].ToString(), r[1].ToString(), r[2].ToString());`

Se você está usando o Visual Studio, precisa acrescentar o comando `Console.ReadKey()` no final. 

Ao clicar no botão "Play" do MonoDevelop ou apertar F5, o programa utiliza a Spartacus para se conectar com o banco SQLite que está no arquivo "basecadastro.db", executar a consulta que lista todos os dados da tabela ESTADOS, e imprime esses dados no console. Veja a saída abaixo. 

![](http://artigos.65133.x6.nabble.com/file/n4/imagem06.png;cid=1426885184517-249)

Note como, em poucas linhas de código, você conseguiu fazer uma tarefa complexa de se conectar num banco SQLite, listar e imprimir dados contidos nesse banco. Com a Spartacus, essa tarefa ficou simples, você conseguiu fazer em poucas linhas. 

E digo mais: sabe o que teria que mudar para se conectar em outro banco, diferente do SQLite? Apenas uma linha. Isso mesmo, apenas a linha que instancia o objeto de conexão genérico. No momento da instanciação, usando a Spartacus você define em qual banco quer se conectar, e também informa outros dados, como IP do servidor, porta, caminho para o banco de dados, etc. 

Mas, o código do foreach seria exatamente o mesmo. Ou seja, você só precisa se preocupar em qual banco está se conectando no início, depois toda a comunicação com o banco passa a ser genérica. Usando a Spartaucs, o mesmo código vale para qualquer banco de dados. 

Veremos mais exemplos de conexões mais complexas nos próximos artigos. No próximo artigo, avançaremos mais no desenvolvimento da nossa agenda, mapeando os dados necessários para definir nossos contatos, e também como utilizar a Spartacus para listar, inserir, remover e alterar contatos da agenda.