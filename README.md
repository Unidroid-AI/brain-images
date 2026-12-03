<div align="center">

<a href="https://unidroid.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Unidroid-AI/.github/main/profile/assets/logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Unidroid-AI/.github/main/profile/assets/logo-horizontal-light.svg">
    <img alt="Unidroid" src="https://raw.githubusercontent.com/Unidroid-AI/.github/main/profile/assets/logo-horizontal-light.svg" width="320">
  </picture>
</a>

### brain-images: one Docker image per model family

Each image runs a submission through `brain-comm`.

![License](https://img.shields.io/badge/license-BSD--3--Clause-blue)

[**Website**](https://unidroid.ai) &nbsp;|&nbsp; [**Challenges**](https://unidroid.ai/challenges) &nbsp;|&nbsp; [**Docs**](https://unidroid.ai/docs) &nbsp;|&nbsp; [**Discord**](https://discord.gg/t9bffmszS4) &nbsp;|&nbsp; [**X**](https://x.com/UnidroidAI)

</div>

---

```
model family ──brain image──  /submission
             brain-comm
```

## Families

| Folder | Model |
|---|---|
| `gr00t-n17-v0/` | GR00T N1.7 |
| `pi0.5-v0/` | pi0.5 |
| `flux3-action-v0/` | FLUX 3 Action |

A folder names the runtime and its version. An incompatible runtime is a new folder (such as `gr00t-n17-v1`), not a new
repository. Challenges pull images by digest.

## brain-comm

All families install the commit that `brain-comm.lock` resolves to (`scripts/resolve_brain_comm.sh`, which also reads
`PROTOCOL_VERSION`). The Dockerfile installs exactly that commit, fails if the protocol differs, and labels the image:

| Label | Value |
|---|---|
| `ai.unidroid.brain-comm.commit` | brain-comm commit installed in the image |
| `ai.unidroid.brain-comm.protocol` | `PROTOCOL_VERSION` at that commit |

A challenge pins no brain-comm: its brain image is the server, its sandbox image is the client, and their protocol
labels must be equal. A release that keeps `PROTOCOL_VERSION` needs no rebuild. A new one means rebuilding every
family, registering each digest as a new brain in Admin, and publishing a new sandbox.

## Build

Requires BuildKit (default since Docker 23). Build through the family's script, which adds the brain-comm commit and
protocol, checks the image against its label and pushes it.

Each image has two stages: a builder with compilers and git, and a CUDA runtime that receives only the environment.
Mount `-v brain-cache:/cache` so a restarted brain doesn't recompile its JIT caches.

## Publish

All families share one public GHCR package, `ghcr.io/unidroid-ai/brain`, with one tag per folder (`brain:gr00t-n17-v0`).
Tags are labels; the platform and validators use the digest (`ghcr.io/unidroid-ai/brain@sha256:...`).

Run the **publish** workflow (Actions, pick the folder; the digest is in the job summary), or push by hand:

```bash
echo "$GHCR_TOKEN" | docker login ghcr.io -u <user> --password-stdin   # token with write:packages
bash gr00t-n17-v0/build_and_push.sh
```

After the first push, set the package to **public** (GitHub, Packages, brain, Package settings); otherwise validators
get 401. Then paste the digest into Admin, Brains.

## Adding a family

A new family, or an incompatible runtime, is ready for a challenge when:

1. **Folder.** `<family>-v<N>/` with a two-stage `Dockerfile`, a `build_and_push.sh` that prints `repo@sha256:...`, and a README covering the base checkpoint and how to seal any reference.
2. **Runtime.** Installs the pinned brain-comm, sets both labels, runs `/submission` through `brain-comm serve`, and downloads nothing at serve time (validators have no network).
3. **Submission check.** `BRAIN_COMM_CHECK=module:function` rejects weights that don't fit the architecture (shapes, dtypes, missing tensors). A committed reference signature must be sealed (see `gr00t-n17-v0`).
4. **Reference submission.** A minimal submission from the base checkpoint passes `brain-comm check` and `smoke` on the built image and scores above zero on one public benchmark with `udcli submission eval`. Keep its HF repo as the example in the Brain tab.
5. **Platform record.** Admin, Brains has the id (folder name), family, model type, image **digest**, base checkpoint and format, action space and dimension, and `max_gpu_mem_gb` measured on the reference.
6. **Allowed files.** `submission_code` stays off unless the family must ship its own code (world models), which then runs in the split sandbox.
7. **Miner notes.** The Brain tab lists the `agent.yaml` settings and required files, and `udcli submission check` passes on the reference repo.
8. **Template.** A `template-<brain>` repo in the Unidroid-AI org, added to `TEMPLATES` in `unidroid-cli/src/unidroid_cli/templates.py` and set as `template_repo` in Admin, Brains.

Add the family to a challenge only after a test-mode challenge (whitelisted accounts) has scored the reference
submission end to end with at least two validators.

## License

[BSD-3-Clause](LICENSE). Copyright (c) 2026 Unidroid.
