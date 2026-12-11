---
layout: post
title: "DistInf: Running an LLM Across a Ring of xv6 Machines"
date: "2026-12-11"
author: hijab-eijaz
category: "Operating Systems"
tags: ["xv6", "RISC-V", "Distributed Systems", "Security", "Networking", "Pipeline Parallelism"]
excerpt: "Splitting a transformer across a ring of hardened xv6-riscv machines: pipeline-parallel inference over RPC, a threat model where any worker might be malicious, and the networking bug that kept everything silent."
math: false
---

* TOC
{:toc}

In our OS course, we pushed xv6 further than it was meant to go. We finished MIT's lab assignments, kept extending the kernel, and eventually got it running TinyStories50M. We stopped at the smallest model because, as we told ourselves, "xv6 couldn't hold more."

That limit stuck with us. Before this, we had split work across machines for our PDC project: distributed edge detection on Raspberry Pis (Syed Taha wrote about it [here]). Then summer came. We wanted to harden xv6's security, and to test that we needed a real application where lots of xv6 instances talk to each other. There was no single eureka moment. The pieces were already lying around, so we put them together: if one xv6 can't hold a bigger model, a few of them can share it.

That project became **DistInf**, a pipeline-parallel LLM inference system running on a hardened xv6-riscv kernel.

## How it works

The master boots first, then the workers. Each worker joins a ring with the master, and the master verifies every one of them before letting it in. Once the ring is up, a user connects to the master over a socket and sends a prompt.

The master passes the prompt around the ring over RPC. Each worker holds a slice of the transformer's layers. It applies those layers to the activation and passes the result to the next worker. When the last worker finishes, the activation goes back to the master, which turns it into the next token and sends it around the ring again. This repeats until we've generated as many tokens as were asked for.

While this happens, every worker sends heartbeats to the master. If a worker goes quiet, the master tears the cluster down, rebuilds the ring from the workers still alive, and restarts the prompt. It's simple fault tolerance, and we know it could be more elegant, but it works.

## Why RPC, and why security

DistInf didn't strictly need RPC. We wanted it anyway, because we weren't only building one application. We were upgrading xv6 so it could talk to other operating systems. The goal is a heterogeneous system, and once you have one, you're bringing in machines you don't fully know.

So our threat model is simple: **the master is yours, and any worker might be malicious.**

We added security at every layer of the stack and gave xv6 the kind of protections a normal computer has. Our favourite defence is capability probing. When a worker claims a certain amount of RAM, we check that it really has it. Without that check, a worker could exaggerate its memory, get assigned layers it can't hold, and stall the whole pipeline. The check has a limit, since it only holds up to a certain size, but below that limit no worker can lie its way into extra work.

## The bug that cost us two days

Hijab, who built the network stack, had written careful IP fragmentation code. It verified and reassembled every incoming fragment and skipped checks that weren't needed. She was happy with it.

Weeks later, we brought up the ring and ran tcpdump on QEMU's bridge. Complete silence.

Two days of debugging later, she found the cause: she had never written the *sending* half of IP fragmentation. Our own security checks were stopping every large payload from getting on or off the e1000 driver. The network was perfectly secure because nothing could leave it.

## Where it stands

DistInf now runs TinyStories110M, more than twice the size of the model we had treated as xv6's ceiling. It isn't fast, and we won't pretend it is. But only a small share of its runtime goes to security, which was the point we wanted to prove: a minimal OS can be hardened without the hardening becoming the bottleneck.

## What's next

The attack we most want to solve is the quiet one. A worker that passes every check can still scramble the activations it forwards. The output is ruined, and nobody notices. The obvious fix is redundancy: run every layer twice and compare. We'd like to find something more elegant than that.

*DistInf is built by Hijab Ejaz, Syed Taha and Usman under the supervision of Prof. Dr. Salman Zaffar.*
