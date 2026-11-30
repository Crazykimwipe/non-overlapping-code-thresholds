# 何文字あれば、いちばん単純な非重複符号が最適になるか

[閾値の論文](threshold.pdf) · [この版の DOI](https://doi.org/10.5281/zenodo.24690071) · [長さ7の独立ノート](length-seven/length-seven.pdf) · [長さ8の独立ノート](length-eight/length-eight.pdf) · [English](README.md)

## 関連論文

- [全語長での漸近構成](https://github.com/Crazykimwipe/non-overlapping-codes/blob/main/README.ja.md) · [版別 DOI](https://doi.org/10.5281/zenodo.24690063). 十分大きいすべての語長で、最適な先頭定数を達成する非重複符号を構成します。
- [正の対数補正](https://github.com/Crazykimwipe/non-overlapping-codes-second-order/blob/main/README.ja.md) · [版別 DOI](https://doi.org/10.5281/zenodo.24690069). アルファベットを固定し、極限密度に対して正の対数補正をもつ符号を構成します。

## 概要

使う文字を二つの集合 $I,J$ に分けます。先頭から $n-1$ 文字を $I$ から、最後の1文字を $J$ から取ると、ある符号語の先頭部分が、どの符号語の末尾部分とも一致しません。この単純な作り方で、可能な符号語数の最大にいつ届くでしょうか。

Chee は、符号長 $n$ を固定すれば文字の種類を増やすと必ず届くと証明し、「何文字から先なら毎回届くか」を問いとして残しました。この最小値を $q_0(n)$ と書きます。Wu–Peng は $q_0(n)=n^2/2+O(n)$ を示し、大きな反例を具体的に与えました。今回、**すべての符号長**で答えを決定しました。

$$
q_0(n)=\begin{cases}2,&2\le n\le4,\\(n-1)(\lfloor n/2\rfloor-1),&n\ge5.\end{cases}
$$

たとえば、長さ10なら文字数35で単純な構成を上回る符号があります。36文字以上では必ず単純な構成が最適です。$n\ge5$ で最後の例外は常に $q_0(n)-1$ です。途中の例外を長さごとにすべて列挙することは、Chee が別に挙げた問いです。[Chee の二つの問い・第 IV 節](https://arxiv.org/html/2611.28776v2#S4) · [Wu–Peng の原論文](https://doi.org/10.5281/zenodo.24590143)

長さ200以上では、もっと大きな反例があると仮定して、最初の文字分割を絞ります。改善の余地を2文字の語の割り当てに集約し、その最大利得を、最初の分割で文字を一つ移すだけで上回れることを示します。残る長さでは、有理数の不等式により無限に続く文字数をまとめて除外し、有限個の厳密な比較で証明を閉じます。

| 符号長 | 常に最適になる最小の文字数 | 単純な構成が負ける文字数のすべて |
| ---: | ---: | --- |
| 7 | **12** | 2、3、4、5、10、11 |
| 8 | **21** | 2、3、4、5、6、12、13、20 |

長さ8・20文字では、単純な構成の最大は **1,231,016,019** 語ですが、真の最大は **1,232,802,264** 語です。二つのノートは全例外の値と、それを実現する分割を記載しています。長さ7では全 **16,501,562** 組を調べるプログラムが本文に載っています。どちらの長さでも、文字数2〜6の最大値は先行研究です。[以前の数表](https://arxiv.org/pdf/2307.12593#page=18) · [先行研究との照合](prior-work.md)

Python 3.10 以降の標準ライブラリで有限部分を再計算できます。長さ9〜199については、別の不等式を使って59,401組を照合する独立な検証器も収録しました。

```sh
python check_threshold.py
python verify_bridge.py
python independent/finite_bridge.py
python length-seven/exhaustive.py
python length-eight/verify.py
python length-eight/crosscheck.py
```
