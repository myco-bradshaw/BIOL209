---
title: The cluster
icon: fas fa-server
order: 5
---

All of our analyses run on the Clark University high-performance computing cluster, a group of linked computers that share storage and are managed by the **{{ site.data.cluster.scheduler }}** job scheduler (running {{ site.data.cluster.os }}). This page shows how the pieces fit together and collects the SLURM commands you'll use every week.

{% include cluster-diagram.html %}

## The big idea

1. You **log in** to the *login node* from your laptop with `ssh`.
2. On the login node you write a **job script**: a bash script that says what to run and what resources it needs.
3. You hand the script to **SLURM** with `sbatch`. SLURM puts it in a queue.
4. When enough CPUs and memory are free, SLURM **runs the job on a compute node**. You can log out and it keeps going.
5. Output goes to files on **shared storage**, which you read back from the login node.

> The login node is shared by everyone. Don't run assemblies, alignments or anything that takes more than a minute or two on it. Put it in a job script instead.
{: .prompt-danger }

## Logging in

```bash
ssh your_username@{{ site.data.cluster.login_address }}
```

Your prompt will then show `your_username@{{ site.data.cluster.login_host }}`: you are on the login node. **Off campus, connect to the [Clark VPN]({{ '/vpn/' | relative_url }}) first**, or `ssh` won't be able to reach the cluster.

## The machines

Exact numbers from `sinfo -N -o "%N %c %m %G"`.

| Group | Nodes | How many | CPU cores each | Memory each | GPUs each |
|---|---|---|---|---|---|
| CPU nodes | `node3`–`node16` | 14 | 40 | 128 GB | none |
| | `node1`–`node2` | 2 | 40 | 257 GB | none |
| | `node18`–`node24` | 7 | 64 | 257 GB | none |
| | `node17` | 1 | 64 | 512 GB | none |
| GPU nodes | `gpu1`–`gpu2` | 2 | 40 | 128 GB | 2 × NVIDIA K80 |
| | `gpu3` | 1 | 64 | 512 GB | 3 × NVIDIA A30 |
| | `gpu4` | 1 | 64 | 257 GB | 2 × NVIDIA A30 |
| **Bio node (restricted)** | `node25` | 1 | 128 | 1 TB | none |

In total the CPU nodes have 1,152 cores and the GPU nodes 208 cores and 9 GPUs.

## Partitions

A *partition* is a set of nodes with its own time limit. Clark's partitions are named by **how long a job may run**, with `-cpu` (runs on `node[1-24]`) or `-gpu` (runs on `gpu[1-4]`) on the end. Pick one with `--partition`.

| Partition | Time limit | Limits | Use it for |
|---|---|---|---|
{% for p in site.data.cluster.partitions -%}
| {% assign names = p.name | split: ' / ' %}{% for n in names %}<code>{{ n }}</code>{% unless forloop.last %}<br>{% endunless %}{% endfor %} | {{ p.time }} | {{ p.limits }} | {% include cluster-cell.html v=p.use %} |
{% endfor %}

> The **bio** node (`node25`, partition `bio`) is **restricted** to members of the `biousers` group. Don't submit jobs to it unless your instructor tells you to.
{: .prompt-danger }

> If you don't set `--partition`, your job goes to **short-cpu** and is killed after **1 hour**. For anything longer, ask for `day-long-cpu` or `week-long-cpu`.
{: .prompt-warning }

### The most one job can get

| Partition | Time limit | Max nodes | Max CPUs | Max GPUs | Max memory (one node) |
|---|---|---|---|---|---|
| `short-cpu` (default) | 1 hour | no limit | 64 | — | 512 GB |
| `day-long-cpu` | 1 day | no limit | 64 | — | 512 GB |
| `week-long-cpu` | 7 days | 8 | 64 | — | 512 GB |
| `month-long-cpu` | 30 days | 4 | 64 | — | 512 GB |
| `interactive-cpu` | 8 hours (2 days max) | 1 | 16 | — | 64 GB |
| `short-gpu` | 1 hour | no limit | 64 | 4 | 512 GB |
| `day-long-gpu` | 1 day | no limit | 64 | 4 | 512 GB |
| `week-long-gpu` | 7 days | no limit | 64 | 4 | 512 GB |
| `month-long-gpu` | 30 days | no limit | 64 | 4 | 512 GB |
| `interactive-gpu` | 8 hours (2 days max) | 1 | 16 | 3 | 64 GB |
| `*-preempt-cpu` | same as regular | same as regular | 64 more | — | 512 GB |
| `*-preempt-gpu` | same as regular | no limit | 64 more | 4 more | 512 GB |
| `bio` (restricted) | no limit | 1 | 128 | — | 1 TB |

