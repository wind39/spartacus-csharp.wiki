Se você está familiarizado com C#, sabe que um namespace agrega várias classes com um propósito comum. O propósito do Spartacus.Database é fornecer ferramentas para permitir o acesso a vários bancos de dados diferentes, da mesma forma. Isso é feito através de abstração. 

Usando esse namespace, você poderá escrever aplicativos que funcionarão em muitos bancos de dados diferentes, mudando apenas a linha de código que informa qual banco de dados será utilizado. É claro, você poderá implementar um arquivo de configuração para essa finalidade. 

No momento, a Spartacus.Database conecta-se diretamente aos seguintes SGBDs (Sistemas Gerenciadores de Bancos de Dados): 

* Firebird; 
* PostgreSQL; 
* MySQL; 
* SQLite. 

Também é possível conectar-se a muitos outros bancos de dados via ODBC e OLEDB, inclusive Oracle. 

Nesse artigo vamos iniciar o desenvolvimento de uma agenda que armazena suas informações num banco de dados, usando a biblioteca Spartacus. Rodaremos os exemplos no Linux, mas deve funcionar de forma semelhante no Windows. 

Para começar, você precisará fazer o seguinte: 


##1) Baixe a biblioteca Spartacus

Sempre publico a versão mais recente da biblioteca Spartacus na [minha página](http://williamivanski.com.br/spartacus.html). Entre lá e baixe a versão atualizada. 
É um pacote zip, então você precisa baixar em algum lugar do seu computador e depois descompactar usando o seu descompactador preferido. 


##2) Baixe o arquivo de banco de dados de exemplo

Criei um arquivo de banco de dados de exemplo chamado "basecadastro.db", que poderá ser baixado por [este link](http://williamivanski.com.br/spartacus/ex01/basecadastro.db). Você precisa fazer o download em algum local temporário no seu computador. 

Estou assumindo que você já tem uma certa familiaridade com bancos de dados. Esse arquivo que você baixou já tem 3 tabelas povoadas (não se preocupe, mostrarei como criar um arquivo de banco de dados no próximo artigo): 

- **PAISES**, com as colunas PAIS_ST_CODIGO e PAIS_ST_NOME; 
- **ESTADOS**, com as colunas UF_IN_CODIGO, UF_ST_SIGLA e UF_ST_NOME; 
- **MUNICIPIOS**, com as colunas UF_IN_CODIGO, MUN_IN_CODIGO e MUN_ST_NOME. 

Note a padronização no nome das colunas. São 3 partes, separadas por underline. A primeira é o apelido da tabela, a segunda é o tipo do campo (no caso, ST para string e IN para inteiro) e a terceira parte é o nome do campo propriamente dito, que deve descrever brevemente o objetivo do campo. 


##3) Crie um novo projeto em sua IDE de preferência

Você pode utilizar o MonoDevelop (se estiver usando Linux) ou o Visual C# Express (se estiver usando Windows). Também é possível compilar os fontes manualmente, sem necessidade de IDE. Também estou assumindo que você já instalou o Mono (se estiver usando Linux) ou o .NET (se estiver usando Windows). Mais detalhes sobre isso no meu [Curso de Programação C# para iniciantes](http://williamivanski.com.br/curso.html). 

Eu estarei utilizando o MonoDevelop. Criei um projeto novo chamado "Exemplo01" em uma solução nova chamada "ExemplosSpartacus", conforme imagem abaixo. 

![](http://artigos.65133.x6.nabble.com/file/n4/imagem01.png;cid=1426885184517-249)