# ⏳ tiktoken

`tiktoken` is a fast BPE tokenizer for OpenAI models.

## Install

```bash
pip install tiktoken
```

## Quick start

```python
import tiktoken

enc = tiktoken.get_encoding("o200k_base")
tokens = enc.encode("hello world")
assert enc.decode(tokens) == "hello world"

# Get the tokenizer for a specific model:
enc = tiktoken.encoding_for_model("gpt-4o")
```

Refer to [tiktoken/core.py](tiktoken/core.py) for the full API.

## Performance

![Throughput comparison](perf_comparison.png)

Benchmarks use an 8.63 MB corpus (512 documents) on Apple M1 Pro (8 cores).
Output tokens match upstream `v0.14.0` for all 7 OpenAI encodings.

## Extending tiktoken

Make a custom `Encoding` object when you need more special tokens:

```python
import tiktoken

base = tiktoken.get_encoding("cl100k_base")
enc = tiktoken.Encoding(
    name="cl100k_im",
    pat_str=base._pat_str,
    mergeable_ranks=base._mergeable_ranks,
    special_tokens={
        **base._special_tokens,
        "<|im_start|>": 100264,
        "<|im_end|>": 100265,
    },
)
```

## License

MIT License. Refer to [LICENSE](LICENSE).
