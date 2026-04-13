# Puzzles, Number Theory, and Particle Dynamics Simulation Library
Date: March 31, 2026

## Presentations

### Two Squares
Presented by **Joth**.
This presentation explores the number theory properties and proofs surrounding the sum of two squares.

[View Slides](https://github.com/tryggth/ptmath/blob/main/talk-docs/twosquares/TwoSquares_2.pdf)

---

### Particle Dynamics
Presented by **Louis LeGrand**.

This talk introduced a Python simulation library for constrained particle dynamics, built on the **Udwadia–Kalaba** framework. The central idea is to start from simple particle mechanics — where F=ma is all that is needed — and then impose complex behavior through explicit algebraic constraints, rather than deriving specialized equations from scratch for every scenario (rigid bodies, joints, contact, etc.).

**Key ideas from the talk:**

* **Why start from particles?** A single particle has no orientation or rotation: its ODE is simply ẋ = f(x,t), which Python's ODE solvers handle directly. Expanding to n particles keeps the same form.
* **The trouble with rigid bodies.** Traditional rigid-body dynamics requires tracking orientation (rotation matrices), angular velocity, and an inertia tensor. Coupled bodies with joints, contact, and friction make hand-derived equations fragile and hard to extend.
* **The Udwadia–Kalaba approach.** Constraints are written in acceleration form: A(x,ẋ,t)ẍ = b(x,ẋ,t). The framework yields an explicit constraint-force term using the Moore–Penrose pseudoinverse, with no Lagrange multipliers to solve separately. Constraints are modular and can be stacked freely.
* **Software structure.** The library exposes `Particle`, `Pusher` (gravity, drag, springs, motors, contact), and `Constraint` (fixed position, fixed distance, time-varying distance, general A*q̈=b laws) elements assembled into a `System` that integrates state forward in time.
* **Rigidity as an emergent property.** A rigid body is constructed by choosing a cloud of mass particles and adding fixed-distance constraints between every pair. The shape is preserved, and rotational dynamics — including principal-axis effects — emerge without any special-case Euler-angle equations.
* **Demonstrations shown:** simple pendulum, multi-pendulum, falling rigid pyramid with bounce, the **Dzhanibekov (tennis-racket) effect**, and an Astrojax model.
* **Ongoing work:** state-dependent constraints (slack/taught switching), a higher-level `RigidBody` type, and `ContactModel` abstractions for bounce, sticking, slipping, and compliant contact.

**Resources:**

* [View Slides](https://github.com/tryggth/ptmath/blob/main/talk-docs/particle-dynamics/ParticleDynamics.pdf)
* [ParticleDynamics on GitHub](https://github.com/lllegrand/ParticleDynamics)
