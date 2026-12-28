---
title: "Lab 1: Getting on the cluster & installing mamba"
date: 2027-01-20 10:25:00 -0500
categories: [Lab tutorials]
tags: [lab 1, unix, mamba]
---

**Lab dates:** Jan 20 (Sec. 901) / Jan 21 (Sec. 902)

> **Objectives**
>
> 1. Get an account on Clark's high-performance computing (HPC) cluster and log in.
> 2. Learn how the cluster is laid out: its nodes, partitions and storage.
> 3. Install **mamba**, the program we use to install all our other software.
> 4. Create software environments, move between them, and delete them.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

> **Do Part 1 before lab.** ITS has to set up your account, and you can't do the rest without it.
{: .prompt-warning }

## Part 1: Request a cluster account

1. Open Clark's [HPC cluster page](https://www.clarku.edu/information-technology-services/high-performance-computing-cluster/) and click **request cluster access**, or go straight to the [request form](https://support.clarku.edu/support/catalog/items/73).
2. Sign in with your Clark account if you're asked to.
3. Fill in the form. If it asks why you need access, say it's for coursework in **BIOL 209/309, The Genome Project**, with **Dr. Alexander Bradshaw**.
4. Wait for ITS to tell you the account is ready.

If you'll be working off campus, set up the [Clark VPN]({{ '/vpn/' | relative_url }}) at home while you wait.

Stuck? Contact the ITS Help Desk at <helpdesk@clarku.edu> or 508-793-7745.

## Part 2: Log in

### Open a terminal on your laptop

- **Mac:** press Cmd-Space, type `Terminal`, and press Enter.
- **Windows:** open Start, type `PowerShell`, and press Enter. A normal window is fine: you don't need **Run as administrator**. To paste a command, right-click in the window.

### Connect with ssh

