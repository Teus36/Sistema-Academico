# Sistema de Gestão Acadêmica

Sistema desenvolvido em linguagem C para gerenciar registros acadêmicos
de estudantes. O programa permite cadastrar, consultar, atualizar e
remover estudantes, armazenar informações em arquivos de texto e
binários e gerar relatórios estatísticos sobre o desempenho acadêmico.

Projeto desenvolvido para a disciplina **DCT1106 -- Programação**, do
curso de Bacharelado em Sistemas de Informação da Universidade Federal
do Rio Grande do Norte (UFRN).

## Funcionalidades

-   **Cadastrar estudantes:** registra matrícula, nome, curso, idade e
    duas notas.
-   **Listar estudantes:** exibe todos os estudantes cadastrados.
-   **Buscar estudante:** localiza um estudante pela matrícula.
-   **Atualizar dados:** permite modificar as informações de um
    estudante.
-   **Remover estudante:** exclui um registro do sistema.
-   **Salvar em arquivo de texto:** armazena os registros em
    `alunos.txt`.
-   **Carregar arquivo de texto:** recupera os registros salvos
    anteriormente.
-   **Salvar em arquivo binário:** armazena os registros em
    `alunos.bin`.
-   **Carregar arquivo binário:** recupera os registros armazenados em
    formato binário.
-   **Gerar relatório acadêmico:** apresenta estatísticas sobre o
    desempenho dos estudantes.

## Classificação acadêmica

A situação acadêmica é determinada automaticamente a partir da média
aritmética das duas avaliações:

  Média                                  Situação
  -------------------------------------- -------------
  Maior ou igual a 7,0                   Aprovado
  Maior ou igual a 5,0 e menor que 7,0   Recuperação
  Menor que 5,0                          Reprovado

O sistema também verifica se a matrícula já está cadastrada e valida as
notas, que devem estar entre 0,0 e 10,0.

## Estrutura do projeto

``` text
sistema_academico/
│
├── include/
│   ├── aluno.h
│   ├── cadastro.h
│   ├── arquivo.h
│   └── relatorio.h
│
├── src/
│   ├── main.c
│   ├── aluno.c
│   ├── cadastro.c
│   ├── arquivo.c
│   └── relatorio.c
│
├── data/
│   ├── alunos.txt
│   ├── alunos.bin
│   └── relatorio.txt
│
└── README.md
```

### Descrição dos módulos

-   **aluno.h / aluno.c:** declaração e implementação da estrutura de
    dados dos estudantes e das operações relacionadas à média e à
    situação acadêmica.
-   **cadastro.h / cadastro.c:** responsáveis pelo cadastro, listagem,
    busca, atualização e remoção dos estudantes.
-   **arquivo.h / arquivo.c:** responsáveis pela gravação e recuperação
    dos registros em arquivos de texto e binários.
-   **relatorio.h / relatorio.c:** responsáveis pela geração dos
    relatórios estatísticos do desempenho acadêmico.
-   **main.c:** contém o menu principal e realiza a integração entre os
    módulos.

## Tecnologias e conceitos utilizados

-   Linguagem C;
-   Bibliotecas padrão da linguagem C;
-   Estruturas (`struct`);
-   Enumerações (`enum`);
-   Modularização com arquivos `.h` e `.c`;
-   Alocação dinâmica de memória (`malloc`, `calloc`, `realloc` e
    `free`);
-   Manipulação de arquivos de texto;
-   Manipulação de arquivos binários;
-   Vetores dinâmicos.

## Como compilar

É necessário possuir um compilador C instalado, como o GCC.

Na pasta raiz do projeto, execute:

``` bash
gcc -std=c99 -Wall -Wextra -Wpedantic -Iinclude src/main.c src/aluno.c src/cadastro.c src/arquivo.c src/relatorio.c -o sistema_academico
```

O comando compila os arquivos `.c`, utiliza os cabeçalhos da pasta
`include/` e gera o executável `sistema_academico`.

## Como executar

Após a compilação, execute o programa:

**Windows:**

``` powershell
.\sistema_academico.exe
```

**Linux:**

``` bash
./sistema_academico
```

O programa apresentará um menu interativo com as opções disponíveis.
Selecione a operação desejada e siga as instruções exibidas na tela.

## Arquivos de dados

Os arquivos utilizados pelo sistema ficam armazenados na pasta `data/`:

  -----------------------------------------------------------------------
  Arquivo                             Descrição
  ----------------------------------- -----------------------------------
  `alunos.txt`                        Armazena os registros dos
                                      estudantes em formato textual.

  `alunos.bin`                        Armazena os registros dos
                                      estudantes em formato binário.

  `relatorio.txt`                     Armazena o relatório estatístico
                                      gerado pelo sistema.
  -----------------------------------------------------------------------

Esses arquivos permitem manter os dados armazenados mesmo após o
encerramento do programa.

## Relatório acadêmico

O relatório apresenta:

-   Quantidade total de estudantes cadastrados;
-   Média geral das médias;
-   Maior e menor média, acompanhadas das respectivas matrículas;
-   Quantidade de estudantes aprovados, em recuperação e reprovados;
-   Percentual de aprovação em relação ao total de estudantes.

O relatório é exibido no terminal e também salvo no arquivo
`data/relatorio.txt`.

------------------------------------------------------------------------

**Universidade Federal do Rio Grande do Norte (UFRN)**\
**Curso:** Bacharelado em Sistemas de Informação\
**Disciplina:** DCT1106 -- Programação\
**Período letivo:** 2026.2
