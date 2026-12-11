# tigerai-byok

Score your own target–indication pairs with TigerAI, using your own OpenAI API key (BYOK). Requests go through
the standard OpenAI API (results as they arrive) or, at half the price, through the OpenAI Batch API (results
within 24 hours).

TigerAI rates the causal human genetic evidence that a target (gene) is relevant to an indication (disease),
using GPT-5 and a structured evidence protocol (ICES). Each request is the one used for the GPT-5 assessments in
the TigerAI paper: the same prompt and output schema, model snapshot `gpt-5-2025-08-07`, reasoning effort `high`
and no tools. For a few pairs, or for pairs already assessed in the paper, use the web service at
<https://tigerai.bio/>.

## Install

Python 3.9 or later.

```bash
git clone https://github.com/gcb-hub/tigerai-byok.git
cd tigerai-byok
pip install .
export OPENAI_API_KEY=sk-...
```

## Use

1. Write your pairs to a TSV (or CSV) file with the columns `target` and `indication`:

   ```
   target	indication
   TNFSF13	IgA nephropathy
   CFH	IgA nephropathy
   PCSK9	Hypercholesterolemia
   ```

   Use approved gene symbols and disease names. Both are inserted into the prompt as written.

2. Check the cost (nothing is sent):

   ```bash
   tigerai-byok estimate pairs.tsv
   ```

3. Run:

   ```bash
   tigerai-byok run pairs.tsv --out runs/mine --max-usd 20
   ```

   This shows the estimate, asks for confirmation, sends the requests to the standard Responses API, eight at
   a time (`--workers`), and writes each result as it arrives. If it is interrupted, run
   `tigerai-byok run --out runs/mine --max-usd 20` to resume. A failed request is resent, up to three attempts
   in total.

   To pay half the price, add `--api batch`:

   ```bash
   tigerai-byok run pairs.tsv --out runs/cheap --max-usd 10 --api batch
   ```

   The requests then go to the OpenAI Batch API, which returns them within 24 hours (usually minutes to
   hours); the command waits and writes the results. A resumed run keeps the mode it started with, and
   `tigerai-byok status --out runs/cheap` checks a Batch run once. The request is the same in both modes; the
   paper's primary ("streaming") run used the standard API and its replication run the Batch API.

## Output

In the run directory:

- `results.tsv`: one row per pair with the verdict (Very Strong, Strong, Moderate, Weak or Insufficient), ICES,
  the four sub-scores (HGC, BIO_COH, FUNC_ANIMAL, CONSISTENCY), `supported` (ICES ≥ 4, that is Strong or Very
  Strong), token use and the model's integration summary.
- `raw/`: the full response for each pair, including the evidence items and the citations behind each score.

The citations are the model's own. `tigerai-byok verify` (below) checks them.

## Verify

`verify` runs the verification and adjudication workflow of the TigerAI paper, the same code as the web service,
on the results of a run:

1. Database tools look up every citation (PubMed, Crossref, doi.org, OpenAlex, OMIM, OLS, Reactome, HGNC and the
   Open Targets Platform), check that the record exists and concerns the target gene, and rebuild wrong numeric
   gene identifiers from the gene's HGNC record.
2. A condition agent identifies which disease the assessment actually addressed. When this differs from the
   indication, a judge agent compares the official MeSH definitions of the two terms. The judge is asked three
   times, and the assessment counts as addressing a different condition only if at least two answers say so.
3. A claim agent labels each claim against the abstracts and database entries retrieved for it (supported,
   partially supported, not supported, contradicted, not assessable).
4. Fixed rules adjudicate: the score changes only when the assessment addressed a different condition (ICES capped
   at 3.9, so at most Moderate); every other finding is a label on the citation or claim.

```bash
tigerai-byok verify --out runs/mine --max-usd 5
```

The agents are GPT-5 mini (`gpt-5-mini-2025-08-07`) on your key: about **$0.009 per pair** with the standard API (the
default; about a minute per pair) or $0.0045 with `--api batch` (resumable, usually minutes). On first
use it downloads the reference data (~50 MB, MeSH, HGNC, Reactome, MGI and ontology mappings; sources and licenses
in its README.txt) to `~/.cache/tigerai-byok/`; `tigerai-byok verify-data` does only that.

The condition check needs the indication's MeSH descriptor. Add a `mesh` column (e.g. `D005922`) to the pairs file,
or pass `--mesh file.tsv`; otherwise the indication name is matched to MeSH headings and entry terms, and pairs
without a match are verified without the condition check.

Optional keys (environment variables) for the database tools: `NCBI_API_KEY` (faster PubMed and MeSH lookups),
`OPENALEX_API_KEY` (abstracts for DOIs) and `OMIM_API_KEY` (OMIM entries; without it, OMIM citations are labelled
unverified). Lookups are cached for 30 days in `~/.cache/tigerai-byok/lookup_cache.sqlite`.

Outputs: `verification.tsv` (one row per pair: adjusted verdict and ICES, whether the score changed, the condition
check, citation counts verified / repaired / unverified / removed, human-genetics evidence level, claim counts,
agent calls and cost) and `verify/<pair>.json` (every claim and citation with its label and reason).

## Cost

At the default prices ($1.25 and $10 per 1M input and output tokens) a pair costs about **$0.132** with the
standard API and about $0.066 with the Batch API (50% discount; on average 3,343 input and 12,785 output
tokens). For example, 1,000 pairs cost about $132 with the standard API, and one disease against all 20,097
protein-coding genes about $2,650. `tigerai-byok estimate pairs.tsv --api batch` gives the Batch estimate. Output length varies, so the actual cost can differ. If OpenAI's prices change, pass
`--usd-per-m-input`, `--usd-per-m-output` and `--batch-discount`.

`--max-usd` is required. Spend is tracked from the token use the API reports, and nothing new is submitted once
the projected total would exceed the limit. `--dry-run` writes the request files without sending anything.

## Tests

```bash
python -m unittest discover -s tests -v
```

The tests make no API calls and no network requests. They check that the request equals the paper's request, run
the whole Batch cycle and the standard-API path against a fake client that replays stored GPT-5 responses, and verify four benchmark
assessments of the paper with stored lookups and agent answers (standard and Batch path); the labels must equal the
released ones. The verification tests need the reference data (`tigerai-byok verify-data`) and are skipped
without it.

## Citation

TigerAI: An AI-powered genetic evidence platform to support clinical development.
bioRxiv (2026). <https://doi.org/10.64898/2026.08.29.748046>

Paper code and data: <https://github.com/gcb-hub/TigerAI>

## License

MIT (see `LICENSE`).
