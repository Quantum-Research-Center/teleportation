# Quantum teleportation — a frontier map

An interactive map of what is known, partly known and still open about **quantum teleportation**:
the protocol and its variants, the physical platforms that have carried it out, the benchmarks and
no-go theorems that bound it, and its roles in quantum networks, computation and foundations.

Live site: https://quantumresearch.center/teleportation/

It follows the format of the sibling map
[quantumexperiments](https://github.com/Quantum-Research-Center/quantumexperiments). `index.html` has
two maps of the same nodes: a round map that places each one by branch and by the year of its earliest
source, and a status map that shows what is settled and what is open. Each node also has a generated
page with the problem, what is known, what is open, how the question got where it is, and research
directions to take next.

## Branches

| Branch | What it covers |
| --- | --- |
| **Protocols & variants** | Standard qubit teleportation, continuous-variable, qudit, port-based, probabilistic, controlled/multiparty, remote state preparation, multi-degree-of-freedom, composite, hybrid CV–DV and non-Gaussian teleportation |
| **Platforms & experiments** | Photons, NMR, trapped ions, atomic ensembles, superconducting circuits, NV centres, integrated photonics, solid-state memories, quantum dots, mechanical oscillators |
| **Resources & benchmarks** | The 2/3 and 1/2 classical benchmarks, teleportation versus Bell nonlocality, which entangled states are useful, the two-bit cost, purifying noisy resources |
| **Limits & no-go results** | The 50 % linear-optics Bell-measurement limit and ways around it, KLM, bound entanglement, the repeaterless (PLOB) bound, teleportation stretching, port-based convergence, finite squeezing |
| **Networks & long distance** | Entanglement swapping, repeaters, free-space and satellite links, metropolitan fibre, coexistence with classical traffic, multi-node networks, the quantum internet |
| **Computation & foundations** | Gate teleportation, measurement-based and fusion-based computation, magic-state injection, teleported gates and logical qubits, wormhole and energy teleportation, post-selected time travel, where the information goes |

## Statuses

| Mark | Status | Meaning |
| --- | --- | --- |
| ● | Established | Proved, derived or demonstrated, with a source |
| ◐ | Partial | Settled in some cases only |
| ◌ | Conjectured | Stated as a conjecture, not proved in general |
| ○ | Open | Posed as an unresolved question |
| ◇ | Claimed | A proposal or recent result, not yet independently confirmed (or contested) |
| ✕ | No-go | Shown impossible, or the naive statement is false |

Marks in colour (conjectured, open, claimed) are the frontier.

## Repository layout

```
index.html            the two maps, no libraries; its inline DATA is generated from claims.json
claims.json           papers and nodes: id, claim, label, status, branch, known, unknown, evidence, related
trajectories.json     per node: overview, dated steps (precursor → origin → … → where it stands), outlook
directions.json       per node: summary and research directions (theory, computation, experiment, synthesis)
build_problems.py     validates the data and generates problems/ and the map's DATA
problems/             generated pages — do not edit by hand
build_branches.py     lists the active git branches and their pages in branches/index.html
branches/             branches/index.html is generated; the pages of branch X go in branches/X/
assets/               the center's logo, icon and logo font
project.json          what this project says about itself on the center's research pages
questions.md          scratch list of questions not yet on the map
.github/workflows/    GitHub Pages deployment
```

## Building

Python 3 only, no dependencies:

```bash
python3 build_problems.py
```

It checks the data (valid statuses and branches, every paper key and related id resolves), then
rebuilds `problems/` from scratch and refreshes the data embedded in `index.html`. Open `index.html`
in a browser, or serve the folder (for example `python3 -m http.server`).

`python3 build_branches.py` refreshes the list of active branches from `origin`. The deployment runs it too.

## Adding or changing a node

1. Add any new sources to `papers` in `claims.json` (key, title, authors, year, venue, url, summary, short).
2. Add the node to `claims` with an `id` that is unique, one of the six branch keys
   (`protocols`, `platforms`, `resources`, `limits`, `networks`, `computation`) and one of the six statuses.
3. Add its trajectory to `trajectories.json` and its research directions to `directions.json`, keyed by the node id.
   Every node needs at least one paper, because the round map places it by year.
4. Run `python3 build_problems.py` and commit the data together with the regenerated files.

Statuses are judged from each source's abstract, results and outlook and from later work; nothing here
re-derives proofs or re-runs experiments. Research directions are suggestions, not results.

## Maths

Formulas and variables in the JSON files are TeX between `\\(` and `\\)` (the backslash is doubled in JSON), and MathJax sets them on every page. The build stops at maths outside TeX.

## Licence

See [LICENSE](LICENSE).