Where these come from: the partitions don't cap CPUs or memory themselves (except `interactive-*`: 16 CPUs and 64 GB). The 64 CPUs and 4 GPUs are your per-user limit, and memory is capped by the biggest node: 512 GB on `node17` or `gpu3`. Most CPU nodes have 128 GB, so a job asking for more than that can only run on the few bigger nodes and may wait longer.

Check the live numbers yourself with `sinfo` (see [Commands](#commands-you-will-use-every-week) below).

### Your share of the cluster

To keep things fair when the cluster is busy, each person can use at most **{{ site.data.cluster.user_caps.cpus }} CPUs** and **{{ site.data.cluster.user_caps.gpus }} GPUs** at once across all the normal queues. Jobs past that wait in the queue (`PD`) until your earlier jobs finish, even if nodes are free.

### Preempt queues: extra capacity that can be taken back

Every normal queue has a `-preempt` twin with the same time limit:

- `short-preempt-cpu`, `day-long-preempt-cpu`, `week-long-preempt-cpu`, `month-long-preempt-cpu`
- `short-preempt-gpu`, `day-long-preempt-gpu`, `week-long-preempt-gpu`, `month-long-preempt-gpu`

Use one by naming it, for example `#SBATCH --partition=short-preempt-cpu`.

Usage in the preempt queues is **counted separately** from your normal allowance, so you can be using all {{ site.data.cluster.user_caps.cpus }} of your normal CPUs and run up to another {{ site.data.cluster.user_caps.cpus }} CPUs in preempt queues at the same time. This lets you use hardware that would otherwise sit idle.

The catch: **a preempt job can be stopped at any time.** If a regular job needs the hardware your preempt job is on and there's no room elsewhere:

1. Your job gets a termination signal and has **60 seconds** to exit before it is forcibly stopped.
2. It is automatically put back at the **end of the queue** and later **restarts from the very beginning**. Nothing is saved or resumed unless your own code does that.

| Good fit for preempt queues | Bad fit |
|---|---|
| Short, cheap jobs where losing up to an hour doesn't matter (e.g. FastQC on one sample) | Long jobs where a restart would lose hours or days of work (e.g. a multi-day assembly) |
| Tools that checkpoint (save progress regularly) and can pick up where they left off | Anything with a deadline: you can't predict when it will finish |
| Many small independent jobs, such as a job array over samples | Jobs that write half-finished output files other steps depend on |

> Want something done by a deadline? Use the normal queues. Treat preempt queues as a bonus for work that can safely start over.
{: .prompt-tip }

## Storage

| Space | Path | Quota | What goes here |
|---|---|---|---|
{% for s in site.data.cluster.storage -%}
| **{{ s.name }}** ({{ s.short }}) | {% include cluster-cell.html v=s.path code=true %} | {% include cluster-cell.html v=s.quota %} | {{ s.use }}{% if s.check %} {% include cluster-cell.html v=s.check %}{% endif %} |
{% endfor %}

> There are no per-user quotas, so it's on all of us to share the space. Disk space is tight: `/home` is 124 TB but over 90% full, and `/scratch` is only 500 GB for everyone. Link to the raw reads instead of copying them, delete intermediate files you won't need, and empty your `/scratch` folder when a job finishes.
{: .prompt-warning }

Check how much space you're using with `du -sh ~` (your home folder) or `du -sh *` (each item in the current folder), and how full a disk is with `df -h /home /scratch`.

## A job script template

Copy this into a file such as `fastqc.sh`, change the parts marked `CHANGE`, and submit it with `sbatch fastqc.sh`.

```bash
#!/bin/bash
#SBATCH --job-name=fastqc            # CHANGE: short name shown in squeue
#SBATCH --partition=day-long-cpu     # CHANGE: see the Partitions table
#SBATCH --nodes=1                    # almost always 1 in this course
#SBATCH --ntasks=1                   # one copy of the program
#SBATCH --cpus-per-task=4            # CHANGE: threads the program will use
#SBATCH --mem=8G                     # CHANGE: total memory for the job
#SBATCH --time=01:00:00              # CHANGE: max run time (HH:MM:SS or D-HH:MM:SS)
#SBATCH --output=logs/%x_%j.out      # %x = job name, %j = job ID
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-type=END,FAIL         # email when it finishes or fails
#SBATCH --mail-user=you@clarku.edu   # CHANGE: your email

# Load mamba. Keep this above the "set" line, or the job can stop here.
source ~/.bashrc

# Stop at the first error instead of carrying on
set -euo pipefail

# Turn on your environment
mamba activate qc                    # CHANGE: your environment name

# Your commands. Use $SLURM_CPUS_PER_TASK so threads always match what you asked for.
mkdir -p results/fastqc
fastqc --threads "$SLURM_CPUS_PER_TASK" \
       --outdir results/fastqc \
       raw_data/*.fastq.gz

echo "Done on $(hostname) at $(date)"
```

> Make the `logs` folder **before** you submit (`mkdir -p logs`). If it doesn't exist, SLURM can't write the log and the job fails without telling you why.
{: .prompt-warning }

## SBATCH options

Each `#SBATCH` line at the top of a script sets one option. You can also give any of them on the command line, where they override the script: `sbatch --time=04:00:00 fastqc.sh`.

| Option | What it sets | Example |
|---|---|---|
| `--job-name` | Name shown in `squeue` and used by `%x` | `--job-name=spades_SYN01` |
| `--partition` | Which partition to run in (sets the time limit) | `--partition=week-long-cpu` |
| `--nodes` | Number of computers. Keep at 1 unless a tool says it uses MPI. | `--nodes=1` |
| `--ntasks` | Number of copies of the program (MPI). Keep at 1. | `--ntasks=1` |
| `--cpus-per-task` | CPU cores (threads) for your program | `--cpus-per-task=8` |
| `--mem` | Total memory for the job | `--mem=32G` |
| `--mem-per-cpu` | Memory per core (use instead of `--mem`, not with it) | `--mem-per-cpu=4G` |
| `--time` | Maximum run time. The job is killed when it runs out. | `--time=12:00:00`, `--time=2-00:00:00` |
| `--output` / `--error` | Where printed output and errors go | `--output=logs/%x_%j.out` |
| `--mail-type` | When to email you: `BEGIN`, `END`, `FAIL`, `ALL` | `--mail-type=END,FAIL` |
| `--mail-user` | Address for those emails | `--mail-user=you@clarku.edu` |
| `--array` | Run the same script many times, once per index | `--array=1-6` |
| `--dependency` | Wait for another job before starting | `--dependency=afterok:123456` |
| `--gres` | GPUs, with a `-gpu` partition | `--gres=gpu:1` or `--gres=gpu:A30:1` |

**How much to ask for?** Start modestly, check what the job really used with `seff` or `sacct` (below), then adjust. Asking for far more than you need makes your job wait longer in the queue and blocks your classmates.

## Commands you will use every week

| Command | What it does |
|---|---|
| `sbatch job.sh` | Submit a job script. Prints the job ID. |
| `squeue -u $USER` | List your jobs that are waiting or running |
| `squeue` | List everyone's jobs (see how busy the cluster is) |
| `scancel 123456` | Cancel one job |
| `scancel -u $USER` | Cancel **all** your jobs (careful) |
| `sinfo` | Partitions, their time limits, and which nodes are free (`idle`) or busy (`alloc`, `mix`) |
| `sinfo -o "%P %D %c %m %l %G"` | Each partition's nodes, cores, memory (MB), time limit and GPUs |
| `sacct -j 123456 --format=JobID,JobName,State,Elapsed,MaxRSS,ReqMem,AllocCPUS` | How a finished job went: run time and peak memory |
| `seff 123456` | One-line summary of CPU and memory efficiency of a finished job (if installed) |
| `scontrol show job 123456` | Every detail about a job, including why it's still waiting |
| `srun --partition=interactive-cpu --cpus-per-task=2 --mem=4G --time=01:00:00 --pty bash` | Get an *interactive* shell on a compute node to test commands (up to 16 CPUs and 64 GB). Type `exit` when done. |
| `tail -f logs/fastqc_123456.out` | Watch a running job's log update live (Ctrl-C to stop watching) |

## Job states

What you'll see in the `ST` column of `squeue` or the `State` column of `sacct`:

| Code | State | What it means |
|---|---|---|
| `PD` | Pending | Waiting in the queue. The `NODELIST(REASON)` column says why, such as `(Resources)` or `(Priority)`. |
| `R` | Running | Running on the node listed |
| `CG` | Completing | Finishing up |
| `CD` | Completed | Finished with no error |
| `F` | Failed | The script exited with an error. Read the `.err` log. |
| `TO` | Timeout | Ran out of `--time` or the partition's limit. Ask for more, or use a longer partition. |
| `OOM` | Out of memory | Used more than `--mem`. Ask for more. |
| `CA` | Cancelled | You (or an admin) cancelled it |
| `PR` / requeued | Preempted | A `-preempt-` job was bumped by a regular job and sent back to the queue |

## Handy variables inside a job

SLURM sets these while your job runs, so your script can use them.

| Variable | Value |
|---|---|
| `$SLURM_JOB_ID` | The job's ID number |
| `$SLURM_JOB_NAME` | The `--job-name` you set |
| `$SLURM_CPUS_PER_TASK` | The `--cpus-per-task` you asked for. Pass it to a tool's `--threads` option. |
| `$SLURM_ARRAY_TASK_ID` | This copy's index in a job array |
| `$SLURM_SUBMIT_DIR` | The folder you ran `sbatch` from (jobs start there) |

## Running one script on many samples (job arrays)

Instead of writing six scripts for six samples, list the samples in a file and let SLURM run one copy per line.

```bash
#!/bin/bash
#SBATCH --job-name=fastp
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=02:00:00
#SBATCH --array=1-6                  # one task per line of samples.txt
#SBATCH --output=logs/%x_%A_%a.out   # %A = array job ID, %a = task index

source ~/.bashrc
set -euo pipefail
mamba activate qc

# Pick line number $SLURM_ARRAY_TASK_ID from samples.txt
SAMPLE=$(sed -n "${SLURM_ARRAY_TASK_ID}p" samples.txt)

fastp -i raw_data/${SAMPLE}_R1.fastq.gz -I raw_data/${SAMPLE}_R2.fastq.gz \
      -o trimmed/${SAMPLE}_R1.fastq.gz -O trimmed/${SAMPLE}_R2.fastq.gz \
      --thread "$SLURM_CPUS_PER_TASK" \
      --html trimmed/${SAMPLE}_fastp.html
```

## When a job goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Job stays `PD` for a long time | You asked for more than is free, or the cluster is busy | `scontrol show job ID` for the reason; ask for less memory, CPUs or time |
| State `TO` after exactly 1 hour | No `--partition`, so it ran in `short-cpu` | Add `--partition=day-long-cpu` (or longer) |
| State `TO` | Not enough `--time` | Increase `--time` (and the partition) and resubmit |
| State `OOM`, or `Killed` in the log | Not enough `--mem` | Check `sacct` MaxRSS, then ask for more |
| `mamba: command not found` or `activate` fails | mamba not loaded in the job | Keep the `source ~/.bashrc` line; run `mamba shell init` once on the login node |
| `BASHRCSOURCED: unbound variable` | `set -euo pipefail` comes before `source ~/.bashrc` | Put `source ~/.bashrc` first |
| No log file at all | The `logs/` folder didn't exist | `mkdir -p logs` and resubmit |
| `command not found` for your tool | Wrong or no environment active | Check the `mamba activate` line and `mamba list` |
| Job keeps restarting from the beginning | It's in a `-preempt` queue and was bumped by regular jobs | Move it to the normal queue of the same length |
| Jobs wait (`PD`) even though `sinfo` shows idle nodes | You've hit your {{ site.data.cluster.user_caps.cpus }}-CPU / {{ site.data.cluster.user_caps.gpus }}-GPU limit on the normal queues | Wait for your other jobs, or send short jobs to a `-preempt` queue |

**Problems with the cluster itself** (can't log in, a node is down, software won't install): email the ITS Help Desk at <helpdesk@clarku.edu> or call 508-793-7745, so the request is tracked. For questions about the course, ask your instructor.

More help: Clark ITS [cluster page](https://www.clarku.edu/information-technology-services/high-performance-computing-cluster/), the [ITS cluster documentation](https://sites.clarku.edu/its-files-secure/cluster-documentation/) (Clark login or VPN), and the official [SLURM `sbatch` manual](https://slurm.schedmd.com/sbatch.html) and [quick-start guide](https://slurm.schedmd.com/quickstart.html).
