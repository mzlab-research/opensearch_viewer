# FragPipe Open Search Viewer

A lightweight, browser-based visualization tool for exploring **Open Search** results from [FragPipe/MSFragger](https://fragpipe.nesvilab.org/).

## 📖 What is "Open Search"? (什么是开放式搜索？)

In traditional "Closed Search" proteomics, we search for peptides assuming the precursor mass matches the theoretical mass within a very tight tolerance (e.g., 20 ppm). This works well for identifying known proteins but misses peptides with unexpected modifications.

**Open Search** (or Mass Tolerant Search) changes the game by allowing a huge precursor mass window (e.g., -150 to +500 Da). This enables the discovery of:
* **Biological PTMs**: Unknown phosphorylation, acetylation, methylation, etc.
* **Chemical Artifacts**: Modifications introduced during sample prep (e.g., over-alkylation, formylation).
* **Amino Acid Substitutions**: Single amino acid variants (SAAVs).

While tools like FragPipe (MSFragger) are incredibly fast at performing Open Searches, visualizing the results—specifically **where** these mass shifts occur on a protein sequence—can be challenging. That's where this viewer comes in.

## ✨ Features (功能特点)

* **Zero Installation**: Single HTML file. No Python, R, or backend server required. Runs entirely in your browser.
* **Privacy First**: All data processing happens locally on your machine. Your data is never uploaded to the cloud.
* **Interactive Visualization**:
    * Visualizes the full protein sequence.
    * **Highlights** amino acids with detected mass shifts (PTMs).
    * Shows peptide coverage maps.
* **Detailed Inspection**: Click on any modified residue to see supporting PSMs (Peptide-Spectrum Matches), Delta Mass values, and E-values.

## 🚀 Getting Started (如何使用)

### Prerequisites
* A modern web browser (Chrome, Edge, Firefox, Safari).
* FragPipe result files (generated from an Open Search workflow).

### Usage Steps

1.  **Download/Clone** this repository:
    ```bash
    git clone [https://github.com/your-username/opensearch_viewer.git](https://github.com/your-username/opensearch_viewer.git)
    ```
    *(Or simply download the ZIP file and extract it)*

2.  **Open the Viewer**:
    Double-click `opensearch_viewer.html` to open it in your web browser.

3.  **Load Data**:
    You will see a file upload panel. Select the following three files from your FragPipe output folder:
    * **protein.tsv**: Contains the list of identified proteins.
    * **psm.tsv**: Contains detailed peptide-spectrum matches and modification localization info.
    * **protein.fas** (or `.fasta`): The sequence database used for the search.

4.  **Explore**:
    * Click "开始分析" (Start Analysis).
    * Select a protein from the dropdown menu (sorted by PSM count).
    * **Yellow highlighted residues** indicate a modification. Click them to see exactly what mass shift (Delta Mass) occurred there!

## 📂 Demo Data (演示数据)

If you don't have your own data yet, you can test the viewer using the provided sample files in the `demo_data/` directory.

1.  Open `opensearch_viewer.html`.
2.  Upload `demo_data/protein.tsv`.
3.  Upload `demo_data/psm.tsv`.
4.  Upload `demo_data/protein.fas`.
5.  Select the protein **DPOL_THES9 (DNA polymerase)** to see examples of "Over-alkylation" (Carbamidomethylation on Lysine) and Amidine modifications.

## 🛠 File Requirements

This tool parses standard FragPipe output formats. Ensure your `psm.tsv` contains the following columns (standard in Philosopher reports):
* `Protein ID`
* `Peptide Sequence`
* `Protein Start`
* `Delta Mass`
* `MSFragger Localization` (Crucial for pinpointing modification sites)

## 🤝 Contributing

This is a simple tool built with HTML, Bootstrap 5, and PapaParse. Pull requests are welcome! If you find a bug or have a feature request, please open an issue.

## 📄 License

MIT License. Feel free to use and modify for your research.
