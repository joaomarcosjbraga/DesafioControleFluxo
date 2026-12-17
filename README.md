# Desafio Controle de Fluxo

Projeto desenvolvido como exercício do módulo **Controle de Fluxo** da
**Trilha Java Básico da DIO**. O programa lê dois números inteiros pelo
terminal e imprime uma sequência de números baseada na diferença entre eles.

## Requisitos

- Java JDK instalado (JDK 8 ou superior).
- Terminal ou prompt de comando.

## Estrutura do projeto

```text
DesafioControleFluxo/
├── README.md
└── src/
    ├── Contador.java
    └── ParametrosInvalidosException.java
```

## Como compilar e executar

Na pasta `DesafioControleFluxo`, compile as classes:

```bash
javac -d out src/Contador.java src/ParametrosInvalidosException.java
```

Execute o programa:

```bash
java -cp out Contador
```

Informe os dois parâmetros inteiros quando solicitado.

## Exemplo

Para os valores `12` e `30`, a diferença é `18` e o programa imprime:

```text
Imprimindo o número 1
Imprimindo o número 2
...
Imprimindo o número 18
```

Se o primeiro parâmetro for maior que o segundo, o programa exibe:

```text
O segundo parâmetro deve ser maior que o primeiro
```

Essa condição é tratada pela exceção personalizada
`ParametrosInvalidosException`.
