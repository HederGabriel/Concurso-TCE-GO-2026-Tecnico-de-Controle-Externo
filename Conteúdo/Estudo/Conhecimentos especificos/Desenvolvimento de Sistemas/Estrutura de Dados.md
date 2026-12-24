# Estrutura de Dados (RESUMO)
> Só as Principais

---

## BIG O Notation

"Quão bem o meu algoritmo **escala** em proporção ao input"

[Click aqui para mais informações](https://github.com/HederGabriel/Aprendendo-Algoritmos/blob/main/capitulo-01-introducao-busca-binaria/anotacoes/notacao-big-o.md)

### Complexidade Temporal

é uma medida que descreve como o **tempo de execução** de um algoritmo cresce conforme aumenta o tamanho da entrada (input).

O(1) - Constante
O(log n) - Logaritma
O(n) - Linear
O(n log n)
O(n²) - Quadrática

### Complexidade Espacial

é uma medida que descreve como o **consumo de memória** de um algoritmo cresce conforme aumenta o tamanho da entrada (input).

---

## Array

Array Objeto != Array "Estrutura"
> Array Objeto é o que usamos e criamos normalmente nas linguagens de programação como Python, JS, entre outros.
> Array "Estrutura" é o utilizado em Rust

```rust
let numbers: [i32, 5] = [1, 2, 3, 4, 5];
```

> iNN define o tamanho em bits
> valor dps de iNN define a quantidade de elementos do array
> [tamanho-bits; qnt-elementos]

![Diagrama de memória que representa um array de cinco números inteiros de 32 bits. Na parte superior, uma faixa verde contornada agrupa cinco posições sequenciais contendo os valores 1, 2, 3, 4 e 5. Linhas verticais dividem o diagrama em células retangulares, enquanto áreas vazias aparecem pontilhadas em vermelho ao redor da faixa verde. O texto 32bits está escrito no canto superior esquerdo.](img/array-rust.png)

**Inserção:** Criar um array novo é **O(n)** pq ele vai ter que recriar o array todo
**Busca:** Sabendo o tamanho e o indice de um elemento no array você pode acessalo muito rápido -> **O(1)**


## Linked List:

Cada **Node (nó)** armazena um **valor (data)** e um **ponteiro (next)** que referencia o próximo nó da lista encadeada.

![Diagrama de uma lista encadeada em fundo branco: os nós circulares contendo 3, 4, 5 e 7 estão ligados da esquerda para a direita por setas verdes. Uma seta indica o nó 3 como head, e outra indica o nó 7 como tail.](img/linked-list.png)
![Diagrama desenhado à mão de uma lista encadeada na memória, mostrado sobre uma grade em um quadro branco. O nó à esquerda contém um círculo com os textos next = 12, enquanto setas pretas indicam a referência do nó para as próximas posições representadas por círculos vazios. Ao fundo aparecem caixas retangulares com contornos vermelhos e um campo selecionado com contorno azul.](img/linked-list-memoria.png)

**Inserção:** O(1)
**Busca:** O(n)
> Oposto do Array


## Queue (fila)

Pode ser construida em cima de outras extruturas

Vai seguir alguma principio **LIFO** ou **FIFO**

> **LIFO:** O Ultimo que foi Adicionado é o Primeiro a Sair <br>
> **FIFO:** O Primeiro que foi Adicionado é o Ultimo a Sair

> **Dequeue:** É a operação de remover o primeiro elemento da fila (o elemento mais antigo), seguindo o princípio FIFO.


## Árvore Binária

É uma estrutura de dados hierárquica em que cada **nó (Node)** pode ter, no máximo, dois filhos: um à esquerda (*Left*) e outro à direita (*Right*).

### BST (Binary Search Tree)

É uma árvore binária de busca em que:
- Os valores menores que o nó atual ficam à esquerda.
- Os valores maiores que o nó atual ficam à direita.
- Cada subárvore também segue essa mesma regra.

### BFS (Breadth-First Search — Busca em Largura)

Percorre a árvore ou grafo **nível por nível**, visitando primeiro os nós mais próximos da raiz.

- Utiliza uma estrutura de dados **Queue (Fila)**.
- Segue o princípio **FIFO**.
- Visita todos os nós de um nível antes de avançar para o próximo.

### DFS (Depth-First Search — Busca em Profundidade)

Percorre a árvore ou grafo explorando um caminho **o mais profundamente possível** antes de voltar (*backtracking*) e explorar outros caminhos.

- Utiliza uma estrutura de dados **Stack (Pilha)** ou recursividade.
- Quando implementada com pilha, segue o princípio **LIFO**.
- Explora um caminho até não conseguir avançar e depois retorna.

#### Inorder (Em ordem)

Percorre a árvore na seguinte sequência:
1. Subárvore esquerda.
2. Nó atual (raiz).
3. Subárvore direita.

**Resultado em uma BST:** apresenta os valores em ordem crescente.

#### Preorder (Pré-ordem)

Percorre a árvore na seguinte sequência:
1. Nó atual (raiz).
2. Subárvore esquerda.
3. Subárvore direita.

#### Postorder (Pós-ordem)

Percorre a árvore na seguinte sequência:
1. Subárvore esquerda.
2. Subárvore direita.
3. Nó atual (raiz).

## HashMap

É uma estrutura de dados que armazena informações em pares de **chave (Key) e valor (Value)**.

Utiliza uma **Hash Function (função de hash)** para transformar uma chave em um índice de um array, permitindo acessar os valores rapidamente.

### Hash Function (Função de Hash)

É uma função que recebe uma chave (*Key*) e gera um valor hash, utilizado para determinar em qual posição do array o elemento será armazenado.

**Exemplo:**

- Capacidade do array: 6 posições.
- Hash gerado: 13.
- Cálculo do índice: `13 % 6 = 1`.

O operador `%` representa o módulo (resto da divisão).

Portanto, o elemento será armazenado no índice `1`.

### Collision (Colisão)

Acontece quando duas ou mais chaves diferentes geram o mesmo índice na tabela hash.

Uma das formas de resolver isso é utilizando **Chaining (encadeamento)**, que consiste em armazenar os elementos que possuem o mesmo índice em uma lista encadeada (*Linked List*).

### Load Factor (Fator de Carga)

É a proporção entre a quantidade de elementos armazenados e a capacidade total da tabela hash.

Quando o fator de carga ultrapassa determinado limite, a tabela pode aumentar sua capacidade (*resize*) e reorganizar os elementos (*rehashing*) para reduzir colisões.

### Complexidade

- **Inserção (put):** O(1) em média.
- **Busca (get):** O(1) em média.
- **Remoção (remove):** O(1) em média.

Em situações com muitas colisões, essas operações podem chegar a O(n).