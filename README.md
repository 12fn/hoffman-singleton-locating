# The locating chromatic numbers of the Hoffman–Singleton graph

## BLUF

G. Araujo-Pardo, N. Cordero-Michel, D. González-Moreno and C. Hernando, *Locating and neighbor-locating chromatic numbers of Moore cages of girth 5 and 6*, [arXiv:2612.25442v1, §5 item 4, p. 17](https://arxiv.org/pdf/2612.25442v1#page=17).

> 4. Find the exact value for $\chi_L(H)$ and $\chi_{NL}(H)$, where $H$ is the Hoffman-Singleton graph.

Araujo-Pardo, Cordero-Michel, González-Moreno and Hernando proved that the two numbers coincide and are either 6 or 7.
We exclude six colours by exhaustive search, so both numbers are **7**. This is a computer-assisted proof.
Lean 4 with Mathlib checks the graph facts, equivalence, bounds, witness, symmetry generators, relabelling and counting
lemmas. The exhaustive case replay runs outside Lean.

**Status** — Draft preprint, not peer reviewed; no human mathematician has checked the argument line by line.

## Main results

**Theorem 1.1.** For the Hoffman–Singleton graph $H$,

$$
\\boxed{\\chi_L(H)=\\chi_{NL}(H)=7}.
$$

In a proper colouring, the signature of a vertex consists of its colour and the set of colours on its neighbours.
Neighbour-location requires distinct signatures. Location requires distinct vectors of distances to the colour classes.
Since the diameter is two, each distance is 0 for the vertex's own colour, 1 for a neighbour's colour and 2 otherwise.
Thus the two tests agree.

With six colours, vertices of one class must have distinct five-bit rows recording which other colours are missing
from their neighbourhoods. Counting missing bits on every subset of columns restricts the possible class sizes
and missing-colour counts. The search uses symmetry for the first two classes and checks capacity bounds as it adds
the third and fourth. It then enumerates bipartitions of the remaining graph. Every surviving completion has a collision.

## Prior work

**Prior work (audited 19 December 2026).**

[Araujo-Pardo, Cordero-Michel, González-Moreno and Hernando](https://arxiv.org/pdf/2612.25442v1#page=5) (15 December 2026, Proposition 4 and Table 1) proved equality of the parameters and bounds of 6 and 7, including a seven-colouring. [TrureTuring](https://github.com/the-omega-institute/trureturing/issues/45802) (19 December) reported a six-colour attempt with one collision and no impossibility certificate. Our contribution is the unrestricted exclusion of six colours, forcing both values to equal 7.

The [dated search record](PRIOR.md) found no later arXiv version or earlier resolution of this item. This is a limited search of public sources, with possible indexing lag.

## Verification

The [paper](paper/paper.pdf) gives the full argument, the certificate format and the counts.
See also the [TeX source](paper/paper.tex), [working proof](proof.md), [investigation notes](NOTES.md) and [Lean correspondence](lean/faithfulness.md).

| Claim | Verification |
|---|---|
| Equivalence and bounds of 6 and 7 | Lean checks `same`, `bounds` and the Table 1 witness (`upper`). [check.py](code/check.py) checks [seven.txt](code/seven.txt) using neighbourhood sets and breadth-first distances. |
| Reduction and counting rules | Lean checks `exact_iff`, `generators_ok`, `relabel`, `cell_capacity`, `cell_price` and `profile_bound`. The [axiom report](lean/check.log) uses only `propext`, `Classical.choice` and `Quot.sound`. |
| Six-colour exclusion | [verify.cpp](code/verify.cpp), written separately from [exact.cpp](code/search/exact.cpp), reconstructs the search from the [case certificate](code/certificate/). The [replay](code/verification.log) covered 43 first-class orbits and 529,324 second cases. All 216,230,939 complete orientations tested had a repeated signature. |
| Negative tests | [All six](code/mutation.log) rejected the intended defect in the witness, permutation, case coverage or tally. |

The exclusion relies on the mathematical checking rules, checker implementation, compiler and hardware.
An [independent computational audit](code/audit-astra/AUDIT.md) used its own enumerator and checked CaDiCaL UNSAT
proofs with drat-trim. These certify batches of surviving cases. Coverage and translation to SAT still require
the audit's argument and code. The cube files and DRAT proofs (about 150 MB) are omitted.
The main checker requires neither a SAT solver nor a DRAT parser.

## Reproduce

Use Python 3 (standard library), GNU C++ with OpenMP and Bash. For Lean, put `lean` on `PATH` and export `FC` as
the absolute directory of an existing Lean 4.33.1 project with a `lean-toolchain` file and prebuilt Mathlib.
From the repository root, run `code/run_checks.sh` for the witness, mutations, Lean and full replay.
For Lean alone, run `lean/run.sh`.

To run the computational checks independently of Lean, start at the repository root.

```sh
cd code
export TMPDIR="$PWD" OMP_NUM_THREADS=4 OMP_THREAD_LIMIT=4
python3 check.py
g++ -std=c++20 -O3 -march=native -Wall -Wextra -fopenmp verify.cpp -o verify
python3 mutation.py
python3 compare_logs.py
./verify
```

Require exit code 0 and the final line `VERIFIED UNSAT for six colours` from the full replay. Case order may vary.
For a partial test, `./verify certificate 7` checks first-orbit coverage and case 07 only. The transcript comparison
checks saved totals against [search/full.log](code/search/full.log) and the case files. It cannot establish exclusion.
Run `./search/regenerate.sh` from `code/` to generate and compare a fresh certificate. For the separate audit,
follow its [regeneration commands](code/audit-astra/AUDIT.md#commands-and-timings).

Build the paper from the repository root with `tectonic paper/paper.tex`.

## AI-use disclosure

The proof, the programs and the Lean formalisation in this repository were produced by AI agents under the direction
of the author, Finnegan Norris. The paper was drafted by an AI agent. Verification rests on the Lean kernel for
the formalised parts and on the exhaustive checker for the six-colour exclusion. No human mathematician has checked
the argument line by line. The author takes responsibility for the content.

## How to cite

```bibtex
@misc{Norris2026HoffmanSingleton,
  author = {Finnegan Norris},
  title  = {The locating chromatic numbers of the {Hoffman--Singleton} graph},
  year   = {2026},
  note   = {Preprint draft, not peer reviewed}
}
```

See also [CITATION.cff](CITATION.cff). Please also cite Araujo-Pardo, Cordero-Michel, González-Moreno and Hernando
for the problem, equivalence, bounds and seven-colouring.

## License

Code, data and Lean sources are under the Apache License 2.0 ([LICENSE](LICENSE)).
Paper text in `paper/` is under CC BY 4.0 ([LICENSE-paper](LICENSE-paper)).
