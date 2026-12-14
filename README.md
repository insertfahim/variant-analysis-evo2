# Evo 2 Variant Analysis

A web tool that scores single-nucleotide variants (SNVs) **zero-shot** with the [Evo 2](https://github.com/ArcInstitute/evo2) DNA language model and shows the scores next to the variants' [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) classifications.

![Variant Analysis Platform](thumbnail.png)

---

## What it does

1. **Gene search and browsing.** Find a gene (NCBI / NIH Clinical Tables), choose a genome assembly (hg19 or hg38), and view its sequence (UCSC Genome Browser API).
2. **Known variants.** Fetch ClinVar variants inside the gene's bounds, along with their clinical significance.
3. **Zero-shot scoring.** Score any SNV, either one you enter or a ClinVar variant, with Evo 2 and compare the prediction with ClinVar.

## Method

For a variant at position *p*:

1. Fetch an **8,192 bp reference window** centred on *p* from the UCSC API.
2. Build the variant window by substituting the alternative base at *p*.
3. Score both windows with **Evo 2 7B** (`evo2_7b`), using the model's sequence log-likelihood.
4. **Delta score** = LL(variant window) − LL(reference window). A more negative delta means the model finds the variant less likely, which suggests it is more disruptive.
5. Classify: delta below the threshold → *likely pathogenic*, otherwise → *likely benign*. Confidence is the distance from the threshold divided by the standard deviation of that class's delta scores, capped at 1.

Inference runs as a [Modal](https://modal.com/) class on an H100 GPU. The front end is Next.js / TypeScript.

### Calibration

The threshold comes from a **BRCA1 saturation genome editing dataset** (Findlay et al., *Nature* 2018), following Arc Institute's BRCA1 zero-shot example notebook:

- **Data:** the **first 500 variants** of the dataset (GRCh37/hg19, chr17). The variant classes are `LOF` vs `FUNC`/`INT`.
- **Threshold:** the point on the ROC curve that maximises TPR − FPR, giving −0.0009178519. This value is **hard-coded** in `analyze_variant`.
- **Confidence:** the per-class standard deviations of the delta scores from the same run.
- **To reproduce:** `modal run main.py::brca1_example`. This runs the calibration on an H100, prints the calibration parameters, and produces a plot of the delta-score distribution by class. The code computes AUROC but does not report it yet.

## Limitations

These matter for interpreting results:

- **Single-gene calibration.** The threshold and confidence values come from 500 BRCA1 variants but are applied to every gene. Delta scores are not on a calibrated scale across genes. Treat the labels outside BRCA1 as a rough ranking, not a clinical call.
- **Context length.** The tool scores an 8 kb window. It does not use Evo 2's full long-context capacity, which goes up to 1 Mb.
- **SNVs only.** It does not score indels, structural variants or multi-nucleotide changes.
- **Not validated for clinical use.** This is a research and educational tool. Nothing it outputs is a diagnosis.

## Roadmap

These are planned and not implemented yet:

- [ ] **Multi-gene calibration and benchmark.** Evaluate on ClinVar pathogenic/benign SNVs across many genes, report AUROC per gene and pooled, and calibrate the threshold per gene or per gene class.
- [ ] **Window-level score tracks.** Compute Evo 2 delta-score profiles along genomic regions as curves, as input for functional-data and anomaly-detection methods, and compare them with population-genetic diversity statistics.
- [ ] **Beyond SNVs.** Extend scoring to indels and duplications/deletions (structural variants).
- [ ] **Tests and reproducible notebooks.** Add these for the scoring and calibration code.

## Tech stack

| Layer | Tools |
|---|---|
| Front end | Next.js 15, TypeScript, Tailwind CSS, Radix UI |
| Back end | Python 3.11, Modal (H100), FastAPI request models |
| Model | Evo 2 7B (Arc Institute), StripedHyena 2 architecture |
| Data | UCSC Genome Browser API, NCBI / NIH Clinical Tables, ClinVar (E-utilities) |

## Setup

### Prerequisites

- Node.js 18+ and npm
- Python 3.11+
- A [Modal](https://modal.com/) account (an H100 is needed for Evo 2 7B)

### Back end (Modal)

```bash
cd evo2-backend
pip install -r requirements.txt
modal setup                         # authenticate
modal run main.py::brca1_example    # optional: reproduce the BRCA1 calibration
modal deploy main.py                # deploy the single-variant endpoint
```

### Front end

```bash
cd evo2-frontend
npm install
cp .env.example .env
# set NEXT_PUBLIC_ANALYZE_SINGLE_VARIANT_BASE_URL to your Modal endpoint
npm run dev
```

Useful scripts: `npm run check` (lint + type-check), `npm run build`, `npm run format:write`.

## Example request

```json
POST <modal-endpoint>
{
  "variant_position": 43119628,
  "alternative": "G",
  "genome": "hg38",
  "chromosome": "chr17"
}
```

The response contains `position`, `reference`, `alternative`, `delta_score`, `prediction` and `classification_confidence`.

## Project structure

```
variant-analysis-evo2/
├── evo2-backend/
│   ├── main.py            # Modal app: BRCA1 calibration + single-variant endpoint
│   └── requirements.txt
├── evo2-frontend/         # Next.js app (gene search, sequence viewer, ClinVar, variant scoring)
├── evo2.excalidraw        # architecture sketch
└── thumbnail.png
```

## Acknowledgments

- **Arc Institute:** for the Evo 2 model and the BRCA1 zero-shot example this tool's calibration follows.
- **Findlay et al. 2018:** for the BRCA1 saturation genome editing data.
- **NCBI ClinVar, UCSC Genome Browser, and NIH Clinical Tables:** for the public data APIs.

## Contact

**Fahim** · [@insertfahim](https://github.com/insertfahim) · faahim06@gmail.com

## License

Apache License 2.0. See [LICENSE.MD](LICENSE.MD).
