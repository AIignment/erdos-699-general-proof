---
id: "e699-frame-v"
type: step
program: "erdos-699-general-proof"
title: "Prove the uniform divisibility framework for all i"
kind: "think"
status: "verified"
weight: 50
downstream: 12
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/erdos-699-general-proof/#step-e699-frame-v"
tags:
  - agihome/step
  - agihome/program/erdos-699-general-proof
  - agihome/status/verified
---

# Prove the uniform divisibility framework for all i

Program: [[programs/erdos-699-general-proof/index|Erdős 699: one general proof]] · Status: `verified` · Kind: `think` · Weight: 50

## Statement

Prove for every i ≥ 1: if (n,i,j) is bad then V_i(n) divides gcd(C(j,i), C(n−j,i)), and V_i(n) ≥ C(n,i) / prod_{p<i} p^{floor(log_p n)}. Define the smooth defect s_i(n) = log(C(n,i)/V_i(n)) / log n. Give a short proof suitable for Lean.

## Dependencies

### Requires

- [[programs/erdos-699-general-proof/e699-lit-vdr|Verify van Doorn–Rocca's general reduction for Erdős 699]]

### Unlocks

- [[programs/erdos-699-general-proof/e699-frame-threshold|Find the smooth-defect threshold that kills every j uniformly]]

<!-- agihome:end -->

## Notes
