# US Business Licenses 2026 Python Toolkit

Zero dependency Python lookup CLI for 5,000 active US municipal business licenses (CC BY 4.0 data, MIT code). Full catalog at specstream.ai/data/business-licenses.

Updated December 6, 2026. Published by [SpecStream](https://specstream.ai), the live web data engine.

## Quick start

Search the bundled 100 row preview immediately (Python 3.9+, standard library only):

```bash
python3 lookup.py --query "LLC" --limit 5
```

Stream and filter the full 5,000 row zero PII sample directly from Hugging Face:

```bash
python3 lookup.py --remote --query "LLC" --limit 10 --json
```

## Schema (14 columns)

`Issued`, `Place`, `Business name`, `Legal name`, `License type`, `Category`, `Address`, `City`, `ZIP`, `License number`, `Status`, `Neighborhood`, `Employees`, `Source`

All open sample rows pass strict zero PII validation (0 email addresses, 0 phone numbers).

## Cross platform mirrors and full live catalog

* **Full live web directory and CSV downloads:** [https://specstream.ai/data/business-licenses](https://specstream.ai/data/business-licenses)
* **Hugging Face (5,000 rows, CC BY 4.0):** [huggingface.co/datasets/SpecStreamAI/us-business-licenses-2026](https://huggingface.co/datasets/SpecStreamAI/us-business-licenses-2026)
* **Kaggle (5,000 rows, CC BY 4.0):** [kaggle.com/datasets/specstream/us-business-licenses-2026](https://www.kaggle.com/datasets/specstream/us-business-licenses-2026)
* **Live Search and Extract API ($2 free credit, no card):** [specstream.ai/signup](https://specstream.ai/signup)

## License

* Python lookup code (`lookup.py`): MIT License
* Dataset samples (`sample_preview.csv` and full 5,000 row CSV on Hugging Face and Kaggle): CC BY 4.0 (attribution to SpecStream with link to https://specstream.ai/data/business-licenses)
