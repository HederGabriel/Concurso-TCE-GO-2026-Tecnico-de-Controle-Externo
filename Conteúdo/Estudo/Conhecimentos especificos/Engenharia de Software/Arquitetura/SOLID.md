# SOLID

- [**S**ingle Responsibility (Responsabilidade Única)](#single-responsibility-responsabilidade-única)
- [**O**pen-Closed (Aberto-Fechado)](#open-closed-aberto-fechado)
- [**L**iskov Substitution (Substituição de Liskov.)](#liskov-substitution-substituição-de-liskov)
- [**I**nterface Segregation (Segregação de Interface)](#interface-segregation-segregação-de-interface)
- [**D**ependency Inversion (Inversão de Dependência)](#dependency-inversion-inversão-de-dependência)

## Single Responsibility (Responsabilidade Única)

Uma classe deve ter apenas uma única responsabilidade.

## Open-Closed (Aberto-Fechado)

Seu código deve ser **aberto a extensão**, mas **fechado a modificação**.

Deve ser possivel adicionar uma funcionalidade extra sem editar classes ou métodos existentes.

> Metodos -> **Decorator Pattern** ou **Extension Methods**.

## Liskov Substitution (Substituição de Liskov.)

Afirma que uma classe filha deve ser capaz de fazer tudo que uma classe pai pode fazer.

## Interface Segregation (Segregação de Interface)

Uma classe não deve ser obrigada a implementar métodos que não utiliza.

## Dependency Inversion (Inversão de Dependência)

Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de abstrações.

- High-Level Modules (Módulos de Alto Nível): componentes que contêm as regras e a lógica principal do sistema.
- Low-Level Modules (Módulos de Baixo Nível): componentes responsáveis por detalhes de implementação, como acesso ao banco de dados e leitura de arquivos.
- Abstraction (Abstração): definição de como algo deve funcionar, sem especificar os detalhes de sua implementação.