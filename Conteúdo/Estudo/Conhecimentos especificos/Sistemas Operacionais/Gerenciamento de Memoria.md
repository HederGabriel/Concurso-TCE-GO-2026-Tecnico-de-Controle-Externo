# Gerenciamento de Memória

A maioria dos computadores trabalha com o conceito de hierarquia de memória, organizando os diferentes tipos de memória de acordo com sua velocidade, capacidade e custo.

Essa organização permite que o processador acesse os dados de maneira eficiente, utilizando memórias mais rápidas e menores próximas ao processador e memórias mais lentas e maiores para armazenar grandes volumes de dados.

![Pirâmide de Memória](img/hierarquia-memoria.png)

## Tipos de Memória

Existem dois tipos de memória envolvidos no gerenciamento de memória de um sistema operacional:

### Memória Lógica

É a memória percebida e utilizada pelos programas durante sua execução.

Cada processo possui seu próprio espaço de endereçamento lógico, no qual as instruções e os dados são acessados por meio de endereços lógicos.

Esses endereços não correspondem necessariamente às posições reais da memória RAM. O sistema operacional e a MMU são responsáveis por realizar essa correspondência.

### Memória Física

É a memória RAM (Random Access Memory), responsável por armazenar temporariamente os programas e dados que estão sendo utilizados pelo computador.

É organizada em posições físicas de memória, identificadas por endereços físicos.

A memória física é compartilhada entre os processos e o sistema operacional, sendo necessário controlar sua utilização para evitar conflitos e garantir a proteção dos dados.

## MMU - Memory Management Unit

A MMU (Unidade de Gerenciamento de Memória) é um componente de hardware do processador responsável por realizar a tradução de endereços lógicos em endereços físicos.

Essa tradução permite que os programas utilizem endereços lógicos sem precisar conhecer as posições reais em que seus dados estão armazenados na memória RAM.

A MMU também participa dos mecanismos de proteção de memória, verificando se os processos possuem permissão para acessar determinadas regiões.

### Principais funções

- **Tradução de endereços:** converte endereços lógicos em endereços físicos.
- **Proteção de memória:** impede acessos não autorizados às regiões de memória de outros processos.
- **Suporte à memória virtual:** permite que os processos utilizem um espaço de endereçamento maior que a memória RAM disponível, utilizando mecanismos como paginação.

### Exemplo

Um programa acessa o endereço lógico `1000`.

A MMU realiza a tradução desse endereço para o endereço físico `5000`, que corresponde à posição real na memória RAM.

O programa continua utilizando o endereço lógico `1000`, sem precisar conhecer o endereço físico `5000`.

**Atenção:** a MMU realiza a tradução de endereços durante a execução dos programas. O sistema operacional é responsável por gerenciar a memória e configurar os mecanismos utilizados pela MMU.