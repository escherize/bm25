# bm25

A pure Blood (`v0.0.26`) BM25 / BM25F full-text ranking engine, Unicode-aware tokenizer, and IDF-weighted snippet extractor.

- **Zero ambient I/O** (`caps: []`, `test_caps: []`)
- **Zero external dependencies** (Blood `std` only)
- **Robertson, Zaragoza & Taylor BM25F** with per-field weights, per-field `b` length normalization, and optional asymptotic field ceilings (`c * tf / (c + tf)`)
- **Prefix-as-you-type** on the trailing query word, capped strictly below every whole-word match
- **Optional identifier tiering** (`Tier.Partial`, `Tier.Exact`) so exact key/ID matches always outrank body mentions
- **UTF-8 safe snippet extractor** centering the highest-IDF multi-term window with whole-word trimming and lightweight Markdown stripping (`bm25.plain`)
- **Frugal allocations** — streams tokens directly into per-document counters (~1–3 ms on 1,000 multi-field documents)

Extracted from [drip](https://github.com/escherize/drip).

## Install

```sh
blood pkg add github:escherize/bm25@v0.1.0
```

Or in `package.blood`:

```blood
Dep {
    name: "bm25"
    source: .Git { url: "https://github.com/escherize/bm25.git", tag: "v0.1.0" }
}
```

## Quickstart

### Single-field BM25

```blood
let hits = bm25.search_texts(
    [
        "Fix the mutex deadlock in the scheduler",
        "Nightly CI log with unrelated warnings",
        "Add deadlock detection to the lock graph",
    ],
    "deadlock",
)
// hits[0].doc is the best matching index, sorted descending by score
```

### Multi-field BM25F with ceilings and snippets

```blood
let cfg = bm25.Config {}
let fields = [
    bm25.Field { weight: 3.0, b: 0.75, ceiling: .None },        // title
    bm25.Field { weight: 1.0, b: 0.75, ceiling: .Some(1.5) },   // body (capped below half a title)
]
let q = bm25.Query.parse_with("critical pa", cfg)

let docs: Vec<bm25.Doc> = []
for item in items {
    let d = bm25.Doc.new(fields.len(), q)
    d.read_field(0, item.title, q)
    d.read_field(1, item.body, q)
    docs.push(d)
}

let stats = bm25.Stats.compute(fields, docs, q, cfg)
let ranked = bm25.rank_with_stats(docs, stats)
for r in ranked {
    let d = docs[r.doc]
    let text = bm25.plain(items[r.doc].body)
    let idf = stats.effective_idf(d)
    let spots = bm25.spots_in(text, q.terms, d.filled_in(q.open))
    let excerpt = bm25.extract(text, spots, idf, bm25.DEFAULT_SNIPPET_BYTES)
}
```

## Development

```sh
blood check
blood test
blood lint
```

## License

MIT — Copyright (c) 2026 Bryan Maass.
