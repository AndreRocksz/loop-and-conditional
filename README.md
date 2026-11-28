# Loop and Conditional

Projeto desenvolvido durante o curso de Desenvolvimento Back-end da EBAC, com foco em estruturas de repetição e condicionais em Java.

## Objetivo

Desenvolver um programa que recebe o nome de um usuário e um número positivo, realiza contagens crescentes e decrescentes e exibe o nome de acordo com uma condição baseada no seu comprimento.

## Tecnologias utilizadas

- Java
- IntelliJ IDEA
- Git e GitHub

## Funcionalidades

- Leitura do nome do usuário pelo console.
- Leitura de um número inteiro positivo.
- Contagem crescente de zero até o número informado.
- Contagem decrescente do número informado até zero.
- Exibição do nome N vezes quando possui mais de seis caracteres.
- Exibição do nome uma única vez quando possui seis caracteres ou menos.

## Conceitos praticados

- Entrada de dados com Scanner.
- Variáveis dos tipos String e int.
- Estruturas de repetição com for.
- Estruturas condicionais com if e else.
- Operadores relacionais.
- Operadores de incremento e decremento.
- Manipulação de strings com length().
- Saída de dados no console.

## Pré-requisitos

- Java Development Kit (JDK) instalado.
- IntelliJ IDEA (recomendado).
- Git instalado para clonar o repositório.

## Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/SEU_USUARIO/loop-and-conditional.git
cd loop-and-conditional
```

### 2. Executando pelo IntelliJ IDEA

1. Abra o IntelliJ IDEA.
2. Selecione a opção Open.
3. Selecione a pasta do projeto.
4. Abra o arquivo `src/Main.java`.
5. Execute o método main.
6. Informe o nome e um número inteiro positivo no console.

### 3. Executando pelo terminal

```bash
javac -d out src/Main.java
java -cp out Main
```

## Exemplo de execução

```text
Digite seu nome: Gabriel
Digite um número positivo: 3

Contagem crescente:
0
1
2
3

Contagem decrescente:
3
2
1
0

Exibição do nome:
Gabriel
Gabriel
Gabriel
```

## Cenários de teste

| Nome | Número | Quantidade de exibições do nome |
|------|--------|--------------------------------|
| Gabriel | 3 | 3 |
| Pedro | 2 | 1 |
| Rafael | 1 | 1 |

## Estrutura do projeto

```text
loop-and-conditional/
├── src/
│   └── Main.java
├── .gitignore
└── README.md
```

## Observações

O programa considera que os dados fornecidos pelo usuário são válidos, conforme os requisitos do exercício.

## Autor

André Franco da Rocha

Projeto acadêmico desenvolvido para a EBAC.
