# solutions / e8-exterior-characters

Large files of the GENUS project
[solutions/projects/e8-exterior-characters](https://github.com/genus-collab/solutions/tree/main/projects/e8-exterior-characters)
(exterior powers of the adjoint representation of E8: the polynomials p_k with χ(∧^k e8) = p_k(χ₁, …, χ₈),
1 ≤ k ≤ 120, by modular interpolation). Release:
[`solutions/e8-exterior-characters/v1`](https://github.com/genus-collab/data/releases/tag/solutions/e8-exterior-characters/v1).

| Asset | Size | Contents |
|---|---|---|
| `e8-tables.tar.xz` | 145 MB (920 MB unpacked) | `results/DictFile.bin` (the 950 077 exponents of the support, 8 unsigned bytes each) and `results/SolFileE8.bin` (120 rows, k = 1, …, 120, of 950 077 signed little-endian 64-bit coefficients): the output of Stanage job 12607152, source hash `d97ae13097b59188` |

The members carry their paths relative to `code/` of the project, so the asset unpacks there:

```
gh release download solutions/e8-exterior-characters/v1 -R genus-collab/data -D dl
cp projects/solutions/e8-exterior-characters/SHA256SUMS dl/ && (cd dl && sha256sum -c SHA256SUMS)
cd <project>/code && tar -xJf <path>/dl/e8-tables.tar.xz
sha256sum -c <path>/projects/solutions/e8-exterior-characters/SHA256SUMS.contents
```

`SHA256SUMS` lists the asset; `SHA256SUMS.contents` lists the two files inside it (the same sums as
`code/results/SHA256SUMS` of the project). `code/results/ExteriorCharacters.wl` of the project reads them in
Mathematica.

Licence: CC0 1.0 (data). Credited to the GENUS collaboration.
