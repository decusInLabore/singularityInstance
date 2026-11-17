# Pull the image from Docker Hub

The validated image built from [`definition_files/r450.python310.ubuntu.22.04.v3.def`](definition_files/r450.python310.ubuntu.22.04.v3.def) is on Docker Hub as
[`boeings/r450.python310.ubuntu.22.04`](https://hub.docker.com/r/boeings/r450.python310.ubuntu.22.04). Pulling it skips the 1–2 h build.

| Tag | Content | Digest |
|---|---|---|
| `2026.11`, `latest` | `r450.python310.ubuntu.22.04.v3.sif` (SHA-256 `a1cf25cbd0069c07bd4aebce2f32d6489f2fe1e627370ef04d76a70a0e01b9b0`) unchanged, packed as one OCI layer, linux/amd64, 4.7 GB | `sha256:224110de13b8c71294e0c37d544dd55e982d7187ce8a953ad952a9fdb59b1b2c` |

```bash
# Apptainer (Singularity 3.x: replace `apptainer` by `singularity`)
apptainer pull r450.python310.ubuntu.22.04_2026.11.sif docker://boeings/r450.python310.ubuntu.22.04:2026.11
apptainer exec r450.python310.ubuntu.22.04_2026.11.sif R --version

# Docker
docker pull boeings/r450.python310.ubuntu.22.04:2026.11
docker run --rm -it -v "$PWD":/work -w /work boeings/r450.python310.ubuntu.22.04:2026.11
```

To pin the exact image, pull by digest: `docker://boeings/r450.python310.ubuntu.22.04@sha256:224110de13b8c71294e0c37d544dd55e982d7187ce8a953ad952a9fdb59b1b2c`.

## Differences from the `.sif` built from the definition file

- `apptainer run` on the pulled image starts `bash`. Use the commands directly:

  | built `.sif` | pulled from Docker Hub |
  |---|---|
  | `apptainer run <sif> jupyter` | `apptainer exec <sif> jupyter lab --ip=0.0.0.0 --port=8888 --no-browser` |
  | `apptainer run <sif> science` | `apptainer exec <sif> claude-science serve --no-browser` |
  | `apptainer run <sif>` | `apptainer exec <sif> code-server --bind-addr 0.0.0.0:8080 --auth password` |

- Everything else (venv/renv setup, `singularity shell`, the Jupyter and Claude Science sessions in [README.md](README.md)) works the same with the pulled `.sif`: set `SIF=/path/to/r450.python310.ubuntu.22.04_2026.11.sif`.
- `python3` is conda's Python; rpy2 and Jupyter are installed for `python3.10`.

Image contents and versions: see the [Docker Hub page](https://hub.docker.com/r/boeings/r450.python310.ubuntu.22.04).
