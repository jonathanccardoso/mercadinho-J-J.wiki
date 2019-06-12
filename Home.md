# Welcome to the Gerenciamento de Mercado wiki!

## Good Practice

- git checkout -b branch-name
- git push origin branch-name

- (merge references issue)

- (close issue references branch)
- git branch -d branch-name (deelete local)
-  git push origin :branch-name (delete remote)

<!-- db-heroku 

'port' 5432
'database' d73vqh8jsme9la 
'user' wawmbiizuephkm 
'password' 97a1b7673d5c9db6ee0f0a30aca61a08eafad7f0ced24ae9f4d86898a92f98be 

-->

<!--

# adcicionar banco
create table cliente(
    id_cliente serial,
    nome varchar (50) NOT NULL, 
    endereco varchar (50),
    divida decimal (5,2) NOT NULL,
    CONSTRAINT pk_cliente PRIMARY KEY(id_cliente)
);

create table venda(
    id_venda serial,
    valor_total decimal (5,2) NOT NULL,
    data_venda Date NOT NULL,
    debito boolean not null,
    id_cliente integer,
    CONSTRAINT pk_venda PRIMARY KEY(id_venda),
    CONSTRAINT fk_Cliente_id_cliente FOREIGN KEY (id_cliente) REFERENCES Cliente (id_cliente)
);

create table produto(
    slote serial,
    nome varchar (50) NOT NULL,
    quantidade Integer NOT NULL, 
    preco decimal (10,2) NOT NULL,
    CONSTRAINT pk_produto PRIMARY KEY (id_produto)
);

create table item_venda(
    produto varchar (50), 
    quantidade Integer NOT NULL, 
    fk_Venda_id_venda integer,
    fk_Produto_id_produto integer, 
    CONSTRAINT pk_Venda_venda PRIMARY KEY (fk_Venda_id_venda, fk_Produto_id_produto), 
    CONSTRAINT Venda_Produto_fk_Venda_id_venda FOREIGN KEY (fk_Venda_id_venda) REFERENCES venda (id_venda), 
    CONSTRAINT Venda_Produto_fk_Produto_id_produto FOREIGN KEY (fk_Produto_id_produto) REFERENCES produto (id_produto)
);

# connection
## https://github.com/rickyalbuq/CrushManager/blob/master/src/crushmanager/motor/Conexao.java
# DAO configurar metodos de insert, delete e update de cada tabela

## https://github.com/rickyalbuq/CrushManager/blob/master/src/crushmanager/controladores/MeuPerfil.java
# VIEWS chamada dos metodos do DAO sempre com try e catch (nos insert e update)

-->

[Project document](https://docs.google.com/document/d/1Ssbc9bi08FAQNijM3DpLvgjVNkAWoaJbzQD9dIP7Edk/edit)