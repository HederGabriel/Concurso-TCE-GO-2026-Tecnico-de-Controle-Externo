# Triggers
São gatilhos que são disparados automaticamente quando acontecer um evento especifico no nosso BD.

## Estrutura/Sintaxe
```sql
delimiter $$
create trigger <nome>
    before -- ou after
    insert -- ação que ativa o gatilho, pode ser "insert", "delete"ou "update"
on <tabela>
for each row

begin
    -- código
end $$

delimiter ;
```