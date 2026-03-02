
# Duration and OptoOverlap Analysis

This repository contains the Jupyter Notebook for "Duration and OptoOverlap Analysis," which explores various aspects of experimental data related to duration and optogenetic overlap.

## Table of Contents

- [Introduction](#introduction)
- [Input Data Description](#input-data-description)
- [How to View the Notebook](#how-to-view-the-notebook)
- [Dependencies](#dependencies)
- [Usage](#usage)
- [Results](#results)
- [Contributing](#contributing)
- [License](#license)

## Introduction

This project delves into the analysis of fly behavior and neural research conducted in the Stopfer Lab at NIH, specifically utilizing the [FLIC (Fly Liquid Interaction Counter) system](https://www.sablesys.com/products/classic-line/flic_drosophila_behavior_system/). The FLIC system provides a powerful platform for quantifying various aspects of fly locomotor activity, offering insights into complex behaviors, particularly those involving liquid interactions. This analysis focuses on understanding the duration of specific behaviors and how they are modulated by or overlap with optogenetic stimulation, a technique used to control neuronal activity with light. The research aims to contribute to our understanding of neural circuits underlying fly behavior, leveraging the precise control offered by optogenetics and the detailed behavioral phenotyping enabled by the FLIC system.

## Input Data Description

The analysis notebook relies on two main types of input files: a single Excel file containing aggregated experimental metadata and results, and raw DFM data files from the FLIC system.

### 1. Excel Metadata File

* **Purpose:** This Excel file serves as a central metadata table that summarizes key experimental parameters and aggregated behavioral data across various experiments. It is crucial for providing context and, importantly, includes paths to the corresponding raw DFM data files for individual experiments.
* **Filename:** `FLIC_rescue_raw data_date_Josh_11242024_real.xlsx`
* **Content:** This Excel file likely contains multiple sheets, each corresponding to different time segments or experimental conditions (as indicated by the names of the uploaded CSVs like "720-1440"). Each row within these sheets likely represents a specific experimental chamber or condition.
    * **Required/Key Columns:**
        * **Path to DFM File:** The first column (typically unnamed, but crucial) contains the file path to the raw DFM data file associated with that specific experimental entry (e.g., `~/Documents/Results/Behavior/FLIC/FLICData/Sa stimulation/Final dataset/Rescue/FLICMCU_06_21_2024_15_47_DFM3_Done`). The notebook uses these paths to locate and load the corresponding raw data.
        * `DFM`: Identifies the DFM machine or experimental setup.
        * `Chamber`: The specific chamber number within the DFM machine.
        * `Genotype`: The genetic background of the flies used in the experiment (e.g., "ROK, Gr93a>CsCh, cDNA rescue").
        * `Note`: Any additional experimental notes relevant to the particular experiment.
    * **Optional/Derived Columns:** These columns provide aggregated behavioral metrics or additional experimental parameters that may be used for specific analyses or filtering, but the core functionality of loading DFM data primarily relies on the required columns.
        * `Licks`, `Events`, `MeanDuration`, `MedDuration`, `MeanTimeBtw`, `MedTimeBtw`, `MeanInt`, `MedianInt`, `MinInt`, `MaxInt`, `OptoOn_sec`: Various metrics derived from the fly behavior, including lick counts, event numbers, and duration/intensity statistics.
        * `StartMin`, `EndMin`: Define time windows for the data.

### 2. DFM Raw Data Files

* **Purpose:** These files contain the high-resolution, raw time-series data collected directly from the FLIC system for individual experiments.
* **Filename Example:** `DFM1_0.csv`
* **Content:** These files include detailed timestamps and sensor readings. Columns typically include:
    * `Date`, `Time`, `MSec`, `Sample`: Detailed temporal information for each data point.
    * `W1` to `W12`: Readings from up to 12 individual wells/chambers of the FLIC system, likely representing liquid interaction counts or similar raw sensor data.
    * `Temp`, `Humid`, `LUX`, `VoltsIn`: Environmental data (temperature, humidity, light intensity, input voltage).
    * `Dark`, `OptoFreq`, `OptoPW`, `OptoCol1`, `OptoCol2`: Parameters related to optogenetic stimulation (e.g., optical frequency, pulse width, color of optical stimulation).
    * `Error`, `Index`: Additional diagnostic or indexing information.

### Proposed Folder Structure

To organize the project effectively and ensure the notebook can locate all necessary data, the following folder structure is recommended:


project\_root/
├── jupyter\_notebooks/
│   └── Duration\_and\_OptoOverlap\_Analysis.ipynb  (your original notebook file)
├── data/
│   ├── metadata/
│   │   └── FLIC\_rescue\_raw\_data\_date\_Josh\_11242024\_real.xlsx  (the single Excel file)
│   └── raw\_dfm\_data/
│       └── Sa stimulation/
│           └── Final dataset/
│               └── Rescue/
│                   ├── FLICMCU\_06\_21\_2024\_15\_47\_DFM3\_Done/  (This would be a directory for DFM files from a single run)
│                   │   └── DFM1\_0.csv  (An example raw DFM file)
│                   └── ... (other DFM data files, potentially organized in similar subdirectories as indicated by paths)
├── README.md
├── LICENSE
└── requirements.txt (recommended: listing Python dependencies)


This structure clearly separates notebooks from data and provides a consistent hierarchy for raw data files as indicated by the paths in your metadata. The notebook should use relative paths to access these data directories.

## How to View the Notebook

The primary notebook for this analysis is `Duration_and_OptoOverlap_Analysis.html`.

You can view this notebook directly on GitHub:

1.  Navigate to the `Duration_and_OptoOverlap_Analysis.html` file in this repository.
2.  GitHub will render the HTML content directly in your browser, allowing you to view the notebook's output, plots, and analysis.

Alternatively, if you prefer to interact with the original `.ipynb` file (if available in your repository), you would:

1.  Clone this repository to your local machine.
2.  Ensure you have Jupyter Notebook installed (`pip install jupyter`).
3.  Navigate to the repository directory in your terminal and run `jupyter notebook`.
4.  Open `Duration_and_OptoOverlap_Analysis.ipynb` (assuming you have the original .ipynb file) in your browser.

## Dependencies

To run the original Jupyter Notebook (if you have the `.ipynb` file), you would typically need the following Python libraries. Please ensure these are installed in your environment:

* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `scipy`
* `jupyter` (for running the notebook)
* Any other specific libraries used in the notebook (e.g., `levene` for Levene's test).

You can install these using pip:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

## Usage

The notebook is structured to walk through the data loading, preprocessing, analysis, and visualization steps. Users can execute cells sequentially to reproduce the results or modify parts for further exploration.

## Results

Key findings and visualizations are presented directly within the notebook. The HTML file provides a static view of these results.

## Contributing

Contributions are welcome\! If you find issues or have suggestions for improvements, please open an issue or submit a pull request.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

