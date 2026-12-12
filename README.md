### Hi, I'm Joaquim

I build AI tools for finance, I work on open problems in math, and I study how LLM agents get numbers wrong. Economics and computer science student in Paris.

I'm building [Aptence](https://aptence.app): financial modeling tests for finance recruiting, graded automatically. Candidates build real DCF and LBO models in a browser spreadsheet, and the server grades them on scenarios they never saw. Interviewed at YC for W27; a tech investment bank is piloting it on its next analyst hiring round. Before that, I built [QuantAcademy](https://quantacademy.app) on my own, a finance interview prep platform with 5k users.

**Papers** (preprints, not refereed yet)

- [The plane PG(2,13) has no cap-4 blocking set: c(PG(2,13)) = 5](https://github.com/joaquimmj/erdos-1159/blob/main/paper/pg13/main.pdf), Erdős #1159, 2026
- [Blocking sets of small line intersection in PG(2,11) and PG(2,13): counting certificates, symmetry, and SAT reductions](https://github.com/joaquimmj/erdos-1159/blob/main/paper/paper.pdf), Erdős #1159, working notes, 2026
- [The real roots of the Rudin–Shapiro weight polynomials: proof of a conjecture of Doche and Mendès France](https://arxiv.org/abs/2612.15830), arXiv:2612.15830 [math.CO], 2026
- [Proofs and disproofs of conjectures in 509 OEIS entries](https://github.com/joaquimmj/oeis-conjectures/blob/main/paper/draft.pdf), 2026
- [Kimberling's discrepancy conjectures for morphic words](https://github.com/joaquimmj/oeis-conjectures/blob/main/conjectures/kimberling/paper/note.pdf), 2026
- [On Erdős Problem 939: computations, identities and obstructions](https://github.com/joaquimmj/erdos-939/blob/main/paper/erdos939.pdf), 2026
- [Certified values of extremal divisibility sequences attached to Erdős problems (#1062, #327)](https://github.com/joaquimmj/erdos-oeis-cells/blob/main/paper/paper.pdf), 2026
- [Filling the Gaps: How Often Do LLM Agents Misreport Figures When They Build Financial Models?](https://github.com/joaquimmj/deskstack/blob/main/bench/paper/deskstack-bench.pdf), 2026
- [Ten Minutes of Shared Listening: Label-Free Functional Alignment for Timing-Free MEG Word Decoding in New Subjects](https://github.com/joaquimmj/innervoice/blob/main/drafts/paper/main.pdf), 2026

**Math** (all preprints, not refereed yet)

- **OEIS** ([paper](https://github.com/joaquimmj/oeis-conjectures/blob/main/paper/draft.pdf), [code](https://github.com/joaquimmj/oeis-conjectures)): open conjectures settled in 509 OEIS entries (472 true, 29 false, the rest mixed), each re-checked by an independent program. Eight results are now published in the OEIS ([A284364](https://oeis.org/A284364), [A284365](https://oeis.org/A284365), [A284366](https://oeis.org/A284366), [A045671](https://oeis.org/A045671), [A045672](https://oeis.org/A045672), [A284677](https://oeis.org/A284677), [A347171](https://oeis.org/A347171), [A007820](https://oeis.org/A007820)), and one more is with the editors:
  - [A347171](https://oeis.org/A347171) ([arXiv:2612.15830](https://arxiv.org/abs/2612.15830)): the conjecture of Doche and Mendès France (2001) on the real roots of the Rudin–Shapiro polynomials is true, and all the roots are simple. The authors had checked it up to degree 200 but could not prove it. Published in the OEIS and on arXiv (math.CO).
  - [A007820](https://oeis.org/A007820): Bala's conjecture on Stirling numbers, (2n+1)² divides S(2(2n+1), 2n+1), is true. Published.
  - [A033485](https://oeis.org/A033485): Cloitre's constant for binary partitions is wrong; the limit is 2 log 2, not 1.64. With the editors.

  Also: a bound conjectured by Clark Kimberling fails, first at n = 2,977,771; Kimberling's conjecture on A045671 and A045672 holds, with the best possible bounds ([note](https://github.com/joaquimmj/oeis-conjectures/blob/main/conjectures/kimberling/paper/note.pdf)).
- **Erdős #1159** ([paper](https://github.com/joaquimmj/erdos-1159/blob/main/paper/pg13/main.pdf), [code](https://github.com/joaquimmj/erdos-1159)): is there a constant C such that every finite projective plane has a set of points meeting every line in 1 to C points? The question is still open, but its smallest open case is now settled: **c(PG(2,13)) = 5**, open since Illés and Pisinger (1997). No set of points of PG(2,13) meets every line in 1 to 4 points: exact certificates and two polynomial-method lemmas reduce the question to 24 cases, all refuted by DRAT/LRAT-checked computations (575,148 items checked by two independently written checkers in the largest route). Computer-assisted proof, not refereed yet. Also: the minimum such set of PG(2,11) has 21 points, so Klein's configuration is optimal; no plane quartic blocks every line for q = 11, 13, 17, 19, answering a question of Asgarli, Ghioca and Yip for 11, 13 and 17.
- **Erdős #901** ([code](https://github.com/joaquimmj/erdos901)), still open: certified search (CEGAR with ILP and SAT, DRAT proofs) for 6-uniform hypergraphs without Property B below 147 edges; none found, and the 147-edge Abbott–Moser construction is verified edge-critical.
- **Erdős #939** ([paper](https://github.com/joaquimmj/erdos-939/blob/main/paper/erdos939.pdf), [code](https://github.com/joaquimmj/erdos-939)), still open: no coprime 4-powerful solution of a + b = c up to 9·10^18, and none at all when every prime of abc is at most 53; for r = 5, only the two known solutions up to 10^22. The paper also classifies the Price-type polynomial identities for r = 5 with at most 5 non-free root incidences: none is rational.
- **New terms for Erdős problems** ([write-up](https://github.com/joaquimmj/erdos-oeis-cells/blob/main/paper/paper.md), [code](https://github.com/joaquimmj/erdos-oeis-cells)): 2,343 new terms of [A038372](https://oeis.org/A038372) (Erdős #1062, a(69) to a(2411)) and 183 of [A384927](https://oeis.org/A384927) (Erdős #327, a(5001) to a(5183)), each with a witness and, where needed, a SAT proof checked by drat-trim.

**Research**

[Filling the Gaps](https://github.com/joaquimmj/deskstack/blob/main/bench/paper/deskstack-bench.pdf) measures how often Claude misreports figures when it builds financial models. Across 300 runs on 50 companies, 3.5% of the figures it filed were wrong with web search alone, and 0 of 3,230 with data taken from the filings. Every flagged figure was checked by hand, the robustness test was pre-registered, and the [code and data](https://github.com/joaquimmj/deskstack/tree/main/bench) are public.

[Ten Minutes of Shared Listening](https://github.com/joaquimmj/innervoice/blob/main/drafts/paper/main.pdf) ([code](https://github.com/joaquimmj/innervoice)) decodes heard words from brain signals (MEG) for a person the decoder has never seen, one word window at a time so it can't read word timing. With 5 minutes of a new person's data and no word labels, a linear map fitted on the audio everyone heard adds 4.4 points of accuracy (24 of 28 subjects improve), more than supervised fine-tuning on the same minutes; with 10 minutes and fine-tuning on top, 32.0% balanced top-10 accuracy over 50 words (chance 20%). Controls, negative results and an independent replication of the timing shortcut are in the paper. Preprint, not peer reviewed.

**Projects**

- [deskstack](https://github.com/joaquimmj/deskstack): an AI deal team inside Claude. It builds the model, checks every number against the filings and flags what a human should review.
- [freeterminal](https://github.com/joaquimmj/freeterminal): free US and European financial data for Claude, with the source of every number. One URL to paste.
- [cellrush](https://github.com/joaquimmj/cellrush): Monkeytype for spreadsheets. Excel shortcuts against the clock, keyboard only.
- [gapscout](https://github.com/joaquimmj/gapscout): finds problems worth building from real complaints and real search demand.

**Contributions**

- [Univer](https://github.com/dream-num/univer) (24k stars): I tested 500+ of its Excel functions against LibreOffice. My [fix](https://github.com/dream-num/univer/pull/8203) for SORT and SORTBY reordering tied values is merged; a [fix](https://github.com/dream-num/univer/pull/8202) for a formula-engine crash on repeated range comparisons is in review.
- [Firecrawl](https://github.com/firecrawl/firecrawl) (YC S22, 200k stars): the crawler billed links to uppercase files like `.JPG` as pages. [Fix](https://github.com/firecrawl/firecrawl/pull/5750) in review.
- [TraceRoot](https://github.com/traceroot-ai/traceroot) (YC S25, 1.4k stars): five bugs in how it prices LLM calls ([issue](https://github.com/traceroot-ai/traceroot/issues/2937)). One [fix](https://github.com/traceroot-ai/traceroot/pull/2941) approved by the core team; another one was folded into the team's own fix.

Open to founding, growth and engineering roles at early-stage startups, full-time or internship, in SF or remote from Paris. Reach me on [LinkedIn](https://www.linkedin.com/in/joaquimmanjijung/).
