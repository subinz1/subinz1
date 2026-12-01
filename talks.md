# Talks

## PyTorch Conference North America 2026

**Scaling PyTorch's Compatibility Promise: A Tiered Cross-Repository CI Relay for Out-of-Tree Backends**  
*Presented by Subin George Malana & Jewel K M*

This lightning talk presents CRCR, the system that forwards PyTorch change
events to independently maintained backend CI and brings compatibility results
back to the PyTorch CI HUD. It covers the L1–L4 trust model, authenticated
callback flow, real-time pull-request validation, and scheduled nightly
reporting for hardware backends that need a lower-risk onboarding path.

The central idea is simple: downstream maintainers should discover a PyTorch
compatibility break while the upstream change is still actionable—not days
later during a release or manual bisection.

Related material:

- [📺 Watch the Lightning Talk Recording on YouTube](https://www.youtube.com/watch?v=cEOFqw0W_sU)
- [PyTorch Blog: Introducing Cross-Repository CI Relay](https://pytorch.org/blog/introducing-cross-repository-ci-relay-scalable-ci-for-pytorchs-out-of-tree-backends/)
- [PyTorch CI HUD CRCR View](https://hud.pytorch.org/crcr)
- [CRCR Design Mockups and Operator Docs](https://github.com/subinz1/CRCR)

