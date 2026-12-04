# Cannot load SentencePiece BPE tokenizer without `byte_fallback`

`mrinaldi/Gettone` fails to load with:

```
RuntimeError: Unknown pre_tokenizer Split regexes, no fast pretokenizer for: ["(\\[P\\]|\\[T\\]|\\[/T\\])"]
```

Gettone is a 32k SentencePiece-style BPE (`model.type=BPE`, `byte_fallback=false`, `unk_token=None`) configured as:

- `pre_tokenizer`: `Sequence[Split([P]|[T]|[/T], isolated), Metaspace("▁", prepend=always)]`
- `normalizer`: `Sequence[Replace(<regex whitelist>, ""), NFC]`

Because `byte_fallback=false`, `load_hf_slice` routes it to the ByteLevel loader, which rejects the Split regex, Metaspace, and regex normalizers. Routed to the SentencePiece backend it produces exactly the same ids as HF: characters missing from the vocab are simply dropped, which is HF's behavior for a BPE without `unk_token`.

Would you accept a PR that:

- selects the SentencePiece backend when a `Metaspace` pre-tokenizer (or `Prepend`/`Precompiled` normalizer) is present, not only when `byte_fallback` is set;
- allows `byte_fallback=false`, leaving `byte_fallback_ids` empty so unknown characters are dropped;
- supports `NFC` and general regex `Replace` in `parse_sp_normalizer`;
- ignores an `Isolated` Split whose alternatives are all added tokens, since HF's AddedVocabulary already isolates those before the pre-tokenizer.

I have a local patch that matches HF on a fuzz corpus and on Italian text; happy to send it.
