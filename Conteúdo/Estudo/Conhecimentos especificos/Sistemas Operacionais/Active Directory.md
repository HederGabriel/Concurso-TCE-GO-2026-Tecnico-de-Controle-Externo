# **Active Directory (AD)**

O **Active Directory (AD DS)** é um serviço de diretório da Microsoft utilizado em redes Windows para gerenciar centralizadamente usuários, computadores, grupos e recursos.

Principais funções:
- **Autenticação:** verifica a identidade dos usuários.
- **Autorização:** controla o acesso aos recursos.
- **Gerenciamento centralizado:** administra contas e dispositivos.
- **Políticas de grupo:** aplica configurações e regras de segurança.

## **Estrutura Lógica**

### **Domínio (Domain)**

Unidade lógica de organização e administração que reúne objetos, como usuários, computadores e grupos.

Exemplo: `empresa.com`.

### **Unidade Organizacional (OU)**

Contêiner lógico dentro de um domínio, utilizado para organizar objetos, delegar tarefas administrativas e aplicar políticas de grupo (GPO).

### **Árvore de Domínios (Tree)**

Conjunto hierárquico de domínios que compartilham um namespace DNS contíguo.

Exemplo:
- `empresa.com`
  - `ti.empresa.com`
  - `rh.empresa.com`

### **Floresta (Forest)**

Estrutura que reúne uma ou mais árvores de domínios.

- Compartilha um esquema comum.
- Possui um Catálogo Global.
- Pode reunir árvores com namespaces diferentes.
- É o principal limite de segurança do Active Directory.

**Relação de confiança:** os domínios de uma mesma floresta possuem relações de confiança bidirecionais e transitivas.

## **Componentes Principais**

### **Controlador de Domínio (DC)**

Servidor que executa o AD DS e armazena uma cópia do banco de dados do diretório.

Responsável por autenticar usuários, armazenar informações e realizar a replicação entre controladores.

### **Catálogo Global (Global Catalog)**

Repositório que permite localizar objetos em toda a floresta. Armazena informações completas do próprio domínio e informações parciais dos demais domínios.

### **GPO (Group Policy Object)**

Objetos de Política de Grupo utilizados para aplicar configurações e restrições centralizadas aos usuários e computadores.

Podem ser vinculados a sites, domínios e OUs.

### **DNS (Domain Name System)**

Serviço essencial para o Active Directory, responsável por localizar controladores de domínio e serviços da rede.

## **Protocolos**

- [**LDAP:**](LDAP.md) consulta, pesquisa e modifica informações do diretório.
- **Kerberos:** protocolo padrão preferencial de autenticação, baseado em tickets.
- **DNS:** permite localizar os serviços e controladores de domínio.
- **NTLM:** mecanismo de autenticação utilizado principalmente para compatibilidade com sistemas legados.

## **Replicação**

Processo de sincronização das informações entre os controladores de domínio, mantendo as bases de dados atualizadas.

## **Funções FSMO**

São cinco funções especiais atribuídas aos controladores de domínio:

**Nível de floresta (2):**
- **Schema Master:** controla alterações no esquema.
- **Domain Naming Master:** controla a adição e remoção de domínios na floresta.

**Nível de domínio (3):**
- **RID Master:** distribui identificadores RID para criação de SIDs exclusivos.
- **PDC Emulator:** gerencia operações relacionadas a senhas, bloqueios e horário.
- **Infrastructure Master:** atualiza referências a objetos de outros domínios.

## **Pontos Importantes para Concursos**

- AD DS é um serviço de diretório da Microsoft.
- Domínio organiza e administra objetos.
- OU organiza objetos e permite aplicar GPO.
- Árvore reúne domínios com namespace DNS contíguo.
- Floresta reúne uma ou mais árvores.
- A floresta é o principal limite de segurança.
- O Controlador de Domínio realiza a autenticação.
- O Catálogo Global permite localizar objetos na floresta.
- LDAP acessa informações do diretório.
- Kerberos é o protocolo padrão preferencial de autenticação.
- DNS é essencial para localizar os controladores de domínio.
- Existem cinco funções FSMO: duas de floresta e três de domínio.