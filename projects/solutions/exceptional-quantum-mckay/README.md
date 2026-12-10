# solutions / exceptional-quantum-mckay

Large files of the GENUS project
[solutions/projects/exceptional-quantum-mckay](https://github.com/genus-collab/solutions/tree/main/projects/exceptional-quantum-mckay)
(the crepant resolution conjecture for C³/G, G ⊂ SO(3) of type E: Bryan–Gholampour and Iritani forms, and the
higher-genus lift). Release:
[`solutions/exceptional-quantum-mckay/v1`](https://github.com/genus-collab/data/releases/tag/solutions/exceptional-quantum-mckay/v1).

| Asset | Size | Contents |
|---|---|---|
| `e8-inputs.tar.xz` | 142 MB (919 MB unpacked) | `SolFileE8Red.bin`, `DictFileRed.bin`: the reduced E8 weight-orbit solution file and its dictionary, read by the E8 scripts of Sections 15 and 18 (`scripts/e8/`, `scripts/e8-iritani/`) |
| `scripts-package-data.tar.xz` | 81 MB (508 MB unpacked) | the `data/` folders of `scripts/e6-iritani/`, `scripts/e7-iritani/`, `scripts/e8-iritani/` and the package files over 5 MB of `scripts/data/`: inputs and stored original outputs of the Iritani packages |
| `scripts-bundles.tar` | 39 MB (39 MB unpacked) | the 17 Stanage job bundles cited in the text (`scripts/*.tar.gz`, already gzipped) and their companion files |
| `cluster.tar.xz` | 221 MB (484 MB unpacked) | `cluster/`: the Stanage copy-backs (job outputs and logs), deduplicated against `scripts/` and against their unpacked twins |
| `work-cited.tar.xz` | 311 MB (402 MB unpacked) | the cited records tarballs of `work/` (d0, d1, s210, s211) and the cited data folders (`work/e6i/data`, `work/eki/data`, `lr8d4`, `lr8d5`, `route2e7/cert7/tracker`, …) |

The members carry their paths relative to `code/` of the project, so every asset unpacks there:

```
gh release download solutions/exceptional-quantum-mckay/v1 -R genus-collab/data -D dl
cp projects/solutions/exceptional-quantum-mckay/SHA256SUMS dl/ && (cd dl && sha256sum -c SHA256SUMS)
cd <project>/code
for a in <path>/dl/*.tar.xz <path>/dl/*.tar; do tar -xf "$a"; done
sha256sum -c <path>/projects/solutions/exceptional-quantum-mckay/SHA256SUMS.contents
```

`SHA256SUMS` lists the five assets; `SHA256SUMS.contents` lists the 12 119 files inside them. The files are those of
the original project folder after the privacy scrub recorded in `code/SCRUB_RECORD.tsv` of the project.

Licence: CC0 1.0 (data). Credited to the GENUS collaboration.
