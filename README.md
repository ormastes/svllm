<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# svllm

A vLLM-style LLM serving engine for Simple and SimpleOS.

Part of the [Simple](https://github.com/ormastes/simple) ecosystem; see also [simply](https://github.com/ormastes/simply).

This repository holds the service binary, deployment notes and integration tests. The reusable library code lives in the main `simple` repo under `src/lib/gc_async_mut/svllm/`.

## Status

Stub. `src/bin/svllm.spl` prints help and exits; the serving pipeline (KV cache, scheduler, batcher, OpenAI-compatible API) is not implemented yet. See `doc/STATUS.md`.

## Quick start

```sh
simple run src/bin/svllm.spl
```

## Layout

```
src/bin/svllm.spl   # service entry point
doc/STATUS.md       # project status
```

## License

MIT, see [LICENSE](LICENSE).
