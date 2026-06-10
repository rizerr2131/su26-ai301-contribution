# Contribution README

## Status
Phase I Complete

## Phase I: Issue Selection

### Issue

https://github.com/sgl-project/sglang/issues/27682

### Why I Chose This Issue

I chose this issue because it sits right in the part of the stack I want to grow into: serving internals, KV-cache identity, and multimodal inference plumbing. The problem is that SGLang’s KVEvents do not expose `cache_salt` and multimodal identifiers in `extra_keys`, which means external cache-aware routers cannot reconstruct block identity from the event stream. This matters because it breaks prefix-cache-aware routing and makes SGLang harder to integrate cleanly with downstream serving infrastructure. I picked it because the scope looks bounded, the behavior is clearly defined, and it should teach me useful internals without turning into a giant refactor.

## Phase II: Reproduce & Plan

## Phase III: Implement & Test

## Phase IV: PR & Wrap-Up
