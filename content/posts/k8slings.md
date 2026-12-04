+++
date = '2026-12-04T07:00:00+02:00'
draft = false
title = 'k8slings: learn Kubernetes by fixing broken manifests'
description = 'A Rustlings-style course for Kubernetes: small broken manifests, a local kind cluster, and a CLI that tells you when you got it right.'
tags = ['kubernetes', 'go', 'learning', 'cli']
+++

I built [k8slings](https://github.com/cleonte/k8slings), a small CLI that teaches Kubernetes the way [rustlings](https://github.com/rust-lang/rustlings) teaches Rust: you get a broken file, you fix it, and the tool tells you when you are done.

## How it works

Each exercise is a manifest that is broken in one small way. Edit it until `k8slings` is happy, delete the `# I AM NOT DONE` line, and move on. Every exercise comes with a short lesson, a hint, and a link to the Kubernetes docs.

There are about 150 exercises in 26 topics: Pods, labels and selectors, Deployments and rollouts, Services, probes, quotas, Jobs, volumes, scheduling, Helm charts, RBAC, network policies, and a capstone where you debug a broken stack.

## Different kinds of exercises

- **Manifest exercises** run offline. Your YAML is validated against the Kubernetes schema, so a misspelled `contianers:` gets a readable error.
- **Cluster exercises** run on a local [kind](https://kind.sigs.k8s.io/) cluster that k8slings creates and owns. They check what really happens: does the rollout finish, does the Service have endpoints, does the network policy keep the intruder out.
- **Fix exercises** break the cluster on purpose and hand you a ticket, like a real incident. You repair it with `kubectl`, and the check turns green by itself.
- **Query exercises** ask you to write a `kubectl` command (`jsonpath`, `custom-columns`, sorting) and compare its output against the expected one.

The cluster has its own kubeconfig, so your `~/.kube/config` is never touched.

## Try it

```sh
brew install cleonte/tap/k8slings   # or: go install github.com/cleonte/k8slings/k8slings@latest

k8slings init
cd k8slings-exercises
k8slings watch
```

`watch` re-checks the current exercise every time you save. For the cluster exercises, run `k8slings cluster up` once first (needs Docker, kind and kubectl; `k8slings doctor` checks all of it).

It is young and still growing: more troubleshooting exercises, Kustomize, and Ingress/Gateway API are on the [roadmap](https://github.com/cleonte/k8slings/blob/main/ROADMAP.md). Feedback and new exercises are welcome on [GitHub](https://github.com/cleonte/k8slings).
