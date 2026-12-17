---
title: ExCL December Meeting 2026
toc: false
toc_sticky: false
categories: [ExCL]
tags: [User Meetings]
excerpt_separator: <!--more-->
header:
    image: /assets/images/ExCL-Header-web-no-text.png
    teaser: /assets/images/2026-12-december-excl-meeting-splash.jpg
---

December 2026 ExCL meeting slides.

<!--more-->

<object data='{% link /assets/presentations/2026-12-december-excl-meeting.pdf %}' type='application/pdf' width='560' height='700'><p>It appears that you don't have a PDF plugin for this browser. You can <a href='{% link /assets/presentations/2026-12-december-excl-meeting.pdf %}'>click here to download the PDF file.</a></p></object>

----

Below is a LLM-generated (and reviewed for correctness) summary from the meeting slides.

---

# 🚀 ExCL Monthly Update — December 2026

This month's meeting covered the rollout of Slurm-exclusive systems with fair-share priorities, a batch of Slurm quality-of-life improvements, recent system maintenance and accelerator validation, the new Neuromorphic and Experimental Computing Laboratory space at the TRC, updates to the Claude/Codex HPC agent tooling, and a reminder to subscribe to the ExCL calendar.

---

## ⚖️ Slurm-Exclusive System Rollout and Fair-Share Priorities

