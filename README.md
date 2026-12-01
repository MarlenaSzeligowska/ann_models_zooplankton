# ann_models_zooplankton

# ANN modeling of key zooplanton species abundance

This repository contains code, data, and workflows for ANN modeling of key zooplanton species abundance. The project combines observational and remotely sensed environmental data with statistical and machine learning approaches to investigate ecosystem dynamics and environmental variability in Kongsfjorden and adjacent waters.

## Repository Structure

```
.
├── data/                  # Input datasets and model outputs
├── src/                   # Source code
├── requirements.txt       # Python package requirements
├── environment.yml        # Conda environment
├── README.md              # Project documentation
└── LICENSE                # License information
```

## Requirements

The project was developed in Python and uses packages specified in:

- `requirements.txt`
- `environment.yml`

### Create Environment (Conda)

```bash
conda env create -f environment.yml
conda activate <environment_name>
```

### Install Using pip

```bash
pip install -r requirements.txt
```

## Data

Input data are located in the `data/` directory.


## Running the Analysis

Activate the environment

```bash
conda activate <environment_name>
```

Launch Jupyter Notebook
After activating the environment, start Jupyter Notebook:

```bash
jupyter notebook
```
This will open a Jupyter interface in your default web browser.

Run the notebooks. Navigate to the notebook directory and open the desired notebook (.ipynb file).

Individual scripts can be executed separately depending on the selected species.

Example:

```bash
src/CAL_GLA.ipynb
src/CAL_FIN.ipynb
src/OITH_SIM.ipynb
```

## Output

The workflow generates:

- Processed datasets
- Model predictions
- Statistical summaries
- Figures and visualizations


## Reproducibility

The provided environment files allow reproduction of the computational environment used for analysis.

To reproduce the analysis:

1. Clone this repository.
2. Create the software environment.
3. Place required datasets in the `data/` directory.
4. Run the analysis scripts in the order described above.
5. Compare outputs with provided results.

## Citation

If you use this repository in your research, please cite:

```text
Marlena Szeligowska, Paweł Twardowski, Marta Głuchowska, Mateusz Ormańczyk, Weronika Patuła, Anna Olszewska, Allison Bailey, Anette Wold, Sławomir Kwaśniewski. 2026.
Effects of ecosystem reorganization on summer abundance trajectories of key copepods across Kongsfjorden and adjacent waters (1996-2024)

```

## License

This project is distributed under the 