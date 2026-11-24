# Sistemas de Arquivos - Windows
Pode ser considerado como um sistema que faz a ligação entre as extensões dos arquivos e a unidade de armazenamento

## Tipos de Sistemas de Arquivos
**Determinam a forma com cada arquivo é alocado e acessado** no dispositivo de armazenamento através de unidades de alocação que também são chamados de cluster
> Unidade de Alocação = Cluster  

![Funcionamento do Sistema de Arquivos](img/Sistema-Arquivo.png)

![Funcionamento do Cluster](img/funcionamento-cluster.png)

### FAT 32
Vantagens
- Trabalha com cluster menores
- Evita grander desperdícios de espaço em disco
- Economiza espaço em disco

Desvantagens
- Escrita de arquivos únicos de no máximo 4GB

> FAT 32 só pode ser usado em sistemas de arquivo com unidades com até 32GB - ***Mito***
> 
> O número 32 significa que ele trabalha com 32Bits de endereçamento

### ExFAT ou FAT64
Vantagens
- Escrita de arquivos únicos maiores que 4GB
- Utilizado em unidades com mais de 32GB
- Economiza espaço em disco

Desvantagens
- Falta de segurança comparado ao NTFS

### NTFS
Vantagens
- Escrita de arquivos únicos maiores que 4GB
- Utiliza o recursoo de Journaling (SO mantem os Log de todas as alterações feitas em determinado arquivo)
- Listas de segurança de controle
- Criptografia
- Suporte à replicação de dados
- Tecnologia de Compactação

Desvantagens
- Atividades de leitura e gravação maiores que podem diminuir a vida útil de um flash drive

# Sistemas de Arquivos - Linux

## Tipos de Sistemas de Arquivos

### EXT2

Vantagens

- Baixo consumo de recursos.

Desvantagens

- Não possui Journaling.

### EXT3

Vantagens

- Possui Journaling.
- Maior segurança na recuperação após falhas.

Desvantagens

- Desempenho e recursos inferiores ao EXT4.

### EXT4

Vantagens

- Possui Journaling.
- Melhor desempenho em relação ao EXT3.
- Suporta arquivos e volumes maiores.

Desvantagens

- Não possui recursos avançados de snapshots nativos como o Btrfs.

### XFS

Vantagens

- Possui Journaling.
- Alto desempenho com arquivos grandes.
- Suporta grandes volumes de armazenamento.

### Btrfs

Vantagens

- Utiliza Copy-on-Write (CoW).
- Suporta snapshots.
- Possui verificação de integridade dos dados (Checksums).
- Suporta compressão de dados.