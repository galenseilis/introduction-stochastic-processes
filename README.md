# An Introduction to Stochastic Processes

Source for *An Introduction to Stochastic Processes* by Galen Seilis.

The book covers measure-theoretic foundations, martingale theory, Markov processes, stochastic analysis, stationary/ergodic processes, renewal and queueing theory, simulation, causal inference, and indivisible stochastic processes.

## Structure

- `src/` — book chapters (Markdown), organized by topic.
- `index.md` — book front matter / landing page.
- `indivisible-stochastic-processes-full/` — Quarto source and bibliography for the indivisible-processes material.
- `code/` — Rust crate with supporting simulation code.
- `book.toml` — [mdBook](https://rust-lang.github.io/mdBook/) configuration.
- `_quarto.yml` — [Quarto](https://quarto.org/) book configuration.

## Build

### mdBook

```bash
mdbook build
```

The rendered site is written to `book/`.

### Quarto

```bash
quarto render
```

The rendered site is written to `_book/` (or as configured by Quarto).

## License

See [LICENSE](LICENSE).
