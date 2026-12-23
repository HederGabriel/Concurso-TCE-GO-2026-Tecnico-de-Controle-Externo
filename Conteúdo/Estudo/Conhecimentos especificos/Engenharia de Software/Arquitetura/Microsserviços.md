# Microsserviços — Revisão para Concursos de TI

## 1. Conceito

**Microsserviços** são um estilo de arquitetura de software no qual uma aplicação é organizada como um conjunto de **serviços pequenos, autônomos e fracamente acoplados**.

Cada serviço é responsável por uma capacidade ou funcionalidade específica do negócio e pode ser desenvolvido, implantado, atualizado e escalado de forma independente.

Os serviços se comunicam por mecanismos leves, como:

- APIs HTTP/REST;
- gRPC;
- Mensageria e comunicação orientada a eventos.

**Exemplo — comércio eletrônico:**

- Serviço de usuários: cadastro e autenticação;
- Serviço de catálogo: produtos e categorias;
- Serviço de estoque: disponibilidade dos produtos;
- Serviço de pagamentos: processamento dos pagamentos;
- Serviço de entregas: cálculo e acompanhamento do envio.

A aplicação completa resulta da integração desses serviços.

> **Atenção para a prova:** microsserviços não significam simplesmente dividir o código em vários módulos. O ponto central é a existência de **serviços autônomos**, organizados em torno de capacidades de negócio e com possibilidade de **implantação independente**.

## 2. Arquitetura monolítica × microsserviços

### 2.1 Arquitetura monolítica

Na arquitetura monolítica, as funcionalidades da aplicação são desenvolvidas e executadas como uma unidade. Interface, regras de negócio e acesso a dados podem estar organizados em módulos, mas normalmente fazem parte de uma única aplicação implantável.

**Características:**

- Aplicação concentrada em uma unidade de implantação;
- Comunicação interna geralmente feita por chamadas dentro do próprio processo;
- Desenvolvimento e implantação inicialmente mais simples;
- Alterações podem exigir a recompilação e a implantação de toda a aplicação;
- O crescimento pode dificultar a manutenção;
- Escalar uma funcionalidade isoladamente pode ser difícil.

### 2.2 Arquitetura de microsserviços

Na arquitetura de microsserviços, a aplicação é distribuída em serviços independentes.

**Características:**

- Serviços executados como processos independentes;
- Implantação e atualização independentes;
- Comunicação por rede, APIs ou mensagens;
- Possibilidade de escalar somente os serviços mais demandados;
- Cada serviço pode utilizar tecnologias diferentes;
- Maior necessidade de automação, monitoramento e gerenciamento da infraestrutura.

### 2.3 Comparação

| Critério                 | Monolítica                                     | Microsserviços                                          |
| ------------------------ | ---------------------------------------------- | ------------------------------------------------------- |
| Estrutura                | Uma aplicação implantável                      | Conjunto de serviços independentes                      |
| Implantação              | Geralmente conjunta                            | Pode ser independente por serviço                       |
| Escalabilidade           | Normalmente da aplicação como um todo          | Pode ser feita por serviço                              |
| Comunicação interna      | Geralmente dentro do processo                  | Pela rede, APIs ou mensagens                            |
| Tecnologia               | Geralmente uma pilha tecnológica comum         | Pode haver tecnologias diferentes                       |
| Banco de dados           | Frequentemente compartilhado                   | Preferencialmente sob responsabilidade de cada serviço  |
| Complexidade operacional | Menor em aplicações simples                    | Maior, devido à distribuição                            |
| Falhas                   | Uma falha pode comprometer a aplicação inteira | Falhas podem ficar isoladas, se houver projeto adequado |
| Testes e depuração       | Mais simples em muitos cenários                | Exigem atenção às interações entre serviços             |

**Importante:** uma aplicação monolítica pode ser escalada horizontalmente por meio de várias instâncias atrás de um [balanceador de carga](../../Redes/Load%20Balance.md). A diferença é que, em geral, a unidade escalada é a aplicação inteira, não apenas uma funcionalidade.

## 3. Características fundamentais dos microsserviços

### 3.1 Autonomia

Cada serviço possui responsabilidade delimitada e pode evoluir sem exigir alterações simultâneas em todos os demais.

### 3.2 Baixo [acoplamento](Coesao%20e%20Acoplamento.md)

