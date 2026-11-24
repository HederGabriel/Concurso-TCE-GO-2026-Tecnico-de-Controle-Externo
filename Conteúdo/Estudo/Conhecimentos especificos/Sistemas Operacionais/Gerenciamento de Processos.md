# Gerenciamento de Processos
Processo é um programa em execução

## Tabela de Processos
- Armazena informações que variam de um processo para o outro
- Existe uma entrada na tabela pelo processo
- Cada entrada é chamada de PCB (Process Control Block) ou bloco de controle de processo

## PCB
Estrutura que armazena informações gerenciais de cada processo.

![Estrutura da PCB](img/pcb.png)

## Escalonador
Módulo do SO responsável por:
- Decidir a ordem e o tempo da execução de cada processo
- Permite que vários processos compartilhem um processador
- Definir algoritmos e tipos de escalonamento

## Estados dos Processos:
- Novo
- Pronto
- Executando
- Esperando
- Terminado

### Diagrama de Estados:
![Diagrama de Estado](img/diagrama-estado.png)