To share the most popular systems more evenly, Slurm on ExCL has been updated to change how jobs are scheduled. Nothing is capped, and most job scripts keep working as they are. The [Slurm quick-start guide](https://docs.excl.ornl.gov/quick-start-guides/slurm) has the details.

* **Slurm accounts are set up for you.** Every ExCL user now has a Slurm account.
  * Remove any `-A`/`--account` from your scripts — a job with an account you don't belong to is rejected.
  * See [Accounts are set up for you](https://docs.excl.ornl.gov/quick-start-guides/slurm#accounts-are-set-up-for-you).
* **Fair-share priority.** When jobs wait for the same resources, users with less recent usage go first.
  * Usage counts half as much after a week.
  * Running jobs are never stopped by fair share.
  * See [Fair-share priority](https://docs.excl.ornl.gov/quick-start-guides/slurm#fair-share-priority) and [How are back-to-back jobs counted?](https://docs.excl.ornl.gov/quick-start-guides/slurm#how-are-back-to-back-jobs-counted)
* **GPUs count toward usage.** Each job is "charged" for the largest of its CPUs, memory, and GPUs.
  * `hudson`, `maxwell`, and `faraday` cost 4×, and the `-long` partitions cost half.
  * See [How usage is counted](https://docs.excl.ornl.gov/quick-start-guides/slurm#how-usage-is-counted).
* **Hudson has left the `nvidia` partitions.** Use `-p hudson` or `-p hudson-long`, or `-p nvidia,hudson` for whichever NVIDIA GPU is free first.
  * See [Run on a specific GPU interactively](https://docs.excl.ornl.gov/quick-start-guides/slurm#run-on-a-specific-gpu-interactively).
* **GPU jobs get CPUs and memory by default.** If you request only GPUs, you now get a share of the node's CPUs and memory per GPU instead of 1 CPU.
  * See [Default CPUs and memory for GPU jobs](https://docs.excl.ornl.gov/quick-start-guides/slurm#default-cpus-and-memory-for-gpu-jobs).
* **Jobs that can never run are rejected at submit** (for example, a job over a partition's time limit) instead of waiting forever.
* **Preempted `-long` jobs get 5 minutes' warning.**
  * See [Handling Preemption Gracefully](https://docs.excl.ornl.gov/quick-start-guides/slurm#handling-preemption-gracefully-strongly-recommended) for how to catch it.
* Check where you stand with `sshare -U`, and see the priority of your waiting jobs with `sprio -u $USER`.
* Nodes currently Slurm-exclusive are `maxwell`, `milan2`, `hudson`, `faraday`, `affirmed`, `justify`, `pharaoh`, and `secretariat`.
  * Nodes can be added or removed on request, or will be added as needed.
  * See [System Overview — Slurm Exclusive Systems](https://docs.excl.ornl.gov/system-overview#slurm-exclusive-systems) in the ExCL User Docs.

---

## 🛠️ Various Slurm Improvements

* GPU-frequency control — see [Slurm — Lock GPU clocks for benchmarking](https://docs.excl.ornl.gov/quick-start-guides/slurm#lock-gpu-clocks-for-benchmarking).
* NVIDIA persistence mode is now set to help with benchmarking and quick startup.
* A new QOS for paper deadlines grants higher priority and waives max time limits.
  * This is reserved for upcoming paper deadlines.
* Admins are emailed when a node enters the drain state, including log details for debugging.
* A new custom `savail` command helps users find available systems.
  * `savail` is also tied into CheckMK for logging.
  * See [Check available resources with savail](https://docs.excl.ornl.gov/quick-start-guides/slurm#check-available-resources-with-savail).

---

## 🔧 System Maintenance and Accelerator Validation

* The Groq redeployment passed both control/status and regression tests.
* `gitlab-slurm-runner` moved to `oswald03`, and ThinLinc, KVM, and Ubuntu Desktop were deployed with Ansible on all `oswald0x` systems.
* `maxwell` NVIDIA drivers were fixed, and NVIDIA/CUDA packages are now excluded from unattended upgrades.
  * This should help with recent issues of automatic updates breaking the NVIDIA stack.
* `oswald00` and `oswald02` were experiencing CPU throttling caused by a faulting power supply.
  * They now run on one power supply instead of two.
* Additional logging was added to pin down `fs01` ZFS metadata slowdowns under heavy load.
* The Zenith systems are back online — now with 10G interfaces!

---

## 🎄 Neuromorphic and Experimental Computing Laboratory, TRC

* The new lab space enables hands-on experimental research at the intersection of three main areas and their overlaps:
  * Experimental computing server and network infrastructure (ExCL)
  * Future computing hands-on testbeds (neuromorphic, analog, and edge)
  * Robotics
* The overlaps cover the edge–cloud continuum, smart labs, embodied intelligence, and automated labs of the future.
* We made it by Christmas!

---

## 🤖 Claude/Codex HPC Tooling Improvements

Agent tooling for the ExCL environment has been updated (full details in Slack).

* Claude/Codex-HPC temporary storage is now mounted on scratch instead of in home.
* No-Slurm mode is now the default, with strengthened sandboxing around Slurm commands.
  * An additional environment variable also runs the Slurm jobs in the sandbox.
* Working-directory paths are preserved to improve Claude/Codex memory and tool behavior.
* Codex-HPC bubblewrap sandboxing inside the container has been fixed.
* See [Claude Code and Codex](https://docs.excl.ornl.gov/quick-start-guides/claude-code) in the ExCL User Docs for documentation.

---

## 📅 ExCL Calendar

* Meeting and outage information will be posted to the ExCL event calendar, which automatically sends to the excl-users mailing list and the appropriate Slack channels.
* We suggest subscribing to the [ExCL web calendar](https://excl.groups.io/g/users/calendar) so you are notified of events — click **Subscribe to Calendar**.

---

## 💬 Questions / Projects / Comments / Discussions

* Slurm: exclusive vs. shared access — possibly at night
  * Policy issue to be sorted, specifically with respect to exclusive scheduling and LLM run scheduling
  * Possible Slurm quota issues, and the best approach for time bounding
* Stack your jobs in the queue to make the most of your fair-share priority.

---

## 📌 Summary

December's meeting focused on the Slurm-exclusive rollout: every user now has a Slurm account, fair-share priority decides who goes first when jobs compete (with GPUs and the most popular systems weighted more heavily), and `hudson` now has its own partitions. It also highlighted new Slurm conveniences such as GPU clock locking, a paper-deadline QOS, and the `savail` command; recapped system maintenance including the Groq redeployment, `maxwell` driver fixes, and the return of the Zenith systems; introduced the new Neuromorphic and Experimental Computing Laboratory at the TRC; and covered improvements to the Claude/Codex HPC agent tooling and a reminder to subscribe to the ExCL calendar.