Os serviços dependem pouco dos detalhes internos uns dos outros. A comunicação ocorre por contratos e interfaces bem definidos.

**Baixo [acoplamento](Coesao%20e%20Acoplamento.md) não significa ausência total de dependências.** Os serviços ainda podem precisar se comunicar para concluir operações de negócio.

### 3.3 Alta [coesão](Coesao%20e%20Acoplamento.md)

As funcionalidades relacionadas a uma mesma responsabilidade de negócio ficam agrupadas no serviço correspondente.

### 3.4 Implantação independente

É possível atualizar um serviço sem necessariamente recompilar e implantar toda a aplicação.

### 3.5 Escalabilidade independente

Um serviço que recebe muitas requisições pode ganhar novas instâncias sem que todos os outros serviços precisem ser escalados.

### 3.6 Diversidade tecnológica

Cada serviço pode utilizar linguagem de programação, framework e tecnologia de armazenamento adequados à sua necessidade. Essa característica é conhecida como **poliglota** ou **heterogeneidade tecnológica**.

### 3.7 Isolamento de falhas

Uma falha em determinado serviço não precisa derrubar todo o sistema. Entretanto, isso depende de mecanismos de tolerância a falhas e de como os serviços dependem uns dos outros.

## 4. Comunicação entre microsserviços

Os serviços precisam trocar informações para executar processos que envolvem diferentes funcionalidades.

### 4.1 Comunicação síncrona

O serviço solicitante envia uma requisição e aguarda uma resposta.

**Exemplos:**

- HTTP/REST;
- gRPC.

**Vantagem:** interação direta e resposta imediata.

**Desvantagem:** o serviço solicitante pode ficar aguardando o serviço chamado. Indisponibilidade ou lentidão do destinatário pode afetar a operação.

### 4.2 Comunicação assíncrona

O serviço envia uma mensagem ou publica um evento sem precisar aguardar o processamento completo pelo destinatário.

É comum utilizar **filas de mensagens** e **corretores de mensagens (message brokers)**.

**Exemplos de tecnologias:**

- RabbitMQ;
- Apache Kafka.

**Vantagens:**

- Reduz a dependência temporal entre os serviços;
- Permite processamento em segundo plano;
- Pode absorver picos de demanda por meio de filas.

**Desvantagens:**

- Exige controle de mensagens, falhas e duplicidade;
- Pode haver atraso até que os dados sejam processados;
- A consistência dos dados pode ser eventual.

> **Pegadinha:** REST e gRPC são exemplos de mecanismos de comunicação; RabbitMQ e Kafka são tecnologias associadas à mensageria e ao fluxo de eventos.

## 5. Dados e bancos de dados

Em uma arquitetura de microsserviços, é comum que cada serviço seja responsável pelos próprios dados.

Esse princípio é frequentemente chamado de **Database per Service** (banco de dados por serviço).

Isso significa que:

- Um serviço não deve depender diretamente das tabelas internas de outro;
- Os dados são acessados por interfaces ou contratos disponibilizados pelo serviço responsável;
- Diferentes serviços podem utilizar bancos relacionais ou não relacionais;
- A autonomia dos serviços é preservada.

**Persistência poliglota:** possibilidade de utilizar diferentes tecnologias de armazenamento conforme a necessidade de cada serviço.

### Consistência dos dados

Como os dados podem estar distribuídos, uma operação de negócio pode envolver vários serviços e bancos de dados. Manter tudo sincronizado é um desafio.

Por isso, podem ser utilizados mecanismos como eventos, compensações e o padrão **Saga**.

**Consistência eventual:** situação em que os dados distribuídos podem ficar temporariamente diferentes, mas tendem a convergir após o processamento das atualizações.

## 6. Componentes e padrões relacionados

