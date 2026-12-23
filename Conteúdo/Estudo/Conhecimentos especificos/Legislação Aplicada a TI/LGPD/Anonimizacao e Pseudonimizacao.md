# Anonimização e Pseudonimização

## Anonimização
É o processo de modificar ou remover **dados identificáveis** de um banco de dados para que os registros não possam mais ser **associados a um indivíduo específico**, considerando os meios técnicos razoáveis e disponíveis.

Principais técnicas: **Generalização**, **Supressão**, **Mascaramento**, **Criptografia** e **Tokenização** (dependendo da possibilidade de reversão).

**Criptografia de Dados** -> "Adriano" = "s%hss1R"

**Tokenização** -> "Adriano" = "Usuário_001"

**Mascaramento** -> "Adriano" = "xxxxano"

## Pseudonimização
É o processo de substituir dados pessoais identificáveis por **identificadores artificiais (pseudônimos)**, de modo que a identificação do indivíduo dependa de informações adicionais, mantidas separadamente e protegidas.

- Dificulta a identificação direta do titular.
- Permite a reidentificação por meio de informações adicionais.
- Os dados continuam sendo considerados **dados pessoais** pela [LGPD](LGPD.md).

**Exemplo:**

Nome original: "Adriano" = "Usuário_001"

Informação adicional (chave): "Usuário_001" = "Adriano"

### Diferenças principais

| Anonimização                                                | Pseudonimização                                     |
| ----------------------------------------------------------- | --------------------------------------------------- |
| Impede a identificação por meios razoáveis.                 | Dificulta a identificação direta.                   |
| Não permite reidentificação por meios razoáveis.            | Permite reidentificação com informações adicionais. |
| Dados deixam de ser pessoais se a anonimização for efetiva. | Dados continuam sendo pessoais.                     |
| Busca impedir a identificação do titular.                   | Busca reduzir o risco de identificação.             |

**Macete para concurso:**
- **Anonimização:** não é possível identificar o titular por meios razoáveis.
- **Pseudonimização:** é possível identificar o titular utilizando informações adicionais.