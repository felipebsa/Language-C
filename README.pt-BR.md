# Aprendendo C / C++

[English](README.md)

Repositório com exercícios e aulas práticas do 1º semestre do curso de Desenvolvimento de Sistemas da EtecVAV - Vasco Antonio Venchiarutti.

## Estrutura

```
Language-C/
├── Lesson01~06/ → aulas de C
└── C++/
    ├── L1/      → lista de exercícios 1 (laços, condições, lógica)
    ├── L2/      → lista de exercícios 2 (funções, vetores, algoritmos)
    └── OBI/     → problemas da Olimpíada Brasileira de Informática
```

## Aulas de C

| Pasta | Conteúdo | Temas |
|-------|----------|-------|
| `Lesson01/` | Conceitos básicos | variáveis, `float`, `if/else if`, `scanf`, `printf` |
| `Lesson02/` | Sintaxe dos laços | `for` aninhado, decremento, incremento, lógica de padrões |
| `Lesson03/` | Arrays e strings | `int[]`, `char[]`, `fgets`, `strlen`, laços com arrays |
| `Lesson04/` | Funções | `float`, `void`, parâmetros, retorno, refatoração |
| `Lesson05/` | Ponteiros | `*`, `&`, endereço de memória, passagem por referência |
| `Lesson06/` | Structs | `typedef`, `struct`, array de structs, funções com structs |

## Listas de C++

### L1: Laços, condições e lógica

| Exercício | Descrição |
|-----------|-----------|
| ex01 | Verificar se um número é primo |
| ex02 | Mostrar as potências de 2, de 2⁰ a 2ⁿ |
| ex03 | Ler números até vir um negativo e mostrar a soma |
| ex04 | Achar o maior e o menor de 10 números |
| ex05 | Mostrar os múltiplos de um número até um limite |
| ex06 | Ler números até a soma passar de 100 e mostrar o produto |
| ex07 | Calcular a altura média de N pessoas |
| ex08 | Mostrar a soma dos pares e dos ímpares até N |
| ex09 | Sequência de Fibonacci até um número (50–100) |
| ex10 | Jogo de adivinhação com número aleatório |

### L2: Funções e vetores

| Exercício | Descrição |
|-----------|-----------|
| ex01 | Soma dos ímpares até N usando função |
| ex02 | Cálculo de potência usando laço e função |
| ex03 | Peso ideal por sexo usando funções |
| ex04 | Calculadora com uma função para cada operação |
| ex05 | Verificador de palíndromo usando função |
| ex06 | Dia da semana a partir de um número usando switch |
| ex07 | Verificar se 5 números estão ordenados (crescente/decrescente/nenhum) |
| ex08 | Soma das áreas de 5 círculos usando função |
| ex09 | Trocar as vogais de uma palavra por * |
| ex10 | Contar vogais e consoantes de um nome |
| ex11 | Trocar os negativos de um vetor por zero |
| ex12 | Contar pares e ímpares em um vetor |
| ex13 | Contar quantas vezes uma letra aparece em um vetor |
| ex14 | Ordenar nomes em ordem decrescente e mostrar em ordem crescente |
| ex15 | Achar o índice do primeiro número negativo |
| ex16 | Achar o índice do maior e do menor valor |
| ex17 | Vetor invertido e soma dos positivos dos dois |
| ex18 | Contar cada vogal em um vetor de 20 caracteres |
| ex19 | Separar pares e ímpares, ordenar e somar em um terceiro vetor |
| ex20 | Achar o terceiro menor valor de um vetor |

### OBI

| Ano | Problemas |
|-----|-----------|
| 2021 | `tempo`, `torneio`, `zero` |

## Como rodar

```bash
# Arquivos em C
gcc Lesson01/BMI_calculator.c -o programa
./programa

# Arquivos em C++
g++ C++/L2/ex01/main.cpp -o main
./main
```
