# Go Tutorial

Exercícios feitos à mão a partir dos [tutoriais oficiais do Go](https://go.dev/doc/tutorial/). Cada pasta segue um tutorial do site, digitado e executado manualmente para fixar a linguagem.

## Tutoriais

### Getting started

Pasta: [`first project`](first%20project)

Tutorial: [Getting started](https://go.dev/doc/tutorial/getting-started)

Primeiro programa em Go. O `main` chama o pacote externo [`rsc.io/quote`](https://pkg.go.dev/rsc.io/quote) e imprime uma citação.

```bash
cd "first project"
go run .
```

### Create a module

Pastas: [`tutorials/greetings`](tutorials/greetings) e [`tutorials/hello`](tutorials/hello)

Tutorial: [Create a module](https://go.dev/doc/tutorial/create-module)

Dois módulos locais que se chamam entre si:

- `greetings` expõe `Hello`. A função devolve uma saudação aleatória e um erro quando o nome está vazio.
- `hello` importa esse módulo. O `go.mod` usa `replace` para apontar para a pasta vizinha, sem publicar o pacote.

```bash
cd tutorials/hello
go run .
```

`Hello` recebe uma string vazia de propósito nesse ponto do tutorial, então o programa encerra com o erro `empty name`. Troque o argumento por um nome para ver uma saudação.

## Estrutura

```text
first project/          Getting started
tutorials/
  greetings/            módulo de saudações
  hello/                programa que chama greetings
```
