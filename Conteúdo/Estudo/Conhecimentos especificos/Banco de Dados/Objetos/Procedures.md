# Stored Procedures

Blocos de código que executam alguma ação especifica dentro do nosso BD

## Estrutura/Sintaxe

```sql
-- Criar
d`elimiter $$
create procedure nome_procedure(parametros)
begin

-- codigo

end $$
delimiter ;

-- Executar
call insere_locais('valor', 'valor', 'valor')
```

`delimiter $$` - Altera o delimitador para $$
`delimiter ;` - Altera o delimitador para o padrão ;


`sql create procedure nome_procedure(parametros)` - Cria a Procedure com um nome e parametros

### Exemplo
```sql
-- Criar
delimiter $$
create procedure insere_locais(c varchar(100), e varchar(100), r varchar(100))
begin

    insert into locais(cidade, estado, regiao)
    values(c, e, r);
    select * from locais;

end $$
delimiter ;
```

```sql
-- Executar
call insere_locais('Santos', 'SP', 'Sudeste')
```

