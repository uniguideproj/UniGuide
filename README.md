# UniGuide

UniGuide is an Arabic academic advising assistant that uses natural language processing (NLP), information retrieval, and rule-based academic advising to answer university-related questions.

## Requirements

- Google Colab
- Python 3
- GPU runtime (recommended)
- Internet connection for installing libraries and downloading pretrained models

The required libraries are installed automatically when running the notebook.

## Project Structure

```text
UniGuide/
├── UniGuide.ipynb
├── README.md
├── dataset/
│   ├── uniguide_1200.csv
│   ├── evidence_passages.csv
│   ├── course_prerequisites.csv
│   └── advising_60_synthetic_cases.csv
├── results_human_review/
│   └── human_review_results.csv
└── results_simple_gpu/
```

## How to Run

1. Open `UniGuide.ipynb` in Google Colab.
2. Go to **Runtime → Change runtime type** and select **T4 GPU**.
3. Download the `dataset` and `results_human_review` folders from this repository.
4. Upload both folders to the Google Colab Files panel, preserving their folder structure.
5. Ensure the folders are located at:

   ```text
   /content/dataset/
   /content/dataset/sources/
   /content/results_human_review/
   ```

6. Select **Runtime → Run all** to execute the notebook.

## Models and Methods

- TF-IDF with Logistic Regression
- AraBERT
- MARBERT
- BM25 retrieval
- BGE-M3 dense retrieval
- Hybrid retrieval
- Rule-based academic advising

## Results

The notebook automatically generates evaluation results, visualizations, and model checkpoints.

Results are saved in:

- GPU execution: `/content/results_simple_gpu/`
- CPU execution: `/content/results_final_cpu/`

The generated evaluation files include:

- `intent_results.csv`
- `retrieval_results.csv`
- `action_results.csv`
- `advising_results.csv`
- `intent_counts.png`
- `results_comparison.png`
- `results_comparison.pdf`

GPU execution is required for the full model comparison. CPU execution runs the baseline experiments.

**Note:** Google Colab storage is temporary. Download or save the generated results before disconnecting the runtime.
