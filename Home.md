# ggtts

## Goal

ggtts is a text-to-speech engine, written in Rust on ggml, that turns text into speech with neural codec language models. It is the rendering engine for the Cantonese text-to-speech lab, a project building Cantonese speech synthesis on Qwen3-TTS models trained on public-domain (CC-0) Common Voice data. It is built to be reproducible, measurable, and trustworthy enough to build on.

The goal is a TTS engine you can use for real work and verify as you go:

- **Reproducible.** A render can be reproduced from its command line and its manifest. Seeds are deterministic. The same text, model, and seed give the same audio on the same platform.
- **Measurable.** Every render can be instrumented. A trace records the event stream. Instruments measure the finished audio: pitch, loudness, pauses, ASR error. `ggtts-measure` runs the same instruments on audio you already have. Nothing about a render is a matter of impression alone.
- **Verified.** Parity is tested, not assumed. Codec tokens must match the reference runtime exactly. Decoder audio must match or fall within a stated tolerance. A planted change in the pipeline must turn the test suite red.
- **Long-form.** A story is chunked, rendered, judged, trimmed, joined, and levelled into a single FLAC with a provenance manifest. This is the ebook and audiobook path.

## Dogfooding

We use ggtts for our own work, and that use drives its development. Three uses matter most:

- **Experiments.** We render experimental models and checkpoints through ggtts, including models that are not yet released. The reason is the instrument layers baked into the architecture: the measurement hooks built into the rendering pipeline. An experiment can observe a render and codify what it observed, and it can build and hook its own instruments in the same standardized way as the shipped ones. A given model file always wins over the defaults, so an experiment can be rendered without changing the engine.

- **Listen tests.** We render the audio for blind listening tests through ggtts. Deterministic seeds mean a listening test can be reproduced, and instruments mean a render can be measured alongside being heard. The codified output carries the metadata a test needs, which model, which seed, which text, and what the instruments measured, so the test can be analyzed upstream while the listener hears only the audio and stays blind.

- **Ebook and audiobook output.** This is the general use case, and it comes last. A whole book rendered for a general audience is the test of whether the experiments and the development transfer to general use. A change that works in an experiment and passes a listen test has only been proven in the lab. If it cannot carry a full book cleanly, it has not transferred.

When a real use finds a gap, it becomes work in ggtts. The speaker selection flag came from a lab issue where the default speaker could not render the current model. The instruments came from needing to measure renders rather than only hear them. The parity tests came from needing to trust that a render is what the model actually produced.

## How it works

```mermaid
flowchart LR
    A[Text or story] --> B[Chunk and seed]
    B --> C[Qwen3-TTS or Kitten engine]
    C --> D[Codec tokens]
    D --> E[Audio decoder]
    E --> F[Judge, trim, join]
    F --> G[Level, FLAC, manifest]
    G --> H[Experiments]
    G --> I[Listen tests]
    G --> J[Ebook and audiobook]
    C -.-> K[Trace and instruments]
    D -.-> L[Parity check]
    H --> M[Dogfood feedback]
    I --> M
    J --> M
    M --> C
```

Text goes in, is split into chunks with deterministic seeds, and each chunk is rendered by the engine for the model family. The codec tokens are decoded to audio, the chunks are judged, trimmed, and joined, and the result is levelled and written as FLAC with a manifest that records the models, the seeds, and the protocol. Instruments and parity checks run alongside, and the finished audio goes to the three dogfood uses. What those uses find feeds back into the engine.

## Workstreams

The work falls into a few threads, drawn from the issues closed and planned:

- **Parity.** Codec tokens exact, decoder audio within tolerance, across CPU and CUDA, and across model layouts. The ternary model differs between CPU and CUDA by design, and that difference is measured and recorded.
- **Instruments.** More ways to measure a render: pitch, loudness, pauses, ASR error, and new instruments as the lab needs them. `ggtts-measure` makes the same measurements available on existing audio.
- **Long-form rendering.** The story pipeline, chunking, judging, trimming, and levelling, so a book renders cleanly end to end.
- **Model families.** Qwen3-TTS first (Alibaba's open speech model), Kitten-TTS 2 alongside it (a small open speech model), each as its own engine behind the same interface. A new family is a new engine crate, not a change to the core.
- **Bindings and embedding.** The C library, and the Kotlin and Python bindings, so other programs can render without running the command line tool.
- **Distribution.** Default model files are downloaded once, verified by pinned hash, and cached. The release archives are smoked before they publish.