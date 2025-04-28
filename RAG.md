PhantomEval supports evaluation of RAG methods via FlashRAG and vLLM.

## FlashRAG

FlashRAG should automatically be installed by `pip install phantom-wiki[eval]`. Assuming it's installed, please follow these steps to generate a corpus:

1. To dump the corpus first run:
```bash
python examples/phantomwiki_v1/dump_pw_corpus.py
```

> \[!WARNING\]
> change the path inside

2. Then to index the corpus (as an example):
```bash
python -m flashrag.retriever.index_builder --retrieval_method bm25 --corpus_path /share/nikola/phantom-wiki-rag/wiki-v1-easy/corpus/depth_20_size_500_seed_1.jsonl --bm25_backend bm25s --save_dir /share/nikola/phantom-wiki-rag/wiki-v1-easy/indexes/depth_20_size_500_seed_1
```

## vLLM