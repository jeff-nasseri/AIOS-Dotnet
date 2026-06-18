# AIOS Dotnet

A .NET SDK for [AIOS](https://github.com/agiresearch/AIOS), the AI Agent Operating System.

The goal of this repository is to bring AIOS to the .NET ecosystem: a clean, idiomatic SDK that lets you build agents in C# (and the other .NET languages) and have them communicate with the AIOS kernel.

## What is AIOS?

AIOS is an operating system for AI agents. It sits an "LLM kernel" underneath your agents and manages the shared concerns for you, including scheduling agent calls, routing LLM requests across providers, memory, storage, and tool access. Today the official SDK ([Cerebrum](https://github.com/agiresearch/Cerebrum)) is written in Python. This repository is meant to be its .NET counterpart.

Docs: https://docs.aios.foundation

## What this SDK is for

- **Build agents in .NET.** Write your agent logic in C#/F# and run it on top of the AIOS kernel.
- **Talk to the kernel.** Communicate with a running AIOS kernel over its HTTP API: submit agents, make LLM / memory / storage / tool syscalls, and read back results.
- **Stay idiomatic.** Async/await throughout, friendly to dependency injection, and strongly typed request/response models.

## Status

Early work in progress. The API surface is still being designed, so things will move around. Ideas and feedback are welcome.

## Roadmap (initial sketch)

- [ ] HTTP client for the AIOS kernel API
- [ ] Typed models for LLM / memory / storage / tool syscalls
- [ ] Agent base classes plus a small "hello agent" sample
- [ ] Configuration and authentication helpers
- [ ] NuGet packaging

## Getting started

There is nothing to install yet. Once the first packages land they will be published on NuGet and documented here.

To stand up the kernel this SDK targets, follow the AIOS quickstart:
https://docs.aios.foundation/aios-docs/getting-started/quickstart

## License

TBD.
