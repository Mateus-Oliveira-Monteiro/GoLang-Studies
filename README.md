# 🃏 Go studies — Deck of cards

A **Go** language study project: a deck of cards that can be created, shuffled, dealt into hands, saved to a file and loaded back, with **automated tests**.

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Tests](https://img.shields.io/badge/go%20test-passing-2e9e6b)

## Concepts practiced

- **Custom types** over slices (`type deck []string`) and **methods with receivers** (`func (d deck) print()`).
- Functions with **multiple return values**: `deal(d, n)` returns the hand and the rest of the deck.
- Converting between slice and string with `strings.Join` and `strings.Split`.
- Reading and writing files with idiomatic error handling (`if err != nil`).
- Random numbers for shuffling.
- Tests with the `testing` package.

## Flow

```mermaid
flowchart LR
    N["newDeck()<br/>suits × values"] --> S["shuffle()"] --> D["deal(deck, 5)"]
    D --> H[hand of 5 cards]
    D --> R[rest of the deck]
    N --> W["saveToFile('my_cards')"] --> F[(my_cards file)] --> L["newDeckFromFile()"]
```

## How to run

```bash
cd cards
go run .
go test -v
```

## Structure

```
cards/
├── main.go         # creates, shuffles, prints and deals
├── deck.go         # the deck type and its operations
├── deck_test.go    # creation and save/load tests
└── my_cards        # sample deck saved to a file
```
