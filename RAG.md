PhantomEval supports evaluation of RAG methods via FlashRAG and vLLM.

## FlashRAG

FlashRAG should automatically be installed by `pip install phantom-wiki[eval]`. Assuming it's installed, please follow these steps to generate a corpus:

1. To save the corpus in .jsonl format, please run:
```bash
python examples/flashrag/save_as_jsonl.py --dataset DATASET --split_list SPLIT_LIST
```
SPLIT_LIST can be a single split name or a list of split names. If loading a dataset from a local directory (e.g., wiki-v1-easy), additionally pass in the `--from_local` flag.

This script will save the .jsonl file in `indexes/<split>` for each split in SPLIT_LIST.

2. Then to index the corpus (as an example):
```bash
python -m flashrag.retriever.index_builder --retrieval_method bm25 --corpus_path /share/nikola/phantom-wiki-rag/wiki-v1-easy/corpus/depth_20_size_500_seed_1.jsonl --bm25_backend bm25s --save_dir /share/nikola/phantom-wiki-rag/wiki-v1-easy/indexes/depth_20_size_500_seed_1
```

## vLLM