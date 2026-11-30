### Hi, I'm Joaquim

I build AI tools for finance, I work on open problems in math, and I study how LLM agents get numbers wrong. Economics and computer science student in Paris.

I'm building [Aptence](https://aptence.app): financial modeling tests for finance recruiting, graded automatically. Candidates build real DCF and LBO models in a browser spreadsheet, and the server grades them on scenarios they never saw. Interviewed at YC for W27; a tech investment bank is piloting it on its next analyst hiring round. Before that, I built [QuantAcademy](https://quantacademy.app) on my own, a finance interview prep platform with 5k users.

**Math**

- **OEIS** ([paper](https://github.com/joaquimmj/oeis-conjectures/blob/main/paper/draft.pdf), [code](https://github.com/joaquimmj/oeis-conjectures)): open conjectures settled in 496 OEIS entries (461 true, 26 false, the rest mixed or partial), each re-checked by an independent program; 335 of them are written up in the paper so far. Six results are now published in the OEIS ([A284364](https://oeis.org/A284364), [A284365](https://oeis.org/A284365), [A284366](https://oeis.org/A284366), [A045671](https://oeis.org/A045671), [A045672](https://oeis.org/A045672), [A284677](https://oeis.org/A284677)), and three more are with the editors:
  - [A347171](https://oeis.org/A347171): the conjecture of Doche and Mendès France (2001) on the real roots of the Rudin–Shapiro polynomials is true, and all the roots are simple. The authors had checked it up to degree 200 but could not prove it.
  - [A033485](https://oeis.org/A033485): Cloitre's constant for binary partitions is wrong; the limit is 2 log 2, not 1.64.
  - [A007820](https://oeis.org/A007820): Bala's conjecture on Stirling numbers, (2n+1)² divides S(2(2n+1), 2n+1), is true.

  Also: a bound conjectured by Clark Kimberling fails, first at n = 2,977,771; Kimberling's conjecture on A045671 and A045672 holds, with the best possible bounds. Not refereed yet.
- **New terms for Erdős problems** ([erdos-oeis-cells](https://github.com/joaquimmj/erdos-oeis-cells)): 59 new terms of [A038372](https://oeis.org/A038372) (Erdős #1062, a(69) to a(127)) and 15 of [A384927](https://oeis.org/A384927) (Erdős #327, a(5001) to a(5015)), each with a witness and a SAT proof checked by drat-trim.
- **Erdős #939** ([code](https://github.com/joaquimmj/erdos-939)), still open: no coprime 4-powerful solution of a + b = c up to 9·10^18, and none at all when every prime of abc is at most 53; for r = 5, only the two known solutions up to 10^22.
- **Erdős #1159** ([code](https://github.com/joaquimmj/erdos-1159)), still open: is there a blocking set of PG(2,13) meeting every line in at most 4 points? The question reduces to 37 SAT cases, now running with DRAT-checked proofs.
- **Erdős #901** ([code](https://github.com/joaquimmj/erdos901)), still open: certified search (CEGAR with ILP and SAT, DRAT proofs) for 6-uniform hypergraphs without Property B below 147 edges; none found, and the 147-edge Abbott–Moser construction is verified edge-critical.

**Research**

[Filling the Gaps](https://github.com/joaquimmj/deskstack/blob/main/bench/paper/deskstack-bench.pdf) measures how often Claude misreports figures when it builds financial models. Across 300 runs on 50 companies, 3.5% of the figures it filed were wrong with web search alone, and 0 of 3,230 with data taken from the filings. Every flagged figure was checked by hand, the robustness test was pre-registered, and the [code and data](https://github.com/joaquimmj/deskstack/tree/main/bench) are public.

[innervoice](https://github.com/joaquimmj/innervoice): decoding words from brain signals (MEG) for a person the model has never seen, with at most 10 minutes of calibration, on top of the open MEG-XL foundation model. On 28 never-seen subjects, a label-free alignment fitted on 5 minutes of shared listening beats supervised fine-tuning on the same 5 minutes (+4.4 vs +2.7 points top-10 accuracy), with controls; absolute accuracy is still low. Paper in preparation.

**Projects**

- [deskstack](https://github.com/joaquimmj/deskstack) (100+ stars): an AI deal team inside Claude. It builds the model, checks every number against the filings and flags what a human should review.
- [freeterminal](https://github.com/joaquimmj/freeterminal): free US and European financial data for Claude, with the source of every number. One URL to paste.
- [cellrush](https://github.com/joaquimmj/cellrush): Monkeytype for spreadsheets. Excel shortcuts against the clock, keyboard only.
- [gapscout](https://github.com/joaquimmj/gapscout): finds problems worth building from real complaints and real search demand.

**Contributions**

- [Univer](https://github.com/dream-num/univer) (24k stars): I tested 500+ of its Excel functions against LibreOffice. My [fix](https://github.com/dream-num/univer/pull/8203) for SORT and SORTBY reordering tied values is merged; a [fix](https://github.com/dream-num/univer/pull/8202) for a formula-engine crash on repeated range comparisons is in review.
- [Firecrawl](https://github.com/firecrawl/firecrawl) (YC S22, 200k stars): the crawler billed links to uppercase files like `.JPG` as pages. [Fix](https://github.com/firecrawl/firecrawl/pull/5750) in review.
- [TraceRoot](https://github.com/traceroot-ai/traceroot) (YC S25, 1.4k stars): five bugs in how it prices LLM calls ([issue](https://github.com/traceroot-ai/traceroot/issues/2937)). One [fix](https://github.com/traceroot-ai/traceroot/pull/2941) approved by the core team; another one was folded into the team's own fix.

Open to founding, growth and engineering roles at early-stage startups, full-time or internship, in SF or remote from Paris. Reach me on [LinkedIn](https://www.linkedin.com/in/joaquimmanjijung/).
