# 🃏 Estudos de Go — Baralho de cartas

Projeto de estudo da linguagem **Go**: um baralho que pode ser criado, embaralhado, distribuído em mãos, salvo em arquivo e recarregado, com **testes automatizados**.

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Testes](https://img.shields.io/badge/go%20test-passing-2e9e6b)

## Conceitos praticados

- **Tipos personalizados** sobre slices (`type deck []string`) e **métodos com receptor** (`func (d deck) print()`).
- Funções com **múltiplos retornos**: `deal(d, n)` devolve a mão e o restante do baralho.
- Conversão entre slice e string com `strings.Join` e `strings.Split`.
- Leitura e escrita de arquivos com tratamento de erro idiomático (`if err != nil`).
- Números aleatórios para embaralhar.
- Testes com o pacote `testing`.

## Fluxo

```mermaid
flowchart LR
    N["newDeck()<br/>naipes × valores"] --> S["shuffle()"] --> D["deal(deck, 5)"]
    D --> H[mão de 5 cartas]
    D --> R[restante do baralho]
    N --> W["saveToFile('my_cards')"] --> F[(arquivo my_cards)] --> L["newDeckFromFile()"]
```

## Como executar

```bash
cd cards
go run .
go test -v
```

## Estrutura

```
cards/
├── main.go         # cria, embaralha, imprime e distribui
├── deck.go         # tipo deck e suas operações
├── deck_test.go    # testes de criação e de salvar/carregar
└── my_cards        # exemplo de baralho salvo em arquivo
```
