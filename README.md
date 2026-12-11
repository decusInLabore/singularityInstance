# R + Python Singularity Container

Run R and Python side by side for data analysis using a pre-built Singularity/Apptainer image
on the Crick NEMO HPC, with **Claude Code** in the terminal and, for larger projects, **Jupyter
Notebook** served to your local browser.

**Start here:** [Part 1](#1-quick-start-claude-code-on-a-permanent-node-eg-babs003) if you can log in to a
permanent node such as babs003; [Part 2](#2-claude-code-via-a-login-node-and-an-interactive-compute-node)
otherwise. [Part 3](#3-using-claude-guides-for-coding-computational-biology-and-reasoning) links
the guides; [Part 4](#4-full-analysis-projects-jupyter-and-claude-on-nemo) is the full Jupyter + Claude setup.

> **Claude Science has moved into Claude.** The standalone `claude-science` app is retired
> (it stops working on 16 Dec 2026; 8 Jan 2027 for Enterprise). Claude Science now runs in
> Claude on the web at [claude.ai/science](https://claude.ai/science), and your compute node
> joins it as *remote compute* over outbound HTTPS. The **v4** image
> (`definition_files/r450.python310.ubuntu.22.04.v4.def`) replaces `claude-science` with
> **Claude Code** (`claude`). Everything else in the image is identical to v3. The v3 workflow
> is kept in [Legacy: claude-science on the v3 image](#legacy-claude-science-on-the-v3-image).

The image ships R 4.5.0 and Python 3.10 on Ubuntu 22.04. Packages are *not* baked in: Python
packages live in a `venv` and R packages in an `renv` library, both on shared storage, so they
can change without rebuilding the image.

> Singularity was renamed Apptainer. On NEMO the command is `singularity`; `apptainer` is a
> drop-in equivalent elsewhere.

## Contents

- [1. Quick start: Claude Code on a permanent node (e.g. babs003)](#1-quick-start-claude-code-on-a-permanent-node-eg-babs003)
- [2. Claude Code via a login node and an interactive compute node](#2-claude-code-via-a-login-node-and-an-interactive-compute-node)
- [3. Using Claude: guides for coding, computational biology and reasoning](#3-using-claude-guides-for-coding-computational-biology-and-reasoning)
- [4. Full analysis projects: Jupyter and Claude on NEMO](#4-full-analysis-projects-jupyter-and-claude-on-nemo)
  - [4.0 Quick reference](#40-quick-reference) · [4.1 One-time setup](#41-one-time-setup) · [4.2 Start a session](#42-start-a-session-on-nemo) · [4.3 Jupyter](#43-start-jupyter-notebook-port-8888) · [4.4 Claude](#44-start-claude-no-port-needed) · [4.5 Shut down](#45-shut-down-cleanly)
- [Using the container outside NEMO](#using-the-container-outside-nemo)
- [Troubleshooting](#troubleshooting)
- [Legacy: claude-science on the v3 image](#legacy-claude-science-on-the-v3-image)
- [Appendix A: Building a new container](#appendix-a-building-a-new-container)
- [Links](#links)

---

## 1. Quick start: Claude Code on a permanent node (e.g. babs003)

If you can log in to a permanent group server such as `babs003.nemo.thecrick.org`, this is all
you need to use **Claude Code** (`claude`) in the terminal, inside the container, next to your
data. No Jupyter, venv or R cache setup is required.

### 1.1 One-time setup

```bash
ssh <username>@babs003.nemo.thecrick.org
ml Singularity/3.6.4
SIF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif

# 1. Keep Claude's files out of your small home quota (use your own folder on /nemo)
CLAUDE_DATA=/nemo/stp/babs/working/boeings/claude/claude-data
for d in .claude .local/share/claude; do
    mkdir -p "$CLAUDE_DATA/$d" "$(dirname ~/$d)"
    if [ -d ~/$d ] && [ ! -L ~/$d ]; then cp -a ~/$d/. "$CLAUDE_DATA/$d"/ && rm -rf ~/$d; fi
    [ -L ~/$d ] || ln -s "$CLAUDE_DATA/$d" ~/$d
done

# 2. Install your own, self-updating copy of Claude Code (~/.local/bin/claude)
singularity run --bind /nemo:/nemo,/camp:/camp $SIF claude-update

# 3. Sign in once
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask $SIF
claude          # choose to sign in with your Claude (claude.ai) account, open the printed
                # URL in your local browser, approve, paste the code back; then /exit
exit
```

### 1.2 Every time

```bash
ssh <username>@babs003.nemo.thecrick.org
ml Singularity/3.6.4
SIF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif
cd /nemo/<path-to-your-project>
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask $SIF
claude
```

### 1.3 Your first minutes with Claude Code

| What | How |
|---|---|
| Ask for something | Type in plain language, e.g. *"Summarise what the R scripts in ./scripts do"* |
| Give Claude project notes it remembers | `/init` writes a `CLAUDE.md`; edit it with your conventions |
| Continue the last conversation | start with `claude -c` |
| One question, no interactive session | `claude -p "..."` |
| Stop Claude mid-step | `Esc` |
| Help, leave | `/help`, `/exit` |

Claude asks before it edits files or runs commands; read what it proposes before you approve.
babs003 is shared with your group: for heavy analyses use an interactive or batch job
([Part 2](#2-claude-code-via-a-login-node-and-an-interactive-compute-node)). Guides for getting
more out of Claude are in [Part 3](#3-using-claude-guides-for-coding-computational-biology-and-reasoning).

> Inside the container use `command -v claude`, not `which` (see [Troubleshooting](#troubleshooting)).

---

## 2. Claude Code via a login node and an interactive compute node

Without a permanent node, request an interactive compute node through Slurm and run Claude there.

> ⚠️ **Never run Claude (or the container, or any analysis) on the login node.** Login nodes are
> shared by everyone and are only for logging in and submitting jobs. Claude runs commands and can
> start heavy processes; on a login node that slows the cluster for all users and breaks the HPC
> usage rules. Always check with `hostname` that you are on a compute node first.

### 2.1 One-time setup

Do [1.1](#11-one-time-setup) once, but run it on an interactive compute node (after the `srun`
line in 2.2), not on the login node.

### 2.2 Start a session

```bash
ssh <username>@login007.nemo.thecrick.org     # login node: only for the next two commands
screen                                          # keeps the session alive if your connection drops

srun --ntasks=1 --cpus-per-task=8 --mem=64G --time=08:00:00 --partition=nint --pty bash
hostname                                        # must show a compute node (e.g. cn012), NOT login007

ml Singularity/3.6.4
SIF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif
cd /nemo/<path-to-your-project>
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask $SIF   # add --nv on a GPU node
claude
```

- **Leave and come back:** `Ctrl-a` `d` detaches screen; later `ssh` to the *same* login node
  (`login007`) and run `screen -d -r`.
- **The session ends with the job** (here after 8 h; `nint` allows up to 12 h). Restart with
  `claude -c` in a new job to continue the conversation.
- **Finish:** `/exit` (Claude), `exit` (container), `exit` (releases the compute node).

---

## 3. Using Claude: guides for coding, computational biology and reasoning

### 3.1 Coding and scripting

- [Claude Code quickstart](https://code.claude.com/docs/en/quickstart): first session, first change.
- [Common workflows](https://code.claude.com/docs/en/common-workflows): understand a codebase, fix bugs, refactor, write tests.
- [Best practices](https://code.claude.com/docs/en/best-practices): tell Claude what it can't see, give it a check to run.
- [Memory and CLAUDE.md](https://code.claude.com/docs/en/memory): store project conventions (paths, R/Python versions, plotting style) so Claude follows them every time.

### 3.2 Computational biology analyses

- Tell Claude where the data are, which language to use, and where to write scripts and results;
  everything runs with the container's R 4.5.0 and Python 3.10. For projects with their own
  `venv`/`renv` packages, start Claude after activating them ([Part 4](#4-full-analysis-projects-jupyter-and-claude-on-nemo)).
- Ask Claude to save each step as a script or notebook in the project, and to show the code
  behind every number, so analyses stay reproducible and reviewable.
- [Life sciences plugins for Claude Code](https://github.com/anthropics/life-sciences): skills for
  research workflows; add them inside Claude Code with `/plugin marketplace add anthropics/life-sciences`
  ([how plugins work](https://code.claude.com/docs/en/plugins/install)).
- [Claude Science in Claude](https://claude.com/docs/claude-science-in-claude/overview) and its
  [getting started guide](https://claude.com/docs/claude-science-in-claude/get-started): the
  browser workbench with scientific databases, literature review and reproducible figures
  (see 3.4 for using it with this container).

### 3.3 Biological and medical reasoning

- [Prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview):
  give context, state the question precisely, ask for step-by-step reasoning and for sources.
- [Anthropic Academy](https://anthropic.skilljar.com): free courses on working with Claude.
- Treat answers as a research aid: ask Claude for references and check them against the primary
  literature. Claude can be wrong, including about citations.
- No patient-identifiable or other restricted data in sessions unless your data-protection
  approval covers it; Claude is not for clinical decisions.

### 3.4 Browser access (Claude Science, Remote Control) needs manager approval

The browser workflow that worked so well with `claude-science serve` now depends on approval.
Both browser routes, **Claude Science in Claude** using this container as compute
([4.4.1](#441-claude-science-in-claude-browser-running-on-the-container)) and **Claude Code in
the browser** via `claude remote-control` ([4.4.3](#443-claude-code-in-the-browser-remote-control-running-in-the-container)),
must be activated for each user: your manager approves it, and the Claude organisation admin
switches Remote Control (and Remote compute) on. Until then `claude remote-control` stops with
*"Remote Control is disabled by your organization's policy"*; the terminal routes in Parts 1 and 2
work without approval.

A briefing for managers (what changes, data handling, safeguards, pilot checklist):
[docs/Claude_RemoteControl_HPC_briefing.md](docs/Claude_RemoteControl_HPC_briefing.md)
([PDF](docs/Claude_RemoteControl_HPC_briefing.pdf)). An **Open OnDemand** setup is also being
trialled, which would give browser access to Claude on the cluster without Remote Control.

---

## 4. Full analysis projects: Jupyter and Claude on NEMO

The detailed route for larger projects: Python `venv` and R `renv` caches, Jupyter Notebook on
port 8888 and Claude next to it. For Claude alone, Parts [1](#1-quick-start-claude-code-on-a-permanent-node-eg-babs003)
and [2](#2-claude-code-via-a-login-node-and-an-interactive-compute-node) are enough.

### 4.0 Quick reference


Jupyter needs a port forward; Claude does not — the container connects *out* to Claude over
HTTPS, and you use Claude in your normal browser tab at claude.ai.

| # | Where | Command |
|---|---|---|
| 1 | laptop | `ssh -L 8888:localhost:8888 <user>@login007.nemo.thecrick.org` |
| 2 | login node | `screen`, then `Ctrl-a` `c` for a new window |
| 3 | login node (window 1) | `srun ... --pty bash`, then `squeue -u <user>` to read `<node_id>` |
| 4 | login node (window 2) | `ssh -i ~/.ssh/id_rsa -L 8888:localhost:8888 <user>@<node_id>` |
| 4b | login node (window 3) | `ssh -i ~/.ssh/id_rsa <user>@<node_id>` (no `-L` needed) |
| 5 | compute node (both) | `ml Singularity/3.6.4` → `singularity shell ...` → `source ../envs/demo_venv_310/bin/activate` → `export RENV_PATHS_*` |
| 6 | container (window 2) | `jupyter notebook --no-browser --port=8888 --ip=127.0.0.1` |
| 7 | container (window 3) | **Claude Science:** paste the *Add compute* command from claude.ai/science ([4.4.1](#441-claude-science-in-claude-browser-running-on-the-container)) · **Claude Code CLI:** `claude` ([4.4.2](#442-claude-code-in-the-terminal-cli-running-in-the-container)) · **Claude Code in the browser:** `claude remote-control` ([4.4.3](#443-claude-code-in-the-browser-remote-control-running-in-the-container)) |

Then in your **local** browser: the tokenised `http://127.0.0.1:8888/...` URL Jupyter prints,
and [claude.ai/science](https://claude.ai/science) (or [claude.ai/code](https://claude.ai/code))
for Claude.

#### Paths used in this guide

Substitute your own where they differ:

```bash
# Institute image (no download needed)
# v4 = Claude Code (current)
SIF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif
# v3 = legacy claude-science image
# SIF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v3.sif

# Your project root, laid out as in step 4.1.1
PROJECT=/nemo/lab/rouhanif/home/users/boeings/projects/demo

# Python venv, created inside the container (step 4.1.4)
VENV=$PROJECT/envs/demo_venv_310
```

All relative paths below (`../envs/...`) assume you are in **`$PROJECT/scripts`**.

---

### 4.1 One-time setup

Do this once per project. If someone has already set the project up, skip to
[step 4.2](#42-start-a-session-on-nemo).

#### 4.1.1 Folder structure

```
demo/
├── scripts/
├── envs/
├── workdir/
└── data/
```

#### 4.1.2 Get the container image

**Option A — use the institute path (recommended, no download):**

```
/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif   # current, Claude Code
/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v3.sif   # previous, claude-science
```

**Option B — pull from DockerHub:**

```bash
cd envs
ml Singularity/3.6.4
singularity pull docker://boeings/r450.python310.ubuntu.22.04:2026.12
```

This writes `../envs/r450.python310.ubuntu.22.04_2026.12.sif` — use that path wherever `$SIF`
appears below.

#### 4.1.3 Clone the scripts

```bash
cd ../scripts
git clone git@github.com:decusInLabore/singularityInstance.git
```

#### 4.1.4 Create the Python venv

Create it **from inside the container**, so it links against the container's Python 3.10:

```bash
ml Singularity/3.6.4
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask \
  /flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif

cd $PROJECT/scripts
python3.10 -m venv ../envs/demo_venv_310
source ../envs/demo_venv_310/bin/activate

pip install jupyter notebook jupyterlab
# or restore a known-good set:
pip install -r venv.lock
```

#### 4.1.5 Move Claude's data off your home quota

Claude Code keeps its settings, sign-in and session history in `~/.claude`, and its installed
versions in `~/.local/share/claude` (about 280 MB per version; the installer keeps up to three).
Both live in your **host** home, because Apptainer bind-mounts it. Point them at large
storage on `/nemo` **before** the first run:

```bash
for d in .claude .local/share/claude; do
    target=/nemo/stp/babs/working/boeings/claude/claude-data/$d
    mkdir -p "$target" "$(dirname ~/$d)"
    # If it already exists with data in it, move it over first
    if [ -d ~/$d ] && [ ! -L ~/$d ]; then
        cp -a ~/$d/. "$target"/ && rm -rf ~/$d
    fi
    [ -L ~/$d ] || ln -s "$target" ~/$d
done
```

> Keep any existing `~/.claude-science` folder. It holds your old Claude Science app work,
> which you can bring into Claude at [claude.ai/move-claude-science](https://claude.ai/move-claude-science).

#### 4.1.6 Install the R kernel for Jupyter

Once per new project, from an R session inside the container:

```r
renv::install('IRkernel')
renv::snapshot()
```

---

### 4.2 Start a session on NEMO

Steps 4.2.1–4.2.3 are done once per session. Step 4.2.4 is the environment block you will run in
**each** of the two windows that serve Jupyter and Claude.

#### 4.2.1 Sign in to a login node

From your laptop or desktop, forwarding the Jupyter port (Claude needs no port):

```bash
ssh -L 8888:localhost:8888 boeings@login007.nemo.thecrick.org
```

or, if your group has dedicated nodes:

```bash
ssh -L 8888:localhost:8888 boeings@babs003.nemo.thecrick.org
```

> Connect to a **specific, numbered** login node (`login007`, not the round-robin alias), so
> that your later hops and tunnels all start from the same host.

#### 4.2.2 Start a screen session

```bash
screen
```

| Action | Keys / command |
|---|---|
| New screen window | `Ctrl-a` then `c` |
| Switch between windows | `Ctrl-a` then `"` |
| Detach from session | `Ctrl-a` then `d` |
| Reconnect later | `screen -d -r` |

You will use three windows: **window 1** holds the interactive job, **window 2** serves Jupyter
on 8888, **window 3** runs Claude.

#### 4.2.3 Claim an interactive compute node (window 1)

**CPU:**

```bash
srun --ntasks=1 --cpus-per-task=8 --partition=nint --time=08:00:00 --mem=256G --pty bash
```

**GPU** — only when your analysis actually needs one:

```bash
srun --job-name=G1 --ntasks=1 --time=16:00:00 --partition=vis --nodes=1 --gres=gpu:1 --pty --mem=200G bash
```

Wait for the node to start, then read its ID from the `NODELIST` column:

```bash
squeue -u <your_username>
```

That value is your `<node_id>` (e.g. `gl410`). **Leave window 1 open** — closing it releases
the allocation and kills both servers.

#### 4.2.4 Tunnel in and enter the container

Do this in **window 2** (port 8888). You will repeat it in window 3, without the port
forward, in [step 4.4](#44-start-claude-no-port-needed).

Open a new screen window with `Ctrl-a` `c`, then hop from the login node to your compute node:

```bash
ssh -i ~/.ssh/id_rsa -L 8888:localhost:8888 <username>@<node_id>
# Crick example:
ssh -i ~/.ssh/id_rsa -L 8888:localhost:8888 boeings@gl410
```

> The **private** key is expected at `~/.ssh/id_rsa` — adjust the `-i` path if yours differs.
> The matching public key must be in `~/.ssh/authorized_keys` on NEMO for this hop to work
> without a password.

Load Singularity and start the container from your scripts directory:

```bash
cd $PROJECT/scripts
ml Singularity/3.6.4
```

**Option A — CPU:**

```bash
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask \
  $SIF
```

**Option B — GPU** (`--nv` exposes the GPU; use only on a GPU allocation):

```bash
singularity shell --nv --bind /nemo:/nemo,/camp:/camp,/flask:/flask \
  $SIF
```

Activate the venv:

```bash
source ../envs/demo_venv_310/bin/activate
```

Point R and Python at the shared package caches:

```bash
export R_LIBS_USER=/nemo/lab/rouhanif/home/users/boeings/R/library/
export RENV_PATHS_LIBRARY=/nemo/stp/babs/working/boeings/package_caches/R/library/
export RENV_PATHS_CACHE=/nemo/stp/babs/working/boeings/package_caches/renv/cache/
export RENV_PATHS_ROOT=/nemo/stp/babs/working/boeings/package_caches/renv/
```

The environment is ready. You can now run `python` or `R` interactively, or continue to
step 3.

---

### 4.3 Start Jupyter Notebook (port 8888)

In window 2, inside the container:

```bash
jupyter notebook --no-browser --port=8888 --ip=127.0.0.1
```

Copy the URL printed in the terminal into your local browser, e.g.

```
http://127.0.0.1:8888/tree?token=6a671b92eac9d09f28971964ba1751147007844d2a688817
```

Open `singularityInstance/example_python_R_notebooks/Seurat_to_anndata_conversion.ipynb` and
**save it under a new name before editing**, so the example stays clean.

---

### 4.4 Start Claude (no port needed)

The v4 image replaces `claude-science serve --no-browser --dangerously-no-sandbox --port 8889`.
Claude needs **no SSH port forward**: the container connects *out* from the compute node over
HTTPS, and you work in your normal browser at claude.ai (or in the terminal).

Every route below starts the same way, in **window 3** of your screen session, with the
interactive job from [step 4.2.3](#423-claim-an-interactive-compute-node-window-1) running in
window 1. Each block is complete and can be copied as is; replace `<username>`/`<node_id>`.

> The v4 image is at `/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif`,
> and on Docker Hub as `boeings/r450.python310.ubuntu.22.04:2026.12` (see [DOCKERHUB.md](DOCKERHUB.md)).

#### 4.4.0 One-time preparation

Do this once per user, after [step 4.1.5](#415-move-claudes-data-off-your-home-quota).

`claude-update` and `claude-which` are **runscript actions**, not commands: use them with
`singularity run $SIF ...` from *outside* the container. Inside a `singularity shell` they give
`command not found`; use the equivalents in the second block instead.

```bash
# From outside the container (login/compute node shell):
ml Singularity/3.6.4
singularity run --bind /nemo:/nemo,/camp:/camp $SIF claude-update   # install updatable copy to ~/.local/bin/claude
singularity run --bind /nemo:/nemo,/camp:/camp $SIF claude-which    # -> Active binary: ~/.local/bin/claude
```

```bash
# The same from inside `singularity shell` (Apptainer> prompt):
curl -fsSL https://claude.ai/install.sh | bash   # = claude-update
hash -r; command -v claude; claude --version     # = claude-which
```

Then sign in once (see [4.4.2](#442-claude-code-in-the-terminal-cli-running-in-the-container)):
`claude` reports *Not logged in · Please run /login* until you do.

#### 4.4.1 Claude Science in Claude (browser), running on the container

> **Needs approval:** this browser route works only after your manager has approved it and the
> Claude organisation admin has switched it on; see [3.4](#34-browser-access-claude-science-remote-control-needs-manager-approval).

```bash
# --- on the login node, in screen window 3 (Ctrl-a c) ---
ssh -i ~/.ssh/id_rsa <username>@<node_id>          # e.g. boeings@gl410 -- no -L needed

# --- on the compute node: start the container ---
cd $PROJECT/scripts
ml Singularity/3.6.4
SIF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask $SIF   # add --nv on a GPU node

# --- inside the container: same environment as Jupyter ---
source ../envs/demo_venv_310/bin/activate
export R_LIBS_USER=/nemo/lab/rouhanif/home/users/boeings/R/library/
export RENV_PATHS_LIBRARY=/nemo/stp/babs/working/boeings/package_caches/R/library/
export RENV_PATHS_CACHE=/nemo/stp/babs/working/boeings/package_caches/renv/cache/
export RENV_PATHS_ROOT=/nemo/stp/babs/working/boeings/package_caches/renv/
cd $PROJECT
command -v claude && claude --version                    # ~/.local/bin/claude once updated, else /usr/local/bin/claude

# --- connect this container to Claude Science ---
# In your LOCAL browser: claude.ai/science -> open a Claude Science chat, send a message,
# select the computer icon at the top (Compute) -> Add compute -> copy the command.
# Paste that command here, inside the container, and run it:
<paste the Add compute command here>
# Sign in with the same Claude account when asked, and answer yes to the questions.
# Leave this window running: Claude's code runs here for as long as it is open.
```

Then, back in the browser:

1. In **Add compute**, pick this machine (named after the compute node) and select **Connect**.
2. When Claude asks in the chat, select **Allow**.
3. Tell Claude where your data is, e.g. *"Plot the counts in /nemo/lab/.../data"*. Claude's
   code now runs in this container, with its R 4.5.0, Python 3.10, your venv and renv paths.

Notes:

- On Team/Enterprise plans an Owner must first turn on Claude Science and **Remote compute**
  for the organization.
- Claude's docs say to run the command on the login node. On NEMO, run it on the compute node,
  inside the container as above, so the work stays inside your allocation. The connection ends
  when the `srun` job ends; detach with `Ctrl-a d` to keep it running while you are away.
- In a new chat, Claude asks to use the machine you used last; select **Allow**. If the machine
  is missing from the list, run the *Add compute* command again in this window.
- The compute node needs outbound HTTPS to `api.anthropic.com`, `platform.claude.com`,
  `claude.ai` and `downloads.claude.ai` (plus `pypi.org`, `files.pythonhosted.org`,
  `conda.anaconda.org`, `github.com`, `*.githubusercontent.com` to install packages). The
  connection sandboxes Claude's code with bubblewrap, which the image provides (0.12).

#### 4.4.2 Claude Code in the terminal (CLI), running in the container

```bash
# --- on the login node, in screen window 3 (Ctrl-a c) ---
ssh -i ~/.ssh/id_rsa <username>@<node_id>          # e.g. boeings@gl410 -- no -L needed

# --- on the compute node: start the container ---
cd $PROJECT/scripts
ml Singularity/3.6.4
SIF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask $SIF   # add --nv on a GPU node

# --- inside the container: same environment as Jupyter ---
source ../envs/demo_venv_310/bin/activate
export R_LIBS_USER=/nemo/lab/rouhanif/home/users/boeings/R/library/
export RENV_PATHS_LIBRARY=/nemo/stp/babs/working/boeings/package_caches/R/library/
export RENV_PATHS_CACHE=/nemo/stp/babs/working/boeings/package_caches/renv/cache/
export RENV_PATHS_ROOT=/nemo/stp/babs/working/boeings/package_caches/renv/
cd $PROJECT
command -v claude && claude --version                    # ~/.local/bin/claude once updated, else /usr/local/bin/claude

# --- first time only: sign in (headless node) ---
claude
#   choose to sign in with your Claude (claude.ai) account; it prints a URL --
#   open it in your LOCAL browser, approve, paste the code back into the terminal.
#   (Or type /login inside Claude Code.) Then /exit.

# --- every time ---
claude                       # interactive Claude Code in $PROJECT
claude -c                    # continue the last conversation in this directory
claude -p "summarise the R scripts in ./scripts"   # one-shot, non-interactive
```

From outside an interactive container shell, the runscript does the same in one line:

```bash
singularity run --bind /nemo:/nemo,/camp:/camp,/flask:/flask $SIF claude
```

> `claude` needs no `--dangerously-no-sandbox`: Claude Code's sandbox is off by default and
> asks you before running commands instead. If you turn the sandbox on with `/sandbox` and it
> fails inside the container, set `enableWeakerNestedSandbox` in its sandbox settings.

#### 4.4.3 Claude Code in the browser (Remote Control), running in the container

> **Needs approval:** this browser route works only after your manager has approved it and the
> Claude organisation admin has switched it on; see [3.4](#34-browser-access-claude-science-remote-control-needs-manager-approval).

Same as 4.4.2, but serve the session to [claude.ai/code](https://claude.ai/code):

```bash
# --- on the login node, in screen window 3 (Ctrl-a c) ---
ssh -i ~/.ssh/id_rsa <username>@<node_id>          # e.g. boeings@gl410 -- no -L needed

# --- on the compute node: start the container ---
cd $PROJECT/scripts
ml Singularity/3.6.4
SIF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v4.sif
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask $SIF   # add --nv on a GPU node

# --- inside the container: same environment as Jupyter ---
source ../envs/demo_venv_310/bin/activate
export R_LIBS_USER=/nemo/lab/rouhanif/home/users/boeings/R/library/
export RENV_PATHS_LIBRARY=/nemo/stp/babs/working/boeings/package_caches/R/library/
export RENV_PATHS_CACHE=/nemo/stp/babs/working/boeings/package_caches/renv/cache/
export RENV_PATHS_ROOT=/nemo/stp/babs/working/boeings/package_caches/renv/
cd $PROJECT
command -v claude && claude --version                    # ~/.local/bin/claude once updated, else /usr/local/bin/claude

claude remote-control        # sign in first as in 4.4.2 if you haven't yet
#   prints a session URL -- open it in your LOCAL browser, or find the
#   session (named after the compute node) at claude.ai/code. Ctrl-C stops it.
```

One-line equivalent: `singularity run --bind /nemo:/nemo,/camp:/camp,/flask:/flask $SIF remote-control`

#### 4.4.4 Updating Claude without rebuilding the image

The image contains a fallback copy at `/usr/local/bin/claude`. The copy in your host home
(`~/.local/bin/claude`, installed in [4.4.0](#440-one-time-preparation)) takes priority and keeps
itself up to date; `claude update` forces an update and `claude-which` shows which copy runs:

```bash
singularity run --bind /nemo:/nemo,/camp:/camp $SIF claude-which   # outside the container
command -v claude; claude --version                                # inside the container
claude update                                                      # inside the container
```

The *Add compute* connection for Claude Science also installs into your home folder; re-run
the command from the Claude UI to pick up a newer version. No image rebuild is needed for
either.

---

### 4.5 Shut down cleanly

1. Save your notebook.
2. Close the browser tabs — leaving them open produces repeated `Connection refused` messages
   in the terminal.
3. `Ctrl-C` in window 2 (Jupyter) and window 3 (Claude).
4. `exit` out of each container shell and each compute-node SSH hop.
5. In window 1, `exit` to release the allocation — or detach with `Ctrl-a` `d` to keep the node
   and come back later with `screen -d -r`.

---

## Using the container outside NEMO

The image is self-contained, so the same workflow runs on any host with Singularity/Apptainer.
Bind whatever directories you need instead of the Crick shares:

```bash
singularity shell --bind <local_dir_1>:/local_dir_1,<local_dir_2>:/local_dir_2 \
  ../envs/r450.python310.ubuntu.22.04_latest.sif
```

> Add `--cleanenv` if you hit environment-variable conflicts with the host.

Venv handling is the same as in [step 4.1.4](#414-create-the-python-venv):

```bash
python3.10 -m venv ../envs/demo_venv_310     # create
source ../envs/demo_venv_310/bin/activate    # activate
pip install <package>                        # install
pip install -r venv.lock                     # or restore from the lock file
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `jupyter: command not found` / won't start | The venv is not active, or Jupyter is missing: `pip install jupyter notebook jupyterlab` |
| Repeated `Connection refused` in the terminal | A browser tab is still attached to a previous Jupyter session — close it. |
| `Address already in use` on 8888/8889 | A previous tunnel or server still holds the port: `lsof -ti:8888 \| xargs kill -9`, then reconnect. Check the same port on your laptop. |
| Browser cannot connect at all | A hop is missing. Each port needs laptop → login node ([4.2.1](#421-sign-in-to-a-login-node)) **and** login node → compute node ([4.2.4](#424-tunnel-in-and-enter-the-container)). |
| `Permission denied (publickey)` on the login → node hop | Public key not in `~/.ssh/authorized_keys` on NEMO, or wrong `-i` path. |
| Node ID unknown, or servers died | `squeue -u <your_username>`. If nothing is listed, the allocation ended — redo [step 4.2.3](#423-claim-an-interactive-compute-node-window-1). |
| No R kernel in Jupyter | Install `IRkernel` as in [step 4.1.6](#416-install-the-r-kernel-for-jupyter). |
| R cannot find packages | The `export R_LIBS_USER` / `RENV_PATHS_*` block was not run in *this* shell. |
| Home quota full, or Claude fails to start | Move `~/.claude` and `~/.local/share/claude` to scratch as in [step 4.1.5](#415-move-claudes-data-off-your-home-quota). |
| `which: Illegal option --` inside the container | NEMO's login shell exports a `which` function written for Rocky Linux's `which`; Ubuntu's in the container rejects its options. Use `command -v <program>` instead, or run `unset -f which` once in the container shell. |
| `claude-update` / `claude-which`: command not found | These are runscript actions: use `singularity run $SIF claude-update` from outside the container, or the in-shell equivalents in [4.4.0](#440-one-time-preparation). |
| `Remote Control is disabled by your organization's policy` | An organization setting, not a container problem. A Claude Team/Enterprise Owner must turn on **Remote Control** in [Claude Code admin settings](https://claude.ai/admin-settings/claude-code); with custom roles, your role also needs *Claude Code remote control* and cloud sessions. `claude` in the terminal still works. |
| `Not logged in · Please run /login` | Sign in once: run `claude`, then `/login` ([4.4.2](#442-claude-code-in-the-terminal-cli-running-in-the-container)). |
| `claude: command not found` | You are on the v3 image. Use the v4 image, or run `singularity run $SIF claude-update` once ([4.4.0](#440-one-time-preparation)). |
| Machine doesn't appear in **Add compute**, or stops responding | Run the *Add compute* command again in window 3. Check that the compute node has outbound HTTPS (see [4.4.1](#441-claude-science-in-claude-browser-running-on-the-container)) and that the `srun` job is still running. |
| *Add compute* asks for `sudo` to install bubblewrap | Shouldn't happen inside the v4 image (bubblewrap 0.12 is built in). Check you are inside the container (`bwrap --version`). |
| GPU not visible (`nvidia-smi` fails) | Container started without `--nv`, or the job is on a CPU partition. |

---

## Legacy: claude-science on the v3 image

The standalone app works only until **16 Dec 2026** (Pro, Max, Ultra, Team) or **8 Jan 2027**
(Enterprise), and can no longer be downloaded. Until then the v3 image still runs it. Forward
port 8889 as well in [4.2.1](#421-sign-in-to-a-login-node)
(`ssh -L 8888:localhost:8888 -L 8889:localhost:8889 ...`), start the v3 image, and:

<details>
<summary>v3 instructions</summary>

Repeat [step 4.2.4](#424-tunnel-in-and-enter-the-container) in **window 3** — everything is
identical except the port:

```bash
ssh -i ~/.ssh/id_rsa -L 8889:localhost:8889 <username>@<node_id>
# Crick example:
ssh -i ~/.ssh/id_rsa -L 8889:localhost:8889 boeings@gl410
```

<details>
<summary>Full copy-paste block for window 3</summary>

```bash
# from the login node, in a fresh screen window (Ctrl-a c)
ssh -i ~/.ssh/id_rsa -L 8889:localhost:8889 boeings@gl410

cd $PROJECT/scripts
ml Singularity/3.6.4

# add --nv if you are on a GPU allocation
singularity shell --bind /nemo:/nemo,/camp:/camp,/flask:/flask \
  /flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v3.sif

source ../envs/demo_venv_310/bin/activate

export R_LIBS_USER=/nemo/lab/rouhanif/home/users/boeings/R/library/
export RENV_PATHS_LIBRARY=/nemo/stp/babs/working/boeings/package_caches/R/library/
export RENV_PATHS_CACHE=/nemo/stp/babs/working/boeings/package_caches/renv/cache/
export RENV_PATHS_ROOT=/nemo/stp/babs/working/boeings/package_caches/renv/
```

</details>

Then start the server:

```bash
claude-science serve --no-browser --dangerously-no-sandbox --port 8889
```

Open the printed address in your local browser:

```
http://127.0.0.1:8889
```

> `--dangerously-no-sandbox` is required because you are already inside a Singularity
> container, which lacks the privileges the sandbox needs. Keep the flag to this context.

</details>

To keep your old work, quit the app (`claude-science stop`) and add it to Claude at
[claude.ai/move-claude-science](https://claude.ai/move-claude-science). Don't delete
`~/.claude-science`.

---

## Appendix A: Building a new container

Only needed if you have to add system-level software. Day-to-day work uses the prebuilt image
from [step 4.1.2](#412-get-the-container-image).

There are two routes:

- **On NEMO, without root** ([A.0](#a0-build-on-nemo-without-root)). This is how the v4 image
  was built and checked against v3.
- **With root**, on Linux with `sudo` ([A.3](#a3-build-the-container)) or inside a Vagrant VM on
  Windows/Mac ([A.1](#a1-prerequisites)–[A.3](#a3-build-the-container)).

### A.0 Build on NEMO without root

NEMO has `Apptainer/1.4.2`, which can build rootlessly with `--fakeroot`. Users have no
`/etc/subuid` entry there, so Apptainer also needs the `fakeroot` command, or `apt-get` fails in
`%post`. The scripts in [`build_nemo/`](build_nemo/) do the whole job as Slurm jobs; the
definition file is used unchanged.

```bash
mkdir -p $BUILD/logs && cd $BUILD          # any large directory on /nemo
cp <repo>/build_nemo/*.sh <repo>/definition_files/r450.python310.ubuntu.22.04.v4.def .

sbatch install_fakeroot.sh                 # once: compiles ./fakeroot (~2 min)
sbatch --export=ALL,DEF=r450.python310.ubuntu.22.04.v4.def,NAME=r450.python310.ubuntu.22.04.v4 build_sif.sh
                                           # ~30 min on 32 cores -> *.raw.sif
sbatch --export=ALL,NAME=r450.python310.ubuntu.22.04.v4 fix_permissions.sh
                                           # -> r450.python310.ubuntu.22.04.v4.sif
sbatch --export=ALL,REF=/flask/apps/containers/all-singularity-images/r450.python310.ubuntu.22.04.v3.sif,NEW=r450.python310.ubuntu.22.04.v4.sif compare_to_reference.sh
```

Why the extra steps:

- **`fix_permissions.sh`**: under fakeroot, a file's final `chmod` is only recorded in
  fakeroot's database, so ~20 files keep a temporary mode (e.g. `/etc/inputrc` 600, R's KaTeX
  help directory 700). Unreadable to users, that would change readline key bindings and R help
  maths rendering. The script restores the modes of a root build.
- **Ownership**: files that a root build gives to service groups (`shadow`, `utmp`, `staff`,
  `man`) are `root:root` in a fakeroot build. This has no effect when you run the container as
  yourself.
- **Stalled `apt-get`**: if the build log stops growing for more than 20 min at an `apt-get`
  step, a mirror connection has hung. `scancel` and resubmit, optionally `--exclude=<node>`.

Result of the v4 check against v3 (`compare_to_reference.sh`): identical system packages (981),
Python packages (456) and R base library (83 packages); same R/Python/Jupyter/Quarto/code-server/
TeX/CUDA/GDAL/bwrap versions, rpy2 round trip, kernels, locale and `PATH`. The only differences
are newer releases of components the definition file doesn't pin (renv, rpy2, AWS CLI, conda,
OpenJDK, an NVIDIA firmware package), which any rebuild picks up, and `claude` replacing
`claude-science`.

On Windows or Mac without NEMO access, build inside a Vagrant VM as below.

### A.1 Prerequisites

| Platform | Notes |
|---|---|
| Windows 10 | Recommended. Install [VirtualBox](https://www.virtualbox.org/), then [Vagrant](https://developer.hashicorp.com/vagrant/install). |
| Mac (Intel) | Use Homebrew (below). |
| Mac (M1/M2) | See [this guide](https://www.unixarena.com/2022/09/virtual-machine-on-apple-mac-chip-m1-m2-fusion-vagrant.html/). |
| Mac (M3) | Not supported by Vagrant. |

**Mac (Intel):**

```bash
brew install --cask virtualbox vagrant vagrant-manager
```

### A.2 Set up the build VM (Windows/Mac)

Create and configure the VM:

```bash
mkdir vagrant_machine && cd vagrant_machine

vagrant box add ubuntu/jammy64
vagrant init ubuntu/jammy64

vagrant plugin install vagrant-scp
vagrant plugin install vagrant-disksize
```

Add to the `Vagrantfile`:

```ruby
config.vm.boot_timeout = 6000

config.vm.provider "virtualbox" do |vb|
  vb.memory = "4096"
end
```

Boot and log in:

```bash
vagrant reload --provision
vagrant up
vagrant ssh
```

Copy your definition file into the VM (see `definition_files/` in this repo for an example):

```bash
vagrant scp r450.python310.ubuntu.22.04.def :r450.python310.ubuntu.22.04.def
```

Install build dependencies **inside the VM**:

```bash
sudo apt-get update && sudo apt-get install -y \
  build-essential uuid-dev libgpgme-dev squashfs-tools \
  libseccomp-dev wget pkg-config git cryptsetup-bin
```

Install Go (must be > 1.20 — check with `go version`):

```bash
sudo apt install golang-go

echo 'export GOPATH=${HOME}/go' >> ~/.bashrc
echo 'export PATH=/usr/local/go/bin:${PATH}:${GOPATH}/bin' >> ~/.bashrc
source ~/.bashrc
```

Build and install Singularity:

```bash
git clone https://github.com/hpcng/singularity.git
cd singularity && git checkout v3.8.5

./mconfig && make -C ./builddir && sudo make -C ./builddir install
```

Verify, and optionally enable completion:

```bash
singularity version
singularity exec library://alpine cat /etc/alpine-release

. /usr/local/etc/bash_completion.d/singularity
```

### A.3 Build the container

```bash
sudo singularity build r450.python310.ubuntu.22.04.sif r450.python310.ubuntu.22.04.def
# current image with Claude Code:
sudo singularity build r450.python310.ubuntu.22.04.v4.sif r450.python310.ubuntu.22.04.v4.def
```

Test the image before publishing it — start a shell, check `R --version` and
`python3 --version`, and confirm the packages you added are importable. For v4, also check
`apptainer run <sif> claude-which` and `bwrap --version`.

### A.4 Publish to DockerHub

Convert the image to a sandbox, tar it, and import it into Docker:

```bash
singularity build --sandbox my_sandbox/ r450.python310.ubuntu.22.04.v3.sif
cd my_sandbox/
tar -cvf r450.python310.ubuntu.22.04.v3.tar .

sudo snap install docker
sudo docker login -u <username>

sudo docker import r450.python310.ubuntu.22.04.v3.tar r450.python310.ubuntu.22.04.v3:latest
sudo docker tag r450.python310.ubuntu.22.04.v3:latest boeings/r450.python310.ubuntu.22.04.v3:latest
sudo docker push boeings/r450.python310.ubuntu.22.04.v3:latest
```

Once pushed, the new image is reachable via `singularity pull` as in
[step 4.1.2, Option B](#412-get-the-container-image).

---

## Links

- [Manager briefing: Claude Code Remote Control on the HPC](docs/Claude_RemoteControl_HPC_briefing.md) ([PDF](docs/Claude_RemoteControl_HPC_briefing.pdf))
- [DockerHub image](https://hub.docker.com/repository/docker/boeings/r450.python310.ubuntu.22.04)
- [Apptainer install docs](https://apptainer.org/admin-docs/master/installation.html)
