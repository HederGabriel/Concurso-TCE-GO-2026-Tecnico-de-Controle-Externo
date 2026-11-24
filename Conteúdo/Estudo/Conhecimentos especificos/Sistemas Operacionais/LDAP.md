# LDAP (Lightweight Directory Access Protocol)

É um **protocolo de aplicação** utilizado para acessar, consultar e modificar informações em serviços de diretório distribuídos, organizados hierarquicamente.

É bastante utilizado para gerenciamento centralizado de usuários, grupos e recursos de rede.

## Funcionamento

O LDAP utiliza uma arquitetura cliente-servidor:

- **Cliente (DUA):** solicita operações e consultas ao diretório.
- **Servidor (DSA):** armazena e disponibiliza as informações do diretório.

A comunicação ocorre normalmente pela porta **TCP 389**.

## Estrutura do Diretório

As informações são organizadas em uma estrutura hierárquica chamada **DIT (Directory Information Tree)**.

- **Entrada (Entry):** representa um objeto, como usuário ou grupo.
- **Atributos (Attributes):** armazenam informações sobre o objeto, como nome, e-mail e departamento.
- **RDN (Relative Distinguished Name):** identifica uma entrada em relação ao seu elemento superior.
- **DN (Distinguished Name):** identificação completa e exclusiva de uma entrada dentro da árvore.

Exemplo de DN:

`CN=Maria,OU=TI,DC=empresa,DC=com`

## Operações LDAP

- **Bind:** realiza a autenticação e estabelece a identidade da conexão.
- **Search:** pesquisa informações no diretório.
- **Add:** adiciona uma entrada.
- **Delete:** remove uma entrada.
- **Modify:** modifica atributos de uma entrada.
- **Modify DN:** altera o nome ou a localização de uma entrada.
- **Compare:** compara um atributo com determinado valor.
- **Unbind:** encerra a sessão LDAP.

## Portas e Segurança

- **389 TCP:** porta padrão do LDAP, normalmente sem criptografia por padrão.
- **636 TCP:** porta utilizada pelo LDAPS, que protege a comunicação por meio de SSL/TLS.
- **StartTLS:** permite iniciar uma conexão LDAP e posteriormente ativar a criptografia TLS.

## LDAP e Active Directory

O **Active Directory (AD DS)** é um serviço de diretório da Microsoft que utiliza o LDAP para permitir consultas e modificações em suas informações.

**Atenção:** LDAP é um protocolo, enquanto o Active Directory é um serviço de diretório.

## Pontos Importantes para Concursos

- LDAP significa Lightweight Directory Access Protocol.
- É um protocolo da camada de aplicação.
- Utiliza arquitetura cliente-servidor.
- Organiza informações em uma árvore hierárquica (DIT).
- RDN identifica uma entrada relativamente ao elemento superior.
- DN representa a identificação completa da entrada.
- Porta padrão: **389 TCP**.
- LDAPS utiliza a porta **636 TCP**.
- Bind: autenticação.
- Search: pesquisa.
- Add: adiciona.
- Delete: exclui.
- Modify: modifica.
- Unbind: encerra a sessão.
- O Active Directory utiliza LDAP.