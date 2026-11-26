# Views

São tabelas virtuais que armazenam o resultado de uma consulta (`SELECT`). Permitem consultar dados de uma ou mais tabelas como se fossem uma única tabela.

Os dados não são armazenados diretamente na View, mas obtidos das tabelas utilizadas na consulta.

## Estrutura/Sintaxe

```sql
-- Criar
create view <nome_view> as
select <colunas>
from <tabela>
where <condicao>;

-- Consultar
select * from <nome_view>;

-- Excluir
drop view <nome_view>;
```

`create view` - Cria uma View com um nome e uma consulta associada.

`as` - Define a consulta que será utilizada pela View.

`drop view` - Exclui uma View do banco de dados.

### Exemplo

```sql
-- Criar
create view locais_sp as
select cidade, estado, regiao
from locais
where estado = 'SP';
```

```sql
-- Consultar
select * from locais_sp;
```