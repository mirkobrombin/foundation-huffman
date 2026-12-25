# huffman

The best prefix codes for symbols, for Foundation programs that read or write packed data.

- `Lengths` finds how many bits each symbol gets from how often it is seen. No code gets more bits than a limit, and the
  codes are the best ones under that limit.
- `Codes` returns the canonical codes, and `Reversed` turns one around for Deflate and Brotli.
- `NewLowDecoder` and `NewHighDecoder` find the symbol that some bits begin with. Codes of up to 9 bits take one look into a
  table.
- `NewLowDecoders` and `NewHighDecoders` hold many codes together, for formats that change between them all the time.
- `IsFull` tells whether some lengths leave codes free, which most formats forbid.

The package `bitio` reads and writes the bits.

## Use

```
dependency huffman ^0.1.0 registry foundation
dependency vec ^0.1.0 registry foundation
```

```foundation
import huffman
import vec

// Counts the bits that some symbols take together.
fn packedSize(counts vec.Words) Option<u64> {
    const lengths = huffman.Lengths(counts, 15) else {
        return .None
    }
    var bits u64 = 0
    var at usize = 0
    while at < counts.Len() {
        bits += counts.At(at) * lengths.At(at)
        at += 1
    }
    .Some(bits)
}
```

The tests make codes for 400 random sets of symbols, compare what they take with Huffman's own way of joining, and find
every code again.

## License

MIT OR Apache-2.0.
