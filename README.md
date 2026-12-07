<div align="center">

<img src="assets/banner.png" alt="Build Your Own AI: learn AI, LLMs and agents by building them from scratch" width="100%">

A curated, free and open-source list of **110+ step-by-step guides and small, readable codebases across 33 topics** for recreating the AI systems you use every day: from a 100-line autograd engine to a GPT, a RAG pipeline and a coding agent. Production frameworks that you use rather than build are kept apart at the end, under [Then use the real thing](#then-use-the-real-thing).

[![Stars](https://img.shields.io/github/stars/Shashwat-19/build-your-own-ai?style=flat&logo=github)](https://github.com/Shashwat-19/build-your-own-ai/stargazers)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Links](https://github.com/Shashwat-19/build-your-own-ai/actions/workflows/links.yml/badge.svg)](https://github.com/Shashwat-19/build-your-own-ai/actions/workflows/links.yml)

</div>

> *"What I cannot create, I do not understand."* — Richard Feynman

Every resource here is **free to read or watch**. Each entry is tagged with the language you will write, or **Explainer** for conceptual write-ups worth reading alongside the code. `[video]` marks video walkthroughs.

⭐ marks where to start in each section. Tags give difficulty (**Beginner** needs only Python, **Intermediate** assumes the basics from earlier sections, **Advanced** assumes solid ML or systems experience) and a rough number of hours to work through it once, left out where the length is unclear.

If this list saves you time, **star the repo** so other learners can find it, and **watch → Releases** to hear when new sections land.

## Where to start

Not sure where to begin? Follow the stack from the bottom up:

1. **Foundations** → build a [neural network](#build-your-own-neural-network) and an [autograd engine](#build-your-own-autograd-engine)
2. **Language models** → a [tokenizer](#build-your-own-tokenizer), a [transformer](#build-your-own-transformer), then a [GPT](#build-your-own-gpt)
3. **Training** → [fine-tune](#build-your-own-fine-tuning-pipeline) it, then [align](#build-your-own-rlhf--reasoning-model) it
4. **Systems** → [serve it fast](#build-your-own-inference-engine), give it [retrieval](#build-your-own-rag-system), then turn it into an [agent](#build-your-own-ai-agent)

## Contents

**Foundations**
* [Neural Network](#build-your-own-neural-network)
* [Autograd Engine](#build-your-own-autograd-engine)
* [Tensor Library & GPU Kernels](#build-your-own-tensor-library--gpu-kernels)
* [Recurrent Language Model](#build-your-own-recurrent-language-model)

**Language Models**
* [Tokenizer](#build-your-own-tokenizer)
* [Word Embeddings](#build-your-own-word-embeddings)
* [Transformer](#build-your-own-transformer)
* [GPT](#build-your-own-gpt)
* [Llama](#build-your-own-llama)
* [Mixture of Experts](#build-your-own-mixture-of-experts)

**Training & Alignment**
* [Distributed Training](#build-your-own-distributed-training)
* [Fine-tuning Pipeline](#build-your-own-fine-tuning-pipeline)
* [RLHF & Reasoning Model](#build-your-own-rlhf--reasoning-model)

**Inference**
* [Inference Engine](#build-your-own-inference-engine)

**Vision, Audio & Generative Models**
* [Object Detector](#build-your-own-object-detector)
* [Vision Transformer](#build-your-own-vision-transformer)
* [CLIP](#build-your-own-clip)
* [Vision-Language Model](#build-your-own-vision-language-model)
* [Diffusion Model](#build-your-own-diffusion-model)
* [GAN](#build-your-own-gan)
* [Speech Recognition](#build-your-own-speech-recognition)

**Reinforcement Learning**
* [RL Agent](#build-your-own-rl-agent)
* [AlphaZero](#build-your-own-alphazero)

**Retrieval**
* [Vector Database](#build-your-own-vector-database)
* [RAG System](#build-your-own-rag-system)

**Agents**
* [AI Agent](#build-your-own-ai-agent)
* [Coding Agent](#build-your-own-coding-agent)
* [Multi-Agent System](#build-your-own-multi-agent-system)
* [MCP Server](#build-your-own-mcp-server)
* [Browser Agent](#build-your-own-browser-agent)
* [Agent Memory](#build-your-own-agent-memory)

**Shipping It**
* [Evaluation Harness](#build-your-own-evaluation-harness)
* [Production ML System](#build-your-own-production-ml-system)

**[Full Courses](#full-courses)** · **[Then use the real thing](#then-use-the-real-thing)** · **[Contributing](#contributing)**

---

## Foundations

### Build your own Neural Network

* [**Python**: _The spelled-out intro to neural networks and backpropagation_](https://www.youtube.com/watch?v=VMj-3S1tku0) `[video]` ⭐ · Beginner · 5h
* [**Python**: _Machine Learning for Beginners: An Introduction to Neural Networks_](https://victorzhou.com/blog/intro-to-neural-networks/) · Beginner · 3h
* [**Python**: _CNNs, Part 1: An Introduction to Convolutional Neural Networks_](https://victorzhou.com/blog/intro-to-cnns-part-1/) · Beginner · 2h
* [**Python**: _Neural Networks and Deep Learning: a free online book_](http://neuralnetworksanddeeplearning.com/) · Beginner

### Build your own Autograd Engine

* [**Python**: _micrograd: a tiny scalar-valued autograd engine_](https://github.com/karpathy/micrograd) ⭐ · Beginner
* [**Python**: _MiniTorch: a DIY teaching library for machine learning engineers_](https://minitorch.github.io/) · Intermediate
* [**Python**: _Autodidax: JAX core from scratch_](https://docs.jax.dev/en/latest/autodidax.html) · Advanced · 8h

### Build your own Tensor Library & GPU Kernels

* [**Python**: _Tensor Puzzles: implement NumPy functions with broadcasting only_](https://github.com/srush/Tensor-Puzzles) ⭐ · Intermediate
* [**Python**: _GPU Puzzles: learn CUDA programming through puzzles_](https://github.com/srush/GPU-Puzzles) · Intermediate
* [**Python**: _Triton tutorials: vector add, fused softmax, matmul and Flash Attention_](https://triton-lang.org/main/getting-started/tutorials/index.html) · Advanced
* [**CUDA**: _GPU MODE lecture series_](https://github.com/gpu-mode/lectures) · Advanced

### Build your own Recurrent Language Model

* [**Python**: _The Unreasonable Effectiveness of Recurrent Neural Networks_](https://karpathy.github.io/2015/05/21/rnn-effectiveness/) ⭐ · Intermediate · 3h
* [**Python**: _min-char-rnn: a character-level RNN in 112 lines of NumPy_](https://gist.github.com/karpathy/d4dee566867f8291f086) · Intermediate · 1h
* [**Python**: _makemore: bigram, MLP, RNN and transformer character models_](https://github.com/karpathy/makemore) · Intermediate
* [**Explainer**: _Understanding LSTM Networks_](https://colah.github.io/posts/2015-08-Understanding-LSTMs/) · Intermediate · 1h

## Language Models

### Build your own Tokenizer

* [**Python**: _Let's build the GPT Tokenizer_](https://www.youtube.com/watch?v=zduSFxRajkE) `[video]` ⭐ · Beginner · 5h
* [**Python**: _minbpe: minimal byte-pair encoding used in LLM tokenisation_](https://github.com/karpathy/minbpe) · Beginner
* [**Python**: _Hugging Face LLM Course: building a tokenizer, block by block_](https://huggingface.co/learn/llm-course/chapter6/1) · Beginner

### Build your own Word Embeddings

* [**Explainer**: _The Illustrated Word2vec_](https://jalammar.github.io/illustrated-word2vec/) ⭐ · Beginner · 1h

### Build your own Transformer

* [**Explainer**: _The Illustrated Transformer_](https://jalammar.github.io/illustrated-transformer/) · Intermediate · 1h
* [**Python**: _The Annotated Transformer_](https://nlp.seas.harvard.edu/annotated-transformer/) · Intermediate · 3h
* [**Python**: _Transformers from scratch_](https://peterbloem.nl/blog/transformers) ⭐ · Intermediate · 3h
* [**Python**: _GPT in 60 Lines of NumPy_](https://jaykmody.com/blog/gpt-from-scratch/) · Intermediate · 4h
* [**Python**: _Attention Is All You Need, implemented in PyTorch_](https://github.com/hkproj/pytorch-transformer) · Intermediate
* [**Explainer**: _The Illustrated BERT, ELMo, and co._](https://jalammar.github.io/illustrated-bert/) · Intermediate · 1h

### Build your own GPT

* [**Python**: _Let's build GPT: from scratch, in code, spelled out_](https://www.youtube.com/watch?v=kCc8FmEb1nY) `[video]` ⭐ · Intermediate · 4h
* [**Python**: _Let's reproduce GPT-2 (124M)_](https://www.youtube.com/watch?v=l8pRSuU81PU) `[video]` · Advanced · 9h
* [**Python**: _nanoGPT: the simplest, fastest repository for training medium-sized GPTs_](https://github.com/karpathy/nanoGPT) · Intermediate
* [**Python**: _Build a Large Language Model (From Scratch)_](https://github.com/rasbt/LLMs-from-scratch) · Intermediate
* [**Python**: _nanochat: the full ChatGPT pipeline (tokenizer → pretraining → SFT → RL → web UI)_](https://github.com/karpathy/nanochat) · Advanced
* [**C/CUDA**: _llm.c: GPT-2 training in raw C and CUDA_](https://github.com/karpathy/llm.c) · Advanced
* [**Explainer**: _The Illustrated GPT-2_](https://jalammar.github.io/illustrated-gpt2/) · Intermediate · 1h

### Build your own Llama

* [**Python**: _llama3 from scratch, one matrix multiplication at a time_](https://github.com/naklecha/llama3-from-scratch) ⭐ · Intermediate
* [**Python**: _Coding LLaMA 2 from scratch in PyTorch_](https://github.com/hkproj/pytorch-llama) · Intermediate
* [**C**: _llama2.c: Llama 2 inference in one file of pure C_](https://github.com/karpathy/llama2.c) · Intermediate

### Build your own Mixture of Experts

* [**Explainer**: _Mixture of Experts Explained_](https://huggingface.co/blog/moe) · Intermediate · 1h
* [**Python**: _makeMoE: a sparse mixture-of-experts language model from scratch_](https://github.com/AviSoori1x/makeMoE) ⭐ · Intermediate

## Training & Alignment

### Build your own Distributed Training

* [**Explainer**: _The Ultra-Scale Playbook: training LLMs on GPU clusters_](https://huggingface.co/spaces/nanotron/ultrascale-playbook) ⭐ · Advanced
* [**Python**: _picotron: minimal 4D parallelism (data, tensor, pipeline, context)_](https://github.com/huggingface/picotron) · Advanced

### Build your own Fine-tuning Pipeline

* [**Python**: _Classification and instruction fine-tuning (Build a LLM From Scratch, ch. 6–7)_](https://github.com/rasbt/LLMs-from-scratch/tree/main/ch07) ⭐ · Intermediate
* [**Python**: _LoRA from scratch (Build a LLM From Scratch, appendix E)_](https://github.com/rasbt/LLMs-from-scratch/tree/main/appendix-E) · Intermediate
* [**Python**: _LoRA: the reference implementation from the paper authors_](https://github.com/microsoft/LoRA) · Intermediate

### Build your own RLHF & Reasoning Model

* [**Explainer**: _Illustrating Reinforcement Learning from Human Feedback_](https://huggingface.co/blog/rlhf) · Intermediate · 1h
* [**Explainer**: _The RLHF Book_](https://rlhfbook.com/) · Advanced
* [**Python**: _Direct Preference Optimization from scratch_](https://github.com/rasbt/LLMs-from-scratch/tree/main/ch07/04_preference-tuning-with-dpo) ⭐ · Intermediate
* [**Python**: _Build a Reasoning Model (From Scratch)_](https://github.com/rasbt/reasoning-from-scratch) · Intermediate
* [**Python**: _simple_GRPO: a minimal GRPO implementation_](https://github.com/lsdefine/simple_GRPO) · Advanced

## Inference

### Build your own Inference Engine

* [**Python**: _Understanding and coding the KV cache from scratch_](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms) ⭐ · Intermediate · 2h
* [**Explainer**: _A Visual Guide to Quantization_](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization) · Intermediate · 1h
* [**Python**: _gpt-fast: fast transformer inference in under 1,000 lines of PyTorch_](https://github.com/meta-pytorch/gpt-fast) · Advanced
* [**Python**: _nano-vllm: a lightweight vLLM built from scratch_](https://github.com/GeeeekExplorer/nano-vllm) · Advanced

## Vision, Audio & Generative Models

### Build your own Object Detector

* [**Python**: _YOLOv3 from scratch in PyTorch_](https://github.com/aladdinpersson/Machine-Learning-Collection/tree/master/ML/Pytorch/object_detection/YOLOv3) ⭐ · Intermediate

### Build your own Vision Transformer

* [**Python**: _Transformers for Vision (Dive into Deep Learning, 11.8): patch embedding and ViT block by block_](https://d2l.ai/chapter_attention-mechanisms-and-transformers/vision-transformer.html) ⭐ · Intermediate · 1h
* [**Python**: _ViT model from scratch: the paper implemented step by step in PyTorch_](https://lijiaqi.github.io/blog/2022-05-21-vit/) · Intermediate · 2h
* [**Python**: _Vision Transformer from Scratch in PyTorch: a small, commented ViT for MNIST and CIFAR_](https://github.com/s-chh/PyTorch-Scratch-Vision-Transformer-ViT) · Intermediate
* [**Python**: _UvA DL Tutorial 15: Vision Transformers, built and trained on CIFAR-10_](https://uvadlc-notebooks.readthedocs.io/en/latest/tutorial_notebooks/tutorial15/Vision_Transformer.html) · Intermediate · 2h
* [**Python**: _vit-pytorch: Vision Transformer and its variants in PyTorch_](https://github.com/lucidrains/vit-pytorch) · Intermediate

### Build your own CLIP

* [**Python**: _A simple PyTorch implementation of OpenAI CLIP_](https://github.com/moein-shariatnia/OpenAI-CLIP) ⭐ · Intermediate
* [**Python**: _Building CLIP From Scratch: image and text encoders plus contrastive loss, trained on Flickr captions_](https://ankitamungalpara.github.io/docs/generative-ai/2025-02-21-clip-from-scratch.html) · Intermediate · 3h
* [**Python**: _Training a CLIP Model from Scratch for Text-to-Image Retrieval_](https://learnopencv.com/clip-model/) · Intermediate · 2h
* [**Python**: _The Annotated CLIP (Part 2): the model and training code, explained line by line_](https://amaarora.github.io/posts/2023-03-11_Understanding_CLIP_part_2.html) · Advanced · 2h

### Build your own Vision-Language Model

* [**Python**: _nanoVLM: the simplest repository to train a small VLM_](https://github.com/huggingface/nanoVLM) · Advanced
* [**Python**: _seemore: a vision-language model from scratch_](https://github.com/AviSoori1x/seemore) ⭐ · Intermediate

### Build your own Diffusion Model

* [**Explainer**: _What are Diffusion Models?_](https://lilianweng.github.io/posts/2021-07-11-diffusion-models/) · Advanced · 2h
* [**Python**: _The Annotated Diffusion Model_](https://huggingface.co/blog/annotated-diffusion) ⭐ · Intermediate · 3h
* [**Python**: _minDiffusion: self-contained, minimal DDPM_](https://github.com/cloneofsimo/minDiffusion) · Intermediate
* [**Python**: _Stable Diffusion from scratch in PyTorch_](https://github.com/hkproj/pytorch-stable-diffusion) · Advanced
* [**Python**: _fast.ai Part 2: From Deep Learning Foundations to Stable Diffusion_](https://course.fast.ai/Lessons/part2.html) · Intermediate

### Build your own GAN

* [**Python**: _Generative Adversarial Networks (Dive into Deep Learning, 20.1): a first GAN on toy data_](https://d2l.ai/chapter_generative-adversarial-networks/gan.html) ⭐ · Intermediate · 2h
* [**Python**: _From Scratch: Generative Adversarial Networks, implementing the original paper on MNIST_](https://ym2132.github.io/GenerativeAdversarialNetworks_Goodfellow) · Intermediate · 2h
* [**Python**: _Deep Convolutional GANs (Dive into Deep Learning, 20.2)_](https://d2l.ai/chapter_generative-adversarial-networks/dcgan.html) · Intermediate · 2h
* [**Python**: _DCGAN tutorial: generate faces with PyTorch_](https://docs.pytorch.org/tutorials/beginner/dcgan_faces_tutorial.html) · Intermediate · 3h
* [**Python**: _PyTorch-GAN: short implementations of many GAN variants (no longer maintained)_](https://github.com/eriklindernoren/PyTorch-GAN) · Intermediate

### Build your own Speech Recognition

* [**Python**: _Whisper: OpenAI's reference implementation_](https://github.com/openai/whisper) ⭐ · Advanced

## Reinforcement Learning

### Build your own RL Agent

* [**Python**: _Spinning Up in Deep RL_](https://spinningup.openai.com/) · Intermediate
* [**Python**: _Hugging Face Deep RL Course_](https://huggingface.co/learn/deep-rl-course) ⭐ · Beginner
* [**Python**: _Reinforcement Learning (DQN) tutorial_](https://docs.pytorch.org/tutorials/intermediate/reinforcement_q_learning.html) · Intermediate · 2h
* [**Python**: _CleanRL: single-file implementations of PPO, DQN, SAC and more_](https://github.com/vwxyzjn/cleanrl) · Intermediate

### Build your own AlphaZero

* [**Python**: _A Simple Alpha(Go) Zero Tutorial_](https://suragnair.github.io/posts/alphazero.html) ⭐ · Intermediate · 1h
* [**Python**: _alpha-zero-general: AlphaZero for any game_](https://github.com/suragnair/alpha-zero-general) · Intermediate

## Retrieval

### Build your own Vector Database

* [**Explainer**: _Hierarchical Navigable Small Worlds (HNSW)_](https://www.pinecone.io/learn/series/faiss/hnsw/) · Intermediate · 1h
* [**Python**: _Hierarchical Navigable Small Worlds: a basic HNSW index in NumPy_](https://fzliu.github.io/blog/hierarchical-navigable-small-worlds) ⭐ · Intermediate · 1h
* [**Python**: _Locality Sensitive Hashing: shingling, MinHash and banding in plain Python_](https://www.pinecone.io/learn/series/faiss/locality-sensitive-hashing/) · Beginner · 2h
* [**Python**: _Product Quantization: compress vectors by hand, then with Faiss_](https://www.pinecone.io/learn/series/faiss/product-quantization/) · Intermediate · 2h
* [**Python**: _Building a Vector Search Engine from Scratch: flat, IVF and HNSW indexes in NumPy_](https://dev.to/hajirufai/building-a-vector-search-engine-from-scratch-in-python-flat-ivf-hnsw-1kb9) · Intermediate · 1h
* [**C++**: _hnswlib: header-only HNSW you can read in an afternoon_](https://github.com/nmslib/hnswlib) · Advanced

### Build your own RAG System

* [**Python**: _RAG From Scratch_](https://github.com/langchain-ai/rag-from-scratch) ⭐ · Beginner
* [**Explainer**: _Introducing Contextual Retrieval_](https://www.anthropic.com/research/contextual-retrieval) · Intermediate · 1h
* [**Python**: _RAG Techniques: 30+ advanced retrieval techniques as notebooks_](https://github.com/NirDiamant/RAG_Techniques) · Intermediate
* [**Python**: _nano-graphrag: a simple, hackable GraphRAG_](https://github.com/gusye1234/nano-graphrag) · Advanced

## Agents

### Build your own AI Agent

* [**Explainer**: _Building Effective Agents_](https://www.anthropic.com/research/building-effective-agents) · Beginner · 1h
* [**Explainer**: _LLM Powered Autonomous Agents_](https://lilianweng.github.io/posts/2023-06-23-agent/) · Intermediate · 2h
* [**Python**: _A simple Python implementation of the ReAct pattern_](https://til.simonwillison.net/llms/python-react-pattern) ⭐ · Beginner · 1h

### Build your own Coding Agent

* [**Go**: _How to Build an Agent_](https://ampcode.com/notes/how-to-build-an-agent) ⭐ · Beginner · 3h
* [**Python**: _mini-swe-agent: a 100-line agent that solves GitHub issues_](https://github.com/SWE-agent/mini-swe-agent) · Intermediate

### Build your own Multi-Agent System

* [**Explainer**: _How we built our multi-agent research system_](https://www.anthropic.com/research/multi-agent-research-system) · Intermediate · 1h
* [**Python**: _How to Build Your First Multi-Agent AI System: three agents in plain Python, then the same in LangGraph_](https://www.freecodecamp.org/news/how-to-build-your-first-multi-agent-ai-system-in-python-and-langgraph) ⭐ · Beginner · 1h
* [**Python**: _Orchestrator-workers: a lead model splits the task and hands parts to worker calls_](https://github.com/anthropics/claude-cookbooks/blob/main/patterns/agents/orchestrator_workers.ipynb) · Intermediate · 1h
* [**Python**: _Orchestrating Agents: Routines and Handoffs, the ideas behind Swarm on the raw API_](https://developers.openai.com/cookbook/examples/orchestrating_agents) · Intermediate · 2h
* [**Python**: _Swarm: educational framework for agent handoffs (superseded by the OpenAI Agents SDK; read it for the ideas)_](https://github.com/openai/swarm) · Intermediate

### Build your own MCP Server

* [**Python/TypeScript**: _Build an MCP server (official quickstart)_](https://modelcontextprotocol.io/quickstart/server) ⭐ · Beginner
* [**Python/TypeScript**: _Reference MCP servers_](https://github.com/modelcontextprotocol/servers) · Intermediate

### Build your own Browser Agent

* [**Python**: _How to Build an AI Agent That Can Browse the Web: a Playwright controller and agent loop from scratch_](https://dev.to/trismegistus/how-to-build-an-ai-agent-that-can-browse-the-web-and-extract-data-1d3c) ⭐ · Intermediate · 1h
* [**Python**: _Claude browser-use demo: a minimal reference browser tool and agent loop on Playwright_](https://github.com/anthropics/claude-quickstarts/tree/main/browser-use-demo) · Intermediate
* [**Python**: _WebVoyager: the research code for a web agent that reads screenshots and page elements_](https://github.com/MinorJerry/WebVoyager) · Advanced

### Build your own Agent Memory

* [**Explainer**: _Effective context engineering for AI agents: compaction, note-taking and sub-agents_](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · Intermediate · 1h
* [**Python**: _Build AI Agent Memory From Scratch: a short-term window plus embedding recall of old chats_](https://dev.to/zachary62/build-ai-agent-memory-from-scratch-tutorial-for-dummies-47ma) ⭐ · Beginner · 2h
* [**Python**: _Memory Systems for Agents: episodic log, vector recall, compaction and reflection from scratch_](https://prakashkagitha.github.io/llm-stack-book/08-agents-harness/05-agent-memory.html) · Intermediate · 4h

## Shipping It

### Build your own Evaluation Harness

* [**Explainer**: _Your AI Product Needs Evals_](https://hamel.dev/blog/posts/evals/) ⭐ · Beginner · 1h

### Build your own Production ML System

* [**Python**: _Made With ML: design, develop, deploy and iterate on ML systems_](https://github.com/GokuMohandas/Made-With-ML) ⭐ · Intermediate
* [**Python**: _MLOps Zoomcamp_](https://github.com/DataTalksClub/mlops-zoomcamp) · Intermediate
* [**Python**: _LLM Zoomcamp_](https://github.com/DataTalksClub/llm-zoomcamp) · Intermediate

---

## Full Courses

Free, end-to-end curricula for when you want structure rather than a single project.

* [**Neural Networks: Zero to Hero**](https://karpathy.ai/zero-to-hero.html): Andrej Karpathy, backprop to GPT `[video]` ⭐ · Beginner
* [**Stanford CS336: Language Modeling from Scratch**](https://cs336.stanford.edu/) · Advanced
* [**Stanford CS231n: Deep Learning for Computer Vision**](https://cs231n.github.io/) · Intermediate
* [**Stanford CS224n: NLP with Deep Learning**](https://web.stanford.edu/class/cs224n/) · Intermediate
* [**MIT 6.S191: Introduction to Deep Learning**](https://introtodeeplearning.com/) `[video]` · Beginner
* [**fast.ai: Practical Deep Learning for Coders**](https://course.fast.ai/) `[video]` · Beginner
* [**Dive into Deep Learning**](https://d2l.ai/): interactive book with code in PyTorch, JAX and TensorFlow · Beginner

---

## Then use the real thing

Once you have built a small version, these are the production frameworks, libraries and courses worth knowing. They teach you to use a tool rather than build one, so they sit outside the main list.

### Deep learning frameworks

* [**Python**: _tinygrad: a minimalist deep learning framework, now too large to read in one sitting_](https://github.com/tinygrad/tinygrad)

### Training, fine-tuning and RL

* [**Python**: _Unsloth notebooks: free Colab fine-tuning recipes_](https://github.com/unslothai/notebooks)
* [**Python**: _Open R1: a fully open reproduction of DeepSeek-R1_](https://github.com/huggingface/open-r1)
* [**Python**: _TinyZero: reproduce DeepSeek R1-Zero's "aha moment" for under $30 (deprecated by its authors in favour of veRL)_](https://github.com/Jiayi-Pan/TinyZero)

### Inference engines

* [**C++**: _llama.cpp: LLM inference in C/C++_](https://github.com/ggml-org/llama.cpp)
* [**C++**: _whisper.cpp: Whisper inference in plain C/C++_](https://github.com/ggml-org/whisper.cpp)

### Embeddings and retrieval

* [**Python**: _Sentence Transformers: training embedding models_](https://sbert.net/docs/sentence_transformer/training_overview.html)
* [**Python**: _GraphRAG: Microsoft's graph-based RAG_](https://github.com/microsoft/graphrag)

### Vision and audio

* [**Python**: _TorchVision object detection fine-tuning tutorial_](https://docs.pytorch.org/tutorials/intermediate/torchvision_tutorial.html)
* [**Python**: _Hugging Face Audio Course_](https://huggingface.co/learn/audio-course)

### Agent frameworks

* [**Python**: _smolagents: agents that think in code_](https://github.com/huggingface/smolagents)
* [**Python**: _OpenAI Agents SDK_](https://github.com/openai/openai-agents-python)
* [**Python**: _AutoGen (archived; Microsoft points new users to Agent Framework)_](https://github.com/microsoft/autogen)
* [**Python**: _SWE-agent: the full research system_](https://github.com/SWE-agent/SWE-agent)
* [**Python**: _browser-use: make websites accessible to AI agents_](https://github.com/browser-use/browser-use)

### Agent memory

* [**Python**: _Letta (MemGPT): stateful agents with self-editing memory_](https://github.com/letta-ai/letta)
* [**Python**: _mem0: a memory layer for AI agents_](https://github.com/mem0ai/mem0)

### MCP SDKs

* [**Python**: _MCP Python SDK_](https://github.com/modelcontextprotocol/python-sdk)
* [**TypeScript**: _MCP TypeScript SDK_](https://github.com/modelcontextprotocol/typescript-sdk)

### Evaluation frameworks

* [**Python**: _Inspect: the UK AI Security Institute's eval framework_](https://github.com/UKGovernmentBEIS/inspect_ai)
* [**Python**: _lm-evaluation-harness_](https://github.com/EleutherAI/lm-evaluation-harness)
* [**Python**: _OpenAI Evals_](https://github.com/openai/evals)
* [**TypeScript**: _promptfoo: test and red-team LLM apps_](https://github.com/promptfoo/promptfoo)

### Framework courses

* [**Python**: _Hugging Face LLM Course: the transformers, datasets and tokenizers libraries_](https://huggingface.co/learn/llm-course)
* [**Python**: _Hugging Face Agents Course_](https://huggingface.co/learn/agents-course)
* [**Python**: _AI Agents for Beginners (Microsoft)_](https://github.com/microsoft/ai-agents-for-beginners)
* [**Python**: _GenAI Agents: tutorials from simple to advanced_](https://github.com/NirDiamant/GenAI_Agents)
* [**Python**: _Anthropic Courses: prompt engineering, tool use, real-world prompting (archived)_](https://github.com/anthropics/courses)
* [**Python**: _Claude Cookbooks: runnable recipes for RAG, tool use and agents_](https://github.com/anthropics/claude-cookbooks)

---

## Contributing

Found a great tutorial? Spotted a dead link? Contributions are very welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; the bar is simple: **it must be free, and it must teach you to build the thing, not just use it.**

- Suggest a resource: [open an issue](https://github.com/Shashwat-19/build-your-own-ai/issues/new/choose) or send a PR
- Report a broken link: [issues](https://github.com/Shashwat-19/build-your-own-ai/issues/new/choose)
- Everyone is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md)

## Acknowledgements

Inspired by [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x). All credit for the tutorials goes to their authors.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this list. The linked resources keep their own licences.