| Componente/padrão           | Função                                                                                                                                  |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| API Gateway                 | Ponto de entrada que recebe requisições e as encaminha aos serviços adequados. Pode centralizar autenticação, autorização e roteamento. |
| Service Discovery           | Permite localizar dinamicamente as instâncias disponíveis de um serviço.                                                                |
| Load Balancer               | Distribui requisições entre diferentes instâncias de um serviço.                                                                        |
| Message Broker              | Intermedeia a troca de mensagens entre produtores e consumidores.                                                                       |
| Circuit Breaker             | Interrompe temporariamente chamadas a um serviço que apresenta falhas recorrentes, evitando propagar o problema.                        |
| Container                   | Empacota a aplicação e suas dependências em um ambiente isolado e reproduzível.                                                         |
| Orquestração de contêineres | Automatiza atividades como implantação, escalabilidade e recuperação de contêineres.                                                    |
| Monitoramento distribuído   | Acompanha o funcionamento dos serviços e ajuda a identificar problemas.                                                                 |
| Rastreamento distribuído    | Acompanha uma requisição ao longo dos diferentes serviços envolvidos.                                                                   |

**Tecnologias frequentemente associadas:**

- Docker: criação e execução de contêineres;
- Kubernetes: orquestração de contêineres;
- RabbitMQ e Kafka: mensageria e eventos;
- Consul e Eureka: descoberta de serviços.

> **Atenção:** microsserviços não exigem obrigatoriamente Docker, Kubernetes, Kafka ou qualquer ferramenta específica. São tecnologias que podem apoiar sua implementação e operação.

## 7. Vantagens

1. **Escalabilidade independente:** permite ampliar somente os serviços que precisam de mais recursos.
2. **Implantação independente:** uma alteração pode ser publicada sem implantar toda a aplicação.
3. **Flexibilidade tecnológica:** cada serviço pode utilizar tecnologias diferentes.
4. **Manutenção localizada:** funcionalidades delimitadas podem facilitar a compreensão e a alteração do código.
5. **Isolamento de falhas:** problemas podem ficar restritos a um serviço, quando há mecanismos adequados de resiliência.
6. **Desenvolvimento paralelo:** equipes diferentes podem trabalhar em serviços distintos.
7. **Agilidade de evolução:** serviços podem receber atualizações em ritmos diferentes.

## 8. Desvantagens e desafios

1. **Complexidade distribuída:** há mais componentes, processos e dependências para administrar.
2. **Comunicação pela rede:** chamadas entre serviços podem introduzir latência e falhas de comunicação.
3. **Monitoramento mais difícil:** é necessário acompanhar vários serviços e suas interações.
4. **Depuração complexa:** identificar a origem de um erro pode exigir rastrear uma requisição por diversos serviços.
5. **Consistência de dados:** manter informações sincronizadas entre diferentes bancos pode ser difícil.
6. **Segurança:** cada comunicação entre serviços precisa ser protegida e controlada.
7. **Testes de integração:** é necessário verificar se os serviços funcionam corretamente em conjunto.
8. **Automação operacional:** implantação, testes, monitoramento e recuperação exigem processos automatizados.
9. **Custo de infraestrutura:** vários serviços podem aumentar o consumo de recursos e os custos operacionais.

**Conclusão:** microsserviços reduzem o [acoplamento](Coesao%20e%20Acoplamento.md) no nível da aplicação, mas aumentam a complexidade operacional do sistema distribuído.

## 9. Microsserviços × arquitetura em camadas

Não confunda os conceitos:

- **Arquitetura em camadas:** organiza o sistema por responsabilidades técnicas, como apresentação, lógica de negócio e acesso a dados.
- **Arquitetura de microsserviços:** organiza a aplicação em serviços independentes, normalmente orientados a capacidades de negócio.

Uma aplicação monolítica pode ser organizada internamente em camadas. Portanto, arquitetura em camadas e arquitetura monolítica não são conceitos opostos.

## 10. Quando utilizar?

Microsserviços podem ser adequados quando:

- O sistema possui grande dimensão e diferentes domínios de negócio;
- Há necessidade de escalar funcionalidades de maneira independente;
- Diferentes equipes precisam desenvolver e implantar serviços com autonomia;
- A organização possui maturidade operacional para administrar sistemas distribuídos.

Podem não ser a melhor escolha quando:

- A aplicação é pequena e possui poucas funcionalidades;
- A equipe é reduzida e não tem estrutura para administrar vários serviços;
- A complexidade operacional não se justifica;
- Um monólito bem organizado atende aos requisitos do sistema.

> **Ideia central:** microsserviços não são uma solução obrigatoriamente superior. A escolha depende dos requisitos, da escala, da equipe e da capacidade operacional.

## 11. Pontos de atenção para concursos

Memorize as seguintes associações:

