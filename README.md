# The exact alphabet threshold for non-overlapping codes

[Threshold paper (PDF)](threshold.pdf) · [Version DOI](https://doi.org/10.5281/zenodo.24690071) · [Length seven (PDF)](length-seven/length-seven.pdf) · [Length eight (PDF)](length-eight/length-eight.pdf) · [日本語](README.ja.md)

## Companion papers

- [All-length construction](https://github.com/Crazykimwipe/non-overlapping-codes) · [Version DOI](https://doi.org/10.5281/zenodo.24690063). Constructs non-overlapping codes that attain the sharp leading constant at every sufficiently large word length.
- [Positive logarithmic correction](https://github.com/Crazykimwipe/non-overlapping-codes-second-order) · [Version DOI](https://doi.org/10.5281/zenodo.24690069). Gives an explicit construction with a positive logarithmic correction to the limiting density for fixed alphabets.

## Overview

How large must the alphabet be before an elementary code is always optimal? Split its letters into disjoint sets $I,J$. Take every length-$n$ word consisting of $n-1$ letters of $I$ followed by a letter of $J$. No nonempty proper prefix of one such word can equal a suffix of any other, including itself. The best size obtainable from this construction is $B_n(q)=\max_a a^{n-1}(q-a)$ on a $q$-letter alphabet.

Let $q_0(n)$ be the smallest threshold for which every $q\ge q_0(n)$ admits a maximum non-overlapping code of this form. Chee proved existence and asked for the least threshold at each length. Wu and Peng obtained $q_0(n)=n^2/2+O(n)$ and exhibited a large exception. We determine the threshold at **every length**:

$$
q_0(n)=\begin{cases}2,&2\le n\le4,\\(n-1)(\lfloor n/2\rfloor-1),&n\ge5.\end{cases}
$$

For $n\ge200$ a coefficient identity confines a putative larger exception to a one-parameter family. Shifting one alphabet symbol then beats the largest possible gain from that parameter. At smaller lengths, a rational inequality rules out whole infinite arithmetic progressions of alphabet sizes, leaving finitely many comparisons. For $n\ge5$ the formula identifies the last exceptional alphabet as $q_0(n)-1$. Which smaller alphabets are exceptional is a distinct question. [Chee's two questions, Section IV](https://arxiv.org/html/2611.28776v2#S4) · [Wu and Peng, archived paper and proofs](https://doi.org/10.5281/zenodo.24590143) · [Prior-work record](prior-work.md)

## Exact finite classifications

| Length | Least threshold | All exceptional alphabet sizes |
| ---: | ---: | --- |
| 7 | **12** | 2, 3, 4, 5, 10, 11 |
| 8 | **21** | 2, 3, 4, 5, 6, 12, 13, 20 |

For every alphabet omitted from its row, the exact maximum is $B_n(q)$. Each note includes the exceptional maxima, witnesses and a finite proof. At length seven the PDF prints the complete program for the unpruned enumeration of 16,501,562 pairs. At length eight, the last exception is $q=20$, where the optimum is **1,232,802,264** and $B_8(20)=1,231,016,019$. Earlier published tables contain the values for $2\le q\le6$ at both lengths. The earlier release contained an outline of the length-seven result. [Earlier finite tables, Table 1](https://arxiv.org/pdf/2307.12593#page=18) · [Length-seven outline](https://doi.org/10.5281/zenodo.24688725)

## Reproduction

Run from this directory with Python 3.10 or newer. All programs use the standard library and integer arithmetic for the finite comparisons.

```sh
python check_threshold.py
python verify_bridge.py
python independent/finite_bridge.py
python independent/residue_check.py
python length-seven/verify.py
python length-seven/exhaustive.py
python length-eight/verify.py
python length-eight/crosscheck.py
```

The proof for $n\ge200$ uses explicit inequalities. At lengths 5 through 199, the main verifier certifies 19,890 infinite residue classes using 21,183 exact tests. An independent implementation checks the same range with integer cross-products. A third calculation covers lengths 9 through 199 using one infinite alphabet tail per length and 59,401 intermediate pairs. The length-eight verifier covers all alphabets below the analytic bound $224$, using a strict rational comparison followed where needed by exact quadratic optimization. Its independent checker returns to the original partition recurrence for small cases.

To rebuild the PDFs with pdfLaTeX, compile `threshold.tex` in this directory and the two notes in their respective subdirectories. Each file needs two passes for references. Naoki Yoshida, an independent researcher, initiated and publishes the project. The papers acknowledge OpenAI Codex's work on the proofs, manuscripts and verification. These are research preprints.
