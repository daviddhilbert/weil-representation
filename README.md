# The Weil representation in algebraically closed valued fields

The paper [`paper/weil-representation.tex`](paper/weil-representation.tex)
([PDF](paper/weil-representation.pdf)), *The Weil representation of the symplectic group in
algebraically closed valued fields*, and a Lean 4 formalization of it, in progress.

The paper constructs, via motivic integration, the Weil representation of a central extension of
`Sp_2n` over an arbitrary base, with the Weil index, the normalized Weil indices, the motivic
analogues of the Hilbert symbol and of the Hasse invariant, the commuting actions of an orthogonal
group and of `SL_2`, and uniqueness through the relations with the Heisenberg operators. A first
sketch of the construction, for `SL_2`, was the last section of Yimu Yin, *Fourier transform of the
additive group in algebraically closed valued fields* ([arXiv:0903.1097v3](https://arxiv.org/abs/0903.1097v3)).
The present paper works over the revised version of that paper,
[Fourier-ACVF](https://github.com/daviddhilbert/Fourier-ACVF) (release `v1.0.0`), which formalizes
it and is the main dependency of this project: coefficient rings built from bounded, locally
constant definable sets, over the integration theory of *Integration in algebraically closed valued
fields* ([arXiv:0809.0473v2](https://arxiv.org/abs/0809.0473v2)), without a cross-section.

## Status

The paper is written. Nothing is formalized yet. The library `WeilRep` (entry point
`WeilRep.Library`) is in place.

## Building

Lean 4.35.0 and the dependency revision in `lakefile.toml`.

```sh
lake build
```

## Continuous integration

The workflow `.github/workflows/lean.yml` builds the project on every push to `main` and checks
with `verification/AxiomAudit.lean` that every theorem and definition of the library `WeilRep`
depends only on `propext`, `Classical.choice` and `Quot.sound` (so in particular uses no `sorry`).

## License

This repository, including the paper, is licensed under the
[Apache License, Version 2.0](LICENSE).