**Off campus, connect to the [Clark VPN]({{ '/vpn/' | relative_url }}#log-in-every-time-youre-off-campus) first.** Then run this, with your own cluster username in place of `your_username`. It's the same on Mac and Windows:

```bash
ssh your_username@{{ site.data.cluster.login_address }}
```

- **The first time**, `ssh` says it can't establish the authenticity of the host and asks if you want to continue. Type `yes`. It remembers the cluster after that.
- **Your password doesn't appear as you type it.** Type it and press Enter.

If you see `Could not resolve hostname` even though the VPN is connected, use the cluster's numeric address: `ssh your_username@{{ site.data.cluster.login_ip }}`. For other problems, see [If ssh can't connect]({{ '/vpn/' | relative_url }}#ssh-cant-connect).

When your prompt changes to something like `[your_username@{{ site.data.cluster.login_host }} ~]$`, you're on the cluster. Everything you type now runs there, not on your laptop. To leave, type `exit`.

> `{{ site.data.cluster.login_host }}` is the **login node**, which everyone shares. Small installs like today's are fine here. Real analyses go in SLURM jobs, which start next week.
{: .prompt-info }

### Find your way around

Try these now. They should be familiar from Introduction to Bioinformatics.

| Command | What it does |
|---|---|
| `pwd` | Print the folder you're in |
| `ls` | List what's in it (`ls -lh` adds sizes, `ls -a` shows hidden files) |
| `mkdir practice_folder` | Make a folder |
| `cd practice_folder` | Move into it |
| `cd ..` | Move up one folder |
| `cd ~` | Go back to your home folder from anywhere |
| `rmdir practice_folder` | Delete an empty folder |

> Press **Tab** to finish a file name for you, the **up arrow** to bring back your last command, and **Ctrl-C** to stop a command that's running.
{: .prompt-tip }

## Part 3: Tour the cluster

Open [The cluster]({{ '/cluster/' | relative_url }}) tab next to your terminal. You will use it all semester.

1. **Start with the diagram** at the top, then read [How a job runs]({{ '/cluster/' | relative_url }}#how-a-job-runs). Find the login node, where you are now, and the compute nodes, where your jobs will run.
2. **Look at [The machines]({{ '/cluster/' | relative_url }}#the-machines).** Compare the cores and memory of a CPU node with your own laptop.
3. **Read the table and the note under [Partitions]({{ '/cluster/' | relative_url }}#partitions).** A partition is a group of nodes with a time limit. Find the default one and how long a job can run in it. You can skip the preempt queues for now.
4. **Read [Storage]({{ '/cluster/' | relative_url }}#storage).** Note what belongs in your home folder and what belongs in scratch.
5. **Skim [Commands you will use every week]({{ '/cluster/' | relative_url }}#commands-you-will-use-every-week)** and [Troubleshooting]({{ '/cluster/' | relative_url }}#troubleshooting).

These commands only display information, so they are safe to run on the login node:

```bash
hostname               # the computer you're on
sinfo -s               # each partition, its time limit and its nodes
squeue                 # everyone's jobs right now
squeue -u $USER        # your jobs: none yet
df -h /home /scratch   # how full the shared disks are
```

In `squeue`, the `ST` column shows `R` for running jobs and `PD` for pending jobs.

## Part 4: Install mamba with Miniforge

**Mamba** installs bioinformatics programs and their dependencies in your home folder, without administrator rights. **Miniforge** is the installer that provides it. You do this part once.

### 1. Check that you don't already have it

```bash
ls -d ~/miniforge3
```

`No such file or directory` is what you want to see. If the folder is already there, skip to step 5.

### 2. Download the installer

```bash
cd ~
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
ls -lh Miniforge3-*.sh
```

`$(uname)` and `$(uname -m)` fill in the operating system and processor, so you get the right version. The file should be a bit over 100 MB.

### 3. Run it

```bash
bash Miniforge3-$(uname)-$(uname -m).sh
```

The installer stops to ask you things:

| When it says | Do this |
|---|---|
| `Please, press ENTER to continue` | Press Enter, then Space to page through the license |
| `Do you accept the license terms?` | Type `yes` |
| `Miniforge3 will now be installed into this location` | Press Enter to accept `miniforge3` in your home folder |
| `Proceed with initialization?` | Type **`yes`** |

> **Don't just press Enter at the last question.** The default answer is `no`, and then your shell won't be able to find mamba. If that happens, see [Troubleshooting](#troubleshooting).
{: .prompt-warning }

### 4. Log out and back in

The installer added a few lines to `~/.bashrc`, a file that runs each time you log in. Log out so they take effect:

```bash
exit
```

Then `ssh` back in.

### 5. Check that it worked

```bash
mamba --version
which mamba
```

You should see a version number (2-point-something) and a path with `miniforge3` in it. Your prompt probably starts with `(base)` too. The next part explains why.

### 6. Tidy up

Stop `base` from turning on by itself at every login, and delete the installer:

```bash
conda config --set auto_activate false
rm ~/Miniforge3-*.sh
```

Log out and back in once more. The `(base)` is gone from your prompt.

## Part 5: Work with environments

An **environment** is a separate folder of software that you activate when you need it. Tools often need different versions of the same dependency, and separate environments prevent conflicts.

`base` is the environment that holds mamba itself. **Leave it alone:** always install tools into an environment you made.

### Create one

Make an environment called `practice` with one program in it, [SeqKit](https://bioinf.shenwei.me/seqkit/), a toolkit for sequence files:

```bash
mamba create -n practice -c conda-forge -c bioconda seqkit
```

Mamba lists what it will install and asks you to confirm. Press Enter to say yes.

| Part | Meaning |
|---|---|
| `create` | Make a new environment |
| `-n practice` | Name it `practice` |
| `-c conda-forge -c bioconda` | Look in these two *channels* (online software collections). Keep them in this order. |
| `seqkit` | The program to install. You can list several. |

### Turn it on and off

First, try SeqKit without the environment:

```bash
seqkit version
```

You get `command not found`, because the environment is off. Turn it on and try again:

```bash
mamba activate practice
seqkit version
which seqkit
```

Your prompt now starts with `(practice)`, SeqKit prints its version, and `which` shows that it lives in `miniforge3/envs/practice`. Now turn the environment off:

```bash
mamba deactivate
```

> The name in parentheses at the start of your prompt is the environment you're in. When a tool is "not found", look there first.
{: .prompt-tip }

### Move between environments

Make a second environment with a specific version of Python:

```bash
mamba create -n python310 -c conda-forge python=3.10
```

List your environments. The `*` marks the active one, or `base` when you haven't turned one on:

```bash
mamba env list
```

Now switch between them:

```bash
mamba activate practice
seqkit version               # works

mamba activate python310
python --version             # Python 3.10
seqkit version               # command not found: it's only in practice

mamba deactivate             # back to practice
mamba deactivate             # out of both
```

You can go straight from one environment to another. Each `mamba deactivate` takes you back one step.

> Changing environments doesn't change your folder, and `cd` doesn't change your environment. They're independent.
{: .prompt-info }

### Add a program and see what's installed

Add [csvtk](https://bioinf.shenwei.me/csvtk/), a toolkit for tables, to `practice`:

```bash
mamba activate practice
mamba install -c conda-forge -c bioconda csvtk
mamba list
```

Check that your prompt says `(practice)` before you run `mamba install`. It installs into whichever environment is active.

### Save the recipe

This writes the exact versions in your environment to a text file:

```bash
mamba env export > practice.yml
cat practice.yml
```

Anyone can rebuild the same environment from that file with `mamba env create -f practice.yml`. You'll use this to make your team's project reproducible.

### Delete one

Turn off your environment, then delete `python310`. Check the name before you confirm, because there's no undo:

```bash
mamba deactivate
mamba env remove -n python310
mamba env list
```

Disk space is tight, so remove environments you've finished with. `mamba clean --all` also clears old downloads without affecting your environments.

Keep `practice` for the questions below. All of these commands are also on the [Cheatsheets]({{ '/cheatsheets/' | relative_url }}#conda-and-mamba) tab.

## Part 6: Questions

> **Questions**
>
> 1. Paste the output of `mamba --version` and `which mamba`.
> 2. Paste the output of `mamba env list` with `practice` active. How can you tell which environment is active?
> 3. Which version of SeqKit do you have? Give the command you used.
> 4. Make an environment called `reads` that contains `fastp`. Give the command you used and the version of `fastp` you got, then delete the environment.
> 5. A classmate installed SeqKit yesterday, but today gets `seqkit: command not found`. What is the most likely reason, and what should they type?
> 6. Why do we make separate environments instead of installing everything into `base`?
> 7. Paste the output of `sinfo -s`. Which partition is the default, and what is its time limit? (Hint: look for the `*`.)
> 8. Your job needs 200 GB of memory. Which CPU nodes could run it?
> 9. Where would you keep your scripts, and where would you put large temporary files while a job runs? Why?
{: .prompt-question }

## What to turn in

Submit one document on **Canvas** with your recorded work and your answers to questions 1–9. Next week you'll build the first environment for our real data and submit your first job.

## Troubleshooting

| Symptom | What to do |
|---|---|
| `Could not resolve hostname`, or `ssh` hangs or times out | Off campus, check that the VPN is connected. Then see [If ssh can't connect]({{ '/vpn/' | relative_url }}#ssh-cant-connect). |
| `Permission denied, please try again` | Check your username and retype your password. If ITS hasn't confirmed your account yet, it may not exist. |
| `mamba: command not found` right after installing | Log out and back in. |
| `mamba: command not found` after logging back in | You probably answered `no` to the last installer question. Run the two commands below, then log out and back in. |
| `Cannot activate, prefix does not exist` | That environment name doesn't exist. Check the spelling with `mamba env list`. |
| `command not found` for a tool you installed | Activate the environment it's in. |

To set up your shell if you missed that question:

```bash
~/miniforge3/bin/conda init bash
~/miniforge3/bin/mamba shell init --shell bash --root-prefix ~/miniforge3
```

---

<small>Sources: Clark ITS [cluster page](https://www.clarku.edu/information-technology-services/high-performance-computing-cluster/) and the [Miniforge install guide](https://github.com/conda-forge/miniforge#install). Checked December 2026 with Miniforge 26.11.0 and mamba 2.10.0.</small>
