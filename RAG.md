PhantomEval supports evaluation of RAG methods via FlashRAG and vLLM.

## FlashRAG

FlashRAG should automatically be installed by `pip install phantom-wiki[eval]`. Assuming it's installed, please follow these steps to generate a corpus:

1. To save the corpus in .jsonl format, please run:
```bash
python examples/flashrag/save_as_jsonl.py --dataset DATASET --split_list SPLIT_LIST
```
SPLIT_LIST can be a single split name or a list of split names. If loading a dataset from a local directory (e.g., wiki-v1-easy), additionally pass in the `--from_local` flag.

For each split in SPLIT_LIST, a .jsonl file will be generated at `indexes/<split>.jsonl` containing the corpus data and second .json file will be generated at `dataset/<split>.jsonl` containing the QA pairs.

2. To construct a BM25 index, please run:
```bash
python -m flashrag.retriever.index_builder --retrieval_method bm25 --corpus_path corpus/<split>.jsonl --bm25_backend bm25s --save_dir SAVE_DIR
```

> \[!TIP\]
> As a convention, set SAVE_DIR to be `indexes/<split>`

References:
- https://github.com/RUC-NLPIR/FlashRAG/blob/main/docs/original_docs/reproduce_experiment.md
- https://github.com/RUC-NLPIR/FlashRAG/blob/main/docs/original_docs/introduction_for_beginners_en.md

## vLLM