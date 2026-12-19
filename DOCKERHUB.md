# Pull the image from Docker Hub

The validated images are on Docker Hub as
[`boeings/r450.python310.ubuntu.22.04`](https://hub.docker.com/r/boeings/r450.python310.ubuntu.22.04) (public).
Pulling one skips the 1–2 h build. On NEMO you don't need to pull: the same images are in
`/flask/apps/containers/all-singularity-images/`.

| Tag | Content | Digest |
|---|---|---|
| `2026.12`, `latest` | `r450.python310.ubuntu.22.04.v4.sif` (SHA-256 `6e8393111fd73977e6624079d7e42ac80154acd9f4df0f0fc7df3b27b9e347e5`), built from [`definition_files/r450.python310.ubuntu.22.04.v4.def`](definition_files/r450.python310.ubuntu.22.04.v4.def): **Claude Code** replaces claude-science; one OCI layer, linux/amd64, 4.7 GB | `sha256:3561cec22318b5e8edbcda687583c14a86bf9040d9df5549a65976aa2c42ef23` |
| `2026.11` | `r450.python310.ubuntu.22.04.v3.sif` (SHA-256 `a1cf25cbd0069c07bd4aebce2f32d6489f2fe1e627370ef04d76a70a0e01b9b0`), built from [`definition_files/r450.python310.ubuntu.22.04.v3.def`](definition_files/r450.python310.ubuntu.22.04.v3.def): claude-science (standalone app retired 16 Dec 2026) | `sha256:224110de13b8c71294e0c37d544dd55e982d7187ce8a953ad952a9fdb59b1b2c` |

```bash
# Apptainer (Singularity 3.x: replace `apptainer` by `singularity`)
apptainer pull r450.python310.ubuntu.22.04_2026.12.sif docker://boeings/r450.python310.ubuntu.22.04:2026.12
apptainer exec r450.python310.ubuntu.22.04_2026.12.sif R --version

# Docker
docker pull boeings/r450.python310.ubuntu.22.04:2026.12
docker run --rm -it -v "$PWD":/work -w /work boeings/r450.python310.ubuntu.22.04:2026.12
```

To pin the exact image, pull by digest, e.g.
`docker://boeings/r450.python310.ubuntu.22.04@sha256:3561cec22318b5e8edbcda687583c14a86bf9040d9df5549a65976aa2c42ef23`.

## Differences from the `.sif` built from the definition file

- `apptainer run` on the pulled image starts `bash`; the runscript actions of the definition
  file don't exist there. Use the commands directly:

  | built `.sif` (e.g. on `/flask`) | pulled from Docker Hub |
  |---|---|
  | `apptainer run <sif> jupyter` | `apptainer exec <sif> jupyter lab --ip=0.0.0.0 --port=8888 --no-browser` |
  | `apptainer run <sif> claude` | `apptainer exec <sif> claude` |
  | `apptainer run <sif> remote-control` | `apptainer exec <sif> claude remote-control` |
  | `apptainer run <sif> claude-update` | `apptainer exec <sif> bash -c 'curl -fsSL https://claude.ai/install.sh \| bash'` |
  | `apptainer run <sif> claude-which` | `apptainer exec <sif> bash -c 'command -v claude; claude --version'` |
  | `apptainer run <sif>` | `apptainer exec <sif> code-server --bind-addr 0.0.0.0:8080 --auth password` |

- Updating Claude: after `claude-update` (or the `curl` line), Claude Code lives in
  `~/.local/bin` in your home folder and updates itself; no new image is needed. In the `/flask`
  image `~/.local/bin` is first on `PATH` automatically. **In a pulled image it is not**
  (`apptainer pull docker://` replaces the image's `/.singularity.d/env/90-environment.sh` with an
  empty file), so run once per shell:

  ```bash
  export PATH=$HOME/.local/bin:$PATH
  ```

- If `jupyter kernelspec list` fails with `ModuleNotFoundError` in the `/flask` image, an old
  `pip install --user` copy in `~/.local/bin` shadows the image's Jupyter (same in v3). Remove the
  stale `~/.local/bin/jupyter*` scripts or call `python3.10 -m jupyter ...`.
- Everything else (venv/renv setup, `singularity shell`, Jupyter and Claude sessions in
  [README.md](README.md)) works the same with the pulled `.sif`: set `SIF=/path/to/<pulled>.sif`.
- `python3` is conda's Python; rpy2 and Jupyter are installed for `python3.10`.