| Enunciado ou palavra-chave                         | Conceito relacionado                                     |
| -------------------------------------------------- | -------------------------------------------------------- |
| Serviços pequenos e autônomos                      | Microsserviços                                           |
| Funcionalidades organizadas por domínio de negócio | Microsserviços                                           |
| Implantação independente                           | Microsserviços                                           |
| Escalar apenas uma funcionalidade                  | Escalabilidade independente                              |
| Tecnologias diferentes entre serviços              | Heterogeneidade tecnológica                              |
| Baixa dependência entre serviços                   | Baixo [acoplamento](Coesao%20e%20Acoplamento.md)         |
| Responsabilidades bem delimitadas                  | Alta [coesão](Coesao%20e%20Acoplamento.md)               |
| Ponto único de entrada para os serviços            | API Gateway                                              |
| Localização dinâmica de serviços                   | Service Discovery                                        |
| Distribuição de requisições entre instâncias       | [Balanceamento de carga ](../../Redes/Load%20Balance.md) |
| Comunicação por filas e eventos                    | Mensageria                                               |
| Dados sob responsabilidade de cada serviço         | Database per Service                                     |
| Dados que convergem com o tempo                    | Consistência eventual                                    |
| Rastreamento de uma requisição entre serviços      | Rastreamento distribuído                                 |
| Implantação e gerenciamento automatizados          | CI/CD e automação operacional                            |

### Afirmações que costumam estar erradas

- "Microsserviços são obrigatoriamente desenvolvidos na mesma linguagem." — **Errado.**
- "Todos os microsserviços devem compartilhar um único banco de dados." — **Errado.**
- "A adoção de microsserviços elimina a complexidade do sistema." — **Errado.**
- "Cada microsserviço pode ser implantado independentemente." — **Correto, desde que respeitadas suas dependências e condições operacionais.**
- "Uma falha em um microsserviço nunca afeta os demais." — **Errado.** O isolamento depende do projeto e de mecanismos de resiliência.
- "Microsserviços permitem escalabilidade independente." — **Correto.**
- "Microsserviços exigem obrigatoriamente Kubernetes." — **Errado.**
- "A comunicação entre microsserviços pode ocorrer por APIs ou mensageria." — **Correto.**

## 12. Revisão rápida

- **Monolito:** aplicação organizada como uma unidade de implantação.
- **Microsserviços:** aplicação composta por serviços autônomos e independentes.
- **Baixo [acoplamento](Coesao%20e%20Acoplamento.md):** pouca dependência entre serviços.
- **Alta [coesão](Coesao%20e%20Acoplamento.md):** cada serviço concentra responsabilidades relacionadas.
- **Deploy independente:** atualização de um serviço sem reimplantar necessariamente todos os outros.
- **Escalabilidade independente:** ampliar recursos somente para determinado serviço.
- **API Gateway:** entrada e roteamento de requisições.
- **Service Discovery:** localização de serviços.
- **Message Broker:** intermediação de mensagens.
- **Circuit Breaker:** contenção de falhas em chamadas entre serviços.
- **Principal vantagem:** autonomia e escalabilidade por serviço.
- **Principal desafio:** complexidade de sistemas distribuídos.

## 13. Referências

### Vídeos utilizados como ponto de partida

1. [Monolith vs Microservices](https://www.youtube.com/watch?v=qYhRvH9tJKw) — comparação entre arquitetura monolítica e microsserviços.
2. [Microservices Explained in 5 Minutes](https://www.youtube.com/watch?v=lL_j7ilk7rc) — evolução da arquitetura monolítica para microsserviços, benefícios e limitações.

### Referências complementares

- [Microsoft Learn — Estilo de arquitetura de microsserviços](https://learn.microsoft.com/pt-br/azure/architecture/guide/architecture-styles/microservices)
- [IBM — O que são microsserviços?](https://www.ibm.com/br-pt/think/topics/microservices)
- [IBM — Padrões de projeto para microsserviços](https://www.ibm.com/br-pt/think/topics/microservices-design-patterns)
- [Gran Cursos — Arquitetura baseada em microsserviços](https://blog.grancursosonline.com.br/arquitetura-baseada-em-microsservicos/)

---

**Nota de estudo:** priorize a comparação entre monólito e microsserviços, a independência dos serviços, as formas de comunicação, as vantagens e os desafios. Esses são os pontos conceituais mais importantes para questões objetivas.