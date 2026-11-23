# Issue drafts

Drafts for gaps found during the curation pass. They have not been opened on GitHub.

Every issue shares these acceptance criteria, on top of its own:

- [ ] Each new entry is free to read or watch, with no sign-up wall
- [ ] Each new entry walks through building the thing, or is a small codebase meant to be read end to end; framework tutorials go under **Then use the real thing** instead
- [ ] The link has been opened and checked by hand, not just pinged
- [ ] Entries follow the format in [CONTRIBUTING.md](CONTRIBUTING.md), with a difficulty tag and, where the length is clear, a time tag
- [ ] `python3 scripts/validate_readme.py README.md` passes and the link check is green

---

## 1. Add from-scratch resource for evaluation harnesses

**Section:** Build your own Evaluation Harness

After the curation pass the section holds a single Explainer; the eval frameworks moved to **Then use the real thing**.

- [ ] At least two code entries that build an eval loop by hand: load a dataset, run a model, score the outputs, report results
- [ ] At least one of them covers LLM-as-judge scoring or pairwise comparison
- [ ] Section reaches three or more entries

## 2. Add from-scratch resource for speech recognition

**Section:** Build your own Speech Recognition

Only the Whisper reference code remains in the main list.

- [ ] At least one tutorial that trains a small ASR model (for example CTC on spectrograms) from scratch
- [ ] At least one that explains the audio front end (log-mel features) in code
- [ ] Section reaches three or more entries

## 3. Add from-scratch resource for object detection

**Section:** Build your own Object Detector

Only the YOLOv3 walkthrough remains; the TorchVision fine-tuning tutorial moved to **Then use the real thing**.

- [ ] At least one more detector built from scratch (for example a DETR-style or single-stage anchor-based model)
- [ ] At least one entry that implements IoU, non-maximum suppression and mAP by hand
- [ ] Section reaches three or more entries

## 4. Add from-scratch resource for word embeddings

**Section:** Build your own Word Embeddings

Only one Explainer remains; Sentence Transformers moved to **Then use the real thing**.

- [ ] At least one tutorial that trains word2vec (skip-gram or CBOW, with negative sampling) in NumPy or PyTorch
- [ ] At least one that trains a sentence-embedding model with a contrastive loss written by hand
- [ ] Section reaches three or more entries

## 5. Add from-scratch resource for an MCP client and protocol

**Section:** Build your own MCP Server

Both current entries build on the official SDKs. Nothing shows the protocol itself.

- [ ] At least one tutorial or small repo that speaks MCP's JSON-RPC over stdio or HTTP without an SDK
- [ ] Ideally one that builds a client as well as a server
- [ ] The resource targets a current version of the MCP specification

## 6. Add from-scratch resource for a tool-calling loop

**Section:** Build your own AI Agent

The section has one code entry, a prompt-based ReAct loop. Amp's Go walkthrough in Coding Agent builds native tool calling, but there is no Python equivalent here.

- [ ] At least one tutorial that defines tool schemas, parses tool calls, runs them and feeds results back, with no agent framework
- [ ] It handles at least one error case (bad arguments or a failing tool)

## 7. Add from-scratch resource for BM25 and hybrid search

**Section:** Build your own RAG System (or Vector Database, if that fits better)

Lexical search is missing from the list. One verified lead: [BM25 intro notebook (ethen8181)](https://nbviewer.org/github/ethen8181/machine-learning/blob/master/search/bm25_intro.ipynb), which implements BM25 scoring as a small Python class.

- [ ] At least one entry that implements BM25 by hand
- [ ] At least one that combines lexical and vector scores (for example reciprocal rank fusion)
- [ ] Decide which section it belongs in and note why in the PR

## 8. Add from-scratch resource for browser agents

**Section:** Build your own Browser Agent

The section has three entries; only one is a step-by-step tutorial.

- [ ] At least one more tutorial that builds the observe, decide and act loop over a real page
- [ ] Preferably one that uses the accessibility tree or labelled elements rather than raw HTML
- [ ] Section reaches four or more entries

## 9. Add from-scratch resource for agent memory

**Section:** Build your own Agent Memory

The section has three entries.

- [ ] At least one more tutorial that builds memory without a memory library: summarising old turns, storing facts and recalling them by relevance and recency
- [ ] Preferably one that shows a reflection step (turning raw history into durable notes)
- [ ] Section reaches four or more entries

## 10. Add from-scratch resource for inference optimisations

**Section:** Build your own Inference Engine

The section has walkthroughs for the KV cache and quantisation. gpt-fast's source includes speculative decoding and nano-vllm's has a scheduler and block manager, but no step-by-step tutorial explains either.

- [ ] At least one entry that implements speculative decoding by hand
- [ ] At least one that implements continuous batching or a paged KV cache, explained step by step
