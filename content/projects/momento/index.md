---
title: "Momento: A Real-Time Streaming RAG System for Human Memory Prosthesis"
date: 2025-12-01
draft: false
description: "Technical overview of an open-source RAG system for human memory prosthesis utilizing streaming STT, quantized LLMs, and vector search."
summary: "A real-time speech-to-text memory assistant leveraging streaming STT, vector databases, and edge-optimized LLMs for semantic search."
weight: 10

tags:
  - "NLP"
  - "RAG"
  - "Edge AI"
  - "Streaming STT"
  - "Model Quantization"
  - "Vector Search"
technologies:
  - "Python"
  - "FastAPI"
  - "React"
  - "Next.js"
  - "Qdrant"
  - "Llama.cpp"
  - "Protocol Buffers"
  - "Whisper"
  - "uv"
---

{{< taxonomylist name="technologies" >}}

{{< lead >}}
An intelligent, external memory prosthesis system that records, transcribes, and semantically structures real-time audio conversations or text into a queryable vector space for semantic retrieval.
{{< /lead >}}

## Overview

Momento solves the cognitive load of information retention in high-density environments by continuously operating in the background to capture and synthesize speech. By fusing streaming Speech-to-Text (STT) with a robust Retrieval-Augmented Generation (RAG) backend, it empowers users to naturally query their personal history. This transforms fleeting conversations into instantly accessible, semantic memories without requiring active context-switching.

<div class="flex flex-row flex-wrap items-center gap-2">
  <span>
  {{< button href="https://github.com/Memory-Experience/momento/" target="_blank" >}}
    {{< icon "github" >}} View on GitHub
  {{< /button >}}
  </span>

  <span>
  {{< button href="https://memory-experience.github.io/momento/" target="_blank" >}}
    {{< icon "file-lines" >}} View Project Documentation
  {{< /button >}}
  </span>
</div>

## Key Features

- **Local-First Architecture:** The project uses a local-first design, ensuring all audio processing, transcription, and LLM inference can be run on the user's device, preserving privacy and minimizing latency. The default setup requires less than 3GB of RAM and can run on consumer-grade CPUs, while users can easily extend it to use larger models, cloud integrations, or GPU acceleration based on their hardware capabilities, preferences and needs.
- **Real-Time Streaming Transcription:** Delivers continuous, low-latency (~2s) STT over bi-directional WebSockets, significantly reducing time-to-first-token compared to traditional batch processing approaches.
- **Precision RAG Pipeline:** Leverages persistent vector search paired with SpaCy-backed semantic sentence chunking to maximize retrieval relevance and prevent context fragmentation.
- **Dynamic Context Injection:** Utilizes cosine similarity thresholds to dynamically filter and inject high-confidence context, streaming generated answers token-by-token for immediate user feedback.

## Technical Design & Architecture

The system is designed as a distributed, high-throughput monorepo prioritizing zero-blocking I/O. Audio is captured via the frontend and streamed over persistent WebSockets, governed by compiled Protocol Buffers to ensure strict cross-language type safety. The backend bypasses traditional batching by leveraging an attention-aligned simul-streaming approach to transcribe speech on the fly.

Transcribed text is continuously processed by an NLP pipeline that detects natural sentence boundaries, avoiding the context shearing caused by naive character-based splitting. These semantic chunks are vectorized using dense embeddings and asynchronously upserted into a persistent vector database for fast similarity search.

During querying, an approximate nearest neighbor search retrieves relevant nodes, which are filtered through a strict confidence threshold. The refined context is fed into a locally hosted, quantized LLM that autoregressively streams the synthesized answer directly to the client, guaranteeing immediate feedback.

## Lessons Learned & Future Roadmap

A major engineering hurdle was mitigating hallucination loops caused by running ASR on extremely short, context-poor audio segments. Transitioning from standard batch processing to an online, sliding-window architecture with explicit end-of-word detection stabilized the transcription stream and eliminated trailing syllable generation. Moving forward, the roadmap prioritizes integrating Graph-RAG to semantically map entity relationships across disjointed conversations, as well as investigating speculative decoding to further compress inference latency at the edge.
