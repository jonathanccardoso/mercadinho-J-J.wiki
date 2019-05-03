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
# QUERYS

- create database mercado;

- create table mercado(id_mercado serial PRIMARY KEY, nome varchar (50) NOT NULL, CPNJ varchar (50) NOT NULL);

create table cliente(id_cliente serial primary key, nome varchar (50) NOT NULL, endereco varchar (50), constraint fk_Mercado_id_mercado foreing key (id_mercado) references mercado (id_mercado));

create table venda(id_venda serial PRIMARY KEY, valor_total Double (50) NOT NULL, data Date (50) NOT NULL, CONSTRAINT fk_Cliente_id_cliente FOREING KEY (id_cliente) REFERENCES Cliente (id_cliente));

create table Produto(id_produto serial PRIMARY KEY, nome varchar (50) NOT NULL, slote Integer NOT NULL, quantidade Integer NOT NULL, preco Double NOT NULL, CONSTRAINT fk_Mercado_id_mercado FOREING KEY (id_mercado) REFERENCES Mercado (id_mercado));

create table Venda_Produto (fk_Venda_id_venda integer NOT NULL, fk_Produto_id_produto integer NOT NULL, PRIMARY KEY (fk_Venda_id_venda), CONSTRAINT Venda_Produto_fk_Venda_id_venda FOREIGN KEY (fk_Venda_id_venda) REFERENCES Venda (id_venda), CONSTRAINT Venda_Produto_fk_Produto_id_produto FOREIGN KEY (fk_Produto_id_produto) REFERENCES Produto (id_produto));
-->

[Project document](https://docs.google.com/document/d/1Ssbc9bi08FAQNijM3DpLvgjVNkAWoaJbzQD9dIP7Edk/edit)