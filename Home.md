# Welcome to the Gerenciamento de Mercado wiki!

## Good Practice

- git checkout -b branch-name
- git push origin branch-name
- (merge references issue)
- (close issue references branch)

<!-- db-heroku 

'port' 5432
'database' d73vqh8jsme9la 
'user' wawmbiizuephkm 
'password' 97a1b7673d5c9db6ee0f0a30aca61a08eafad7f0ced24ae9f4d86898a92f98be 

-->
<!--

- RETIRA TABLE MERCADO
- (RELAÇÃO) CHAMA-SE item_venda (com produto_nome, produto_quantidade)

create database mercado;

create table mercado(
    id_mercado serial,
    nome varchar (50) NOT NULL,
    CPNJ varchar (50) NOT NULL,
    CONSTRAINT pk_mercado PRIMARY KEY(id_mercado)
);

create table cliente(
    id_cliente serial, 
    nome varchar (50) NOT NULL, 
    endereco varchar (50), 
    id_mercado integer,
    CONSTRAINT pk_cliente PRIMARY KEY(id_cliente),
    constraint fk_Mercado_id_mercado foreign key (id_mercado) references mercado (id_mercado)
);

create table venda(
    id_venda serial,
    valor_total float NOT NULL,
    data_venda Date NOT NULL,
    id_cliente integer,
    CONSTRAINT pk_venda PRIMARY KEY(id_venda),
    CONSTRAINT fk_Cliente_id_cliente FOREIGN KEY (id_cliente) REFERENCES Cliente (id_cliente)
);

create table produto(
    id_produto serial, 
    nome varchar (50) NOT NULL, 
    slote Integer NOT NULL, 
    quantidade Integer NOT NULL, 
    preco float NOT NULL, 
    id_mercado Integer,
    CONSTRAINT pk_produto PRIMARY KEY (id_produto),
    CONSTRAINT fk_Mercado_id_mercado FOREIGN KEY (id_mercado) REFERENCES mercado (id_mercado)
);

create table item_venda (
    produto varchar (50) NOT NULL, 
    quantidade Integer NOT NULL, 
    fk_Venda_id_venda integer not null,
    fk_Produto_id_produto integer not null, 
    CONSTRAINT pk_Venda_venda PRIMARY KEY (fk_Venda_id_venda, fk_Produto_id_produto), 
    CONSTRAINT Venda_Produto_fk_Venda_id_venda FOREIGN KEY (fk_Venda_id_venda) REFERENCES venda (id_venda), 
    CONSTRAINT Venda_Produto_fk_Produto_id_produto FOREIGN KEY (fk_Produto_id_produto) REFERENCES produto (id_produto)
);

-->

[Project document](https://docs.google.com/document/d/1Ssbc9bi08FAQNijM3DpLvgjVNkAWoaJbzQD9dIP7Edk/edit)