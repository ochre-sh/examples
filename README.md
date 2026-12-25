# Ochre Examples

A collection of example applications and services built with [Ochre](https://ochrelang.org).

## Examples

| Example | Description | Highlights |
| --- | --- | --- |
| [`ochrebin`](./ochrebin) | File-backed URL shortener & paste HTTP service with a web UI | `http_serve`, JSON persistence, `@slug`, `@uuid`, HTML frontend |
| [`ochre-stash`](./ochre-stash) | Fast terminal CLI snippet & note manager with tags, pinning, search, and Markdown export | `args()`, CLI flag parsing, JSON persistence, `@slug`, `@uuid` |

## Running an Example

Each example is a self-contained Ochre project in its own directory. Pick one, `cd` into it, and run:

```bash
cd ochrebin
ochre check src/main.och
ochre test src/main.och
ochre run src/main.och
```

See each example's `README.md` for endpoints, configuration, and usage details.

## Adding a New Example

1. Create a new directory at the repository root (e.g. `my-example/`).
2. Include its own `ochre.toml`, `src/`, and `README.md`.
3. Add a row for it in the **Examples** table above.

## Author

Akarikev

## License

See [LICENSE](./LICENSE).
