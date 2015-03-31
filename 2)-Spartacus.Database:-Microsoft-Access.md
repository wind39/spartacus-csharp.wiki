Uma coisa interessante que dá pra fazer com a biblioteca Spartacus é acessar diversos bancos de dados diferentes, inclusive o Microsoft Access, que muita gente utiliza até hoje, por já fazer parte da suíte Office e por ser bastante prático e rápido. 

Nesse artigo, vamos continuar com o desenvolvimento da agenda, porém como o nosso objetivo é um aprendizado o mais multi-plataforma possível, vamos demonstrar como conectar-se a um banco de dados Access usando a Spartacus. 

Note que este exemplo funciona apenas no Windows. Quem utiliza Linux, precisará continuar com a conexão SQLite, demonstrada no [artigo anterior](https://github.com/wind39/spartacus/wiki/1)-Spartacus.Database:-SQLite-(introdu%C3%A7%C3%A3o-ao-namespace)). 

Também estou assumindo que você leu o artigo anterior, e sabe como referenciar a Spartacus no seu projeto. Lembre-se de utilizar sempre a versão mais recente, que pode ser encontrada na [minha página](http://williamivanski.com.br/spartacus.html). 


###1) Baixe o banco de dados de exemplo

Como no artigo anterior, eu também criei um banco de dados de exemplo no Access. Você precisa baixá-lo [clicando aqui](http://williamivanski.com.br/spartacus/ex02/basecadastro.mdb). Você poderá abri-lo em qualquer versão do Microsoft Access para ver seu conteúdo. 


###2) Crie um projeto novo e referencie a biblioteca Spartacus

Já expliquei no artigo anterior como criar um projeto novo em uma IDE e como referenciar a Spartacus nesse projeto :) 


###3) Programe em C# !

Agora é que vem a parte divertida. Vamos usar a mesma ideia do artigo anterior, vamos listar todo o conteúdo da tabela estados. Lembre-se que no artigo anterior, utilizamos a Spartacus para nos conectarmos a um banco SQLite. 

Veja como ficou o código do artigo anterior: 

    Spartacus.Database.Generic v_database;
    v_database = new Spartacus.Database.Sqlite("basecadastro.db");
    foreach (System.Data.DataRow r in v_database.Query("select * from estados", null).Rows)
        Console.WriteLine("{0} {1} {2}", r[0].ToString(), r[1].ToString(), r[2].ToString());

Agora veja como fica o código para fazer a mesma coisa, porém se conectando a um banco de dados Access: 

    Spartacus.Database.Generic v_database;
    v_database = new Spartacus.Database.Oledb("Access", null, null, "basecadastro.mdb", null, null);
    foreach (System.Data.DataRow r in v_database.Query("select * from estados", null).Rows)
        Console.WriteLine("{0} {1} {2}", r[0].ToString(), r[1].ToString(), r[2].ToString());

Note que a única linha diferente é a segunda linha, que instancia a variável v_database. Antes escolhemos uma conexão SQLite, e dessa vez escolhemos uma conexão OLEDB, passando a opção Access. Veja o resultado da execução do programa:

![](http://williamivanski.com.br/spartacus/ex02/imagem01.png)

E digo mais, via OLEDB no Windows, a Spartacus consegue se conectar a qualquer banco de dados, desde que esteja instalado o driver OLEDB específico. No caso do Access, o driver OLEDB para Access já é instalado no momento em que o Office é instalado. 

A conexão OLEDB da Spartacus não funciona no Linux, porém no Linux podemos utilizar a conexão ODBC, que funciona da mesma forma. 

Mas a Spartacus também possui conexões built-in, que não precisam de driver específico: 

- Firebird; 
- PostgreSQL; 
- MySQL; 
- SQLite;
- Oracle.