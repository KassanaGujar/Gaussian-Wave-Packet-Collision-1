# Gaussian Wave Packet Collision

An animated simulation of two quantum wave packets moving toward each other and meeting at a potential barrier. It solves the time-dependent Schrödinger equation numerically.

## What you see

- **Blue / red:** real and imaginary parts of the combined wave function ψ(x, t)
- **Black:** probability density |ψ|²
- **Green dotted:** the barrier V(x) (height 2, between x = −1 and x = 1, drawn scaled)

One packet starts at x = −3 moving right and the other at x = +3 moving left. Where they overlap you see interference fringes, and the barrier reflects part of each packet and lets part tunnel through.

## The physics

Each packet is a normalized Gaussian times a plane wave:

- ψ₁ = exp(−(x + 3)² / 2σ²) · exp(+i k₀ x): starts left, moves right
- ψ₂ = exp(−(x − 3)² / 2σ²) · exp(−i k₀ x): starts right, moves left

with σ = 1 and k₀ = 2 (units where ħ = m = 1). The Schrödinger equation is linear, so the two-packet state is just the superposition ψ = ψ₁ + ψ₂.

It is evolved with the **split-step Fourier method** (dt = 0.01): half a potential step, a kinetic step in momentum space using an FFT, then another half potential step.

## Run it

Needs Python 3.9+.

```bash
pip install -r requirements.txt
python "Collision 1.py"
```

## Related

- [Gaussian-Wave-Packet-over-time](https://github.com/KassanaGujar/Gaussian-Wave-Packet-over-time): a single packet hitting a barrier, with comments explaining each step
