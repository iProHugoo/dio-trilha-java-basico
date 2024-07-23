# Trilha Java Básico

> Exercícios de Java: tipos, operadores, controle de fluxo, terminal, exceções e uma smart TV simulada.

| | |
|---|---|
| **Origem** | Curso: Java Básico, da DIO |
| **Situação** | Concluído (2024) |
| **Tecnologias** | Java · Eclipse |

## Sobre o projeto

Reúne os exercícios que fiz na trilha de Java básico da DIO. São programas curtos de terminal, e cada pasta trata de um assunto. Os comentários no código são as minhas anotações das aulas.

## O que tem em cada pasta

A ordem abaixo vai do mais simples ao mais completo.

### `tipos-variaveis`

| Arquivo | O que pratica |
|---|---|
| `TiposVariaveis` | Tipos de número e constantes com `final` |
| `Operadores` | Contas, junção de textos, negação e operador ternário |

### `java-terminal`

| Arquivo | O que pratica |
|---|---|
| `MinhaClasse` | Rodar um programa pelo terminal |
| `AboutMe` | Ler nome, idade e altura com o `Scanner` |

### `calculadora`

| Arquivo | O que pratica |
|---|---|
| `Calculadora` | Métodos com retorno e documentação com Javadoc |
| `Comentario` | Tipos de comentário |

### `sistema-smart-tv`

| Arquivo | O que pratica |
|---|---|
| `SmartTv` | Uma classe com estado (ligada, canal e volume) e ações |
| `Usuario` | Cria a TV e usa as ações dela |

### `controle-fluxo`

| Arquivo | O que pratica |
|---|---|
| `CaixaEletronico` | `if` e `else`: saque conforme o saldo |
| `ResultadoEscolar` | Aprovado, recuperação ou reprovado, com ternário |
| `SistemaMedida` | `switch`: tamanhos P, M e G |
| `ExemploFor` e `ExemploForArray` | Repetição contada e percorrer uma lista |
| `ExemploWhile` | Repetir enquanto houver mesada |
| `ExemploDoWhile` | Repetir até atenderem o telefone |
| `ExemploBreakContinue` | Interromper uma repetição |
| `AboutMe` | Tratar o erro de quem digita texto no lugar de número |
| `ExemploExcecao` | Capturar um erro de conversão |
| `FormatadorCepExemplo` e `CepInvalidoException` | Criar e lançar uma exceção própria |

## Como rodar

**Precisa de:** Java 11 ou mais novo.

A maioria dos arquivos roda sozinha, sem compilar antes:

```bash
java controle-fluxo/src/CaixaEletronico.java
```

Os que dependem de outra classe precisam ser compilados juntos:

```bash
javac -encoding UTF-8 -d bin sistema-smart-tv/src/*.java
java -cp bin Usuario
```

Também dá para importar cada pasta como projeto no Eclipse.

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
