# Unraveling design principles of protein landscapes in Photosynthetic membranes in plant chloroplasts
## Ashraf Mohamed, Yuval Garty, Olivia Ou Min Oung, Sujith Puthiyaveetil, Kajwal K. Patra, Andrea Tagliabue, Steven Lenhert, Dana Charuvi, Reinat Nevo, Helmut Kirchhoff, Doran I. G. B. Raccah,

This repository contains the data and supplementary files accompanying the manuscript published in Science Advances: "Protein Landscape" (Ashraf et al.).

## Repository Structure

The data is organized according to the main text figures and tables, as well as supplementary information (SI) figures and tables.

```
.
├── Figures/                                           # Data for main and SI figures
└── Tables/                                            # Data for main and SI tables
```

---

## Figures Directory

Contains simulation results, raw experimental data, and processed data for all main text and supplementary figures.

### Main Text Figures

#### `Figures/Fig.1/`
- **Content**: Raw experimental data
- **File Format**: `.xlsx` (Microsoft Excel)
- **Files**: 
  - `Raw data ALL.xlsx` - Consolidated raw experimental measurements as follows: 
    - Sheet 1 [EFs and AFM]: 
      - EFs particle density, leaves
      - AFM particle density, isolated grana
    - Sheet 2 [Biochemical Data]:
      - Cytochrome data
      - LHCII and PSII data
      - BN PAGE Data
      - LHCII(in supercomplex)/PSII

#### `Figures/Fig.2/`
- **Content**: Simulation data for protein landscape analysis under different conditions
- **Subdirectories**:
  - `A/` - Panel A data - 3D clash function calculations for C2S2M2 protein pair
    - **File Format**: `.npy` (NumPy array)
  - `B/` - Panel B annealing data with multiple simulation scenarios:
    - `no_swapping_assume_c2s2/` - Simulations assuming C2S2 complex without protein swapping (5 iterations: iter0-4)
    - `no_swapping_assume_c2s2m2/` - Simulations assuming C2S2M2 complex without protein swapping (5 iterations: iter0-4)
        - `WDS_10131Results.npz` is the membrane file shown in the on-set figure
    - `swap_size_dependent/` - Biochemical membrane model with size-dependent protein swapping simulations (5 iterations: iter0-4)
    - `swapping_biochem_noC2/` - Biochemical membrane model without C2 supercomplex with size-dependent protein swapping simulations (5 iterations: iter0-4)
    - **File Format**: `.npz` files in each iteration directory (NumPy compressed arrays)
    - **Data Keys used**:  
      - 'list_u_tot': evolution for the total membrane potential (number of clashes)
      - 'list_kBT': list of kBT
  - `C/` - Panel C data - cumulative values dictionary for different simulation scenarios and experimental data
    - **File Format**: `.pkl` (Python pickle files)
    - **Data Keys used**:  no keys are needed
  - `D/` - Panel D data - six membrane files, each containing list of proteins with their center of mass location, type, and orientations
    - **File Format**: `.npz` files (NumPy compressed arrays)
    - **Data Keys used**: 
      - 'list_pos': list of center of mass positions of all proteins
      - 'list_R2_orient': list of the R2 orientaion of all proteins
      - 'list_protein_type': list with protein types
      - 'list_protein_area': list with all protein areas
      - 'membrane_size': size of the membrane
      - 'U_tot': membrane's total potential (total number of clashes within the memebrane) 
  - `E/` - Panel E data - dictionary containing the sizes of ['cytb6f', 'others']
    - **File Format**: `.pkl` (Python pickle file)
    - **Data Keys used**: no keys are needed

#### `Figures/Fig.3/`
- **Content**: Radial Distribution Function (RDF) and Nearest Neighbor Distribution Function (NNDF) analysis
- **Subdirectories**:
  - `A/` - Contains RDF/NNDF data dictionaries and membrane simulation snapshots for C2S2 model
    - **File Formats**: `.pkl` (RDF_NNDF_Data_Dict.pkl) and `.npz` (membrane snapshot)
    - **Data Keys used**:
      - level 1 keys are: ['WT Dark', 'c2s2']
      - level 2 keys are: ['data_name', 'bin_centers', 'rdf_min_size', 'mean_rdf', 'std_rdf', 'count', 'rdf_list', 'nndf_bin_centers', 'nndf_min_size', 'mean_nndf', 'std_nndf', 'nndf_list', 'rho_of_r_bin_centers', 'rho_of_r_min_size', 'mean_rho_of_r', 'std_rho_of_r', 'hist_rho_of_r', 'color', 'alpha', 'membrane_area', 'phi_list', 'delta_phi']
  - `B/` - Contains RDF/NNDF data dictionaries and membrane simulation snapshots for C2S2M2 model
    - **File Formats**: `.pkl` (RDF_NNDF_Data_Dict.pkl) and `.npz` (membrane snapshot)
    - **Data Keys used**: same as `A`
  - `C/` - Contains RDF/NNDF data dictionaries and membrane simulation snapshots for Biochemical mix model
    - **File Formats**: `.pkl` (RDF_NNDF_Data_Dict.pkl) and `.npz` (membrane snapshot)
    - **Data Keys used**: same as `A`
#### `Figures/Fig.4/`
- **Content**: Contains RDF/NNDF/NNADF data dictionaries for Biochemical mix model with more details
- **File Format**: `.pkl` (Python pickle file - RDF_NNDF_Data_Dict.pkl)
- **Data Keys used**: same as `Fig.3 A`

#### `Figures/Fig.5/`
- **Content**: Contains RDF/NNDF/NNADF data dictionaries for Biochemical mix with 50% cytb6f model
- **File Format**: `.pkl` (Python pickle file - RDF_NNDF_Data_Dict.pkl)
- **Description**: Processed radial and nearest neighbor distribution data
- **Data Keys used**: same as `Fig.3 A`

### Supplementary Figures

#### `Figures/Fig.S2 -- carton/`
- **Content**: empty as the figure is just a cartoon representations for structural illustrations

#### `Figures/Fig.S3 -- carton/`
- **Content**: empty as the figure is just a cartoon representations for structural illustrations

#### `Figures/Fig.S4/`
- **Content**: Additional simulation data
- **Subdirectories**:
  - `A/` - NNDF and RDF distributions for LHCII
    - **File Format**: `.pkl` (Python pickle file - RDF_NNDF_Data_Dict.pkl)
    - **Data Keys used**: same as `Fig.3 A`
  - `B/` - NNDF and RDF distributions for PSII
    - **File Format**: `.pkl` (Python pickle file - RDF_NNDF_Data_Dict.pkl)
    - **Data Keys used**: same as `Fig.3 A`

#### `Figures/Fig.S5-S6-S7/`
- **Content**: Combined data for supplementary figures 5, 6, and 7
- **File Format**: `.pkl` (Python pickle files)
- **Files**: Multiple `RDF_NNDF_Data_Dict*.pkl` files for different protein compositions:
  - `RDF_NNDF_Data_Dict_50percent_cytb6f_C2S2M2_C2S2_C2.pkl` - 50% cytb6f with mixed C2S2M2, C2S2, and C2
  - `RDF_NNDF_Data_Dict_C2S2.pkl` - C2S2 only
  - `RDF_NNDF_Data_Dict_C2S2M2.pkl` - C2S2M2 only
  - `RDF_NNDF_Data_Dict_C2S2M2_C2S2_C2.pkl` - Mixed C2S2M2, C2S2, and C2 compositions
- **Data Keys used**: same as `Fig.3 A`

#### `Figures/Fig.S8/`
- **Content**: Raw experimental data
- **File Format**: `.xlsx` (Microsoft Excel)
- **Files**:
  - `Raw data.xlsx` - Additional experimental representation for the BN PAGE gel measurements 

#### `Figures/Fig.S9 -- carton/`
- **Content**: empty as the Figure is just zoomed-in version from Fig. 1A 

---

## Tables Directory

Contains simulation results, structural files, and analysis data corresponding to manuscript tables.

### Main Text Tables

#### `Tables/Table.1/`
- **Content**: Models for different experimental membranes assuming different protein complex compositions
- **File Format**: `.npz` (NumPy compressed arrays - `WDS_*Results.npz` files)
- **Subdirectories**:
  - `Bio-Chem Mix/` - Biochemical mixture simulations (~50+ result files)
  - `No C2/` - Simulations without C2 complex
  - `No C2S2/` - Simulations without C2S2 complex
  - `No cyt b6f/` - Simulations without cytochrome b6f
- **Description**: Each file contains simulation outputs with protein locations, types, and orientations
- **Data Keys used**: Same as `Fig.2 D`
#### `Tables/Table.2 -- input parameters/`
- **Content**: Input parameters for simulations (currently empty - described in manuscript)

#### `Tables/Table.3/`
- **Content**: RDF and NNDF analysis data for different protein compositions
- **File Format**: `.pkl` (Python pickle files)
- **Files**:
  - `RDF_NNDF_Data_Dict_50percent_cytb6f_C2S2M2_C2S2_C2.pkl` - 50% cytb6f with mixed complexes
  - `RDF_NNDF_Data_Dict_C2S2.pkl` - C2S2 model
  - `RDF_NNDF_Data_Dict_C2S2M2.pkl` - C2S2M2 model
  - `RDF_NNDF_Data_Dict_C2S2M2_C2S2_C2.pkl` - Mixed complexes model
- **Data Keys used**: same as `Fig.3 A`

### Supplementary Tables

#### `Tables/Table.S1/`
- **Content**: Structural coordinates for photosynthetic proteins
- **File Format**: `.pdb` (Protein Data Bank format)
- **Files**: Structures from Orientations of Proteins in Membranes (OPM) database
  - `1rwt_lhcii_trimer_opm.pdb` - LHCII trimer structure
  - `5xnl_c2s2m2_alligned.pdb` - C2S2M2 supercomplex structure (aligned)
  - `6rqf_cytb6f_dimer_opm.pdb` - Cytochrome b6f dimer structure
  - `7oui_c2_opm.pdb` - C2 core complex structure
  - `7oui_c2s2_opm.pdb` - C2S2 supercomplex structure
- **Data Keys used**: no keys needed 

#### `Tables/Table.S2/`
- **Content**: Clash matrices for protein-protein interactions
- **File Format**: `.npy` (NumPy array format)
- **Files**: 15 files containing 3D clash data between all protein pairs:
  - `clash_3d_c2_c2.npy`, `clash_3d_c2_cytb6f.npy`, `clash_3d_c2_lhcii.npy`
  - `clash_3d_c2s2_c2.npy`, `clash_3d_c2s2_c2s2.npy`, `clash_3d_c2s2_cytb6f.npy`, `clash_3d_c2s2_lhcii.npy`
  - `clash_3d_c2s2m2_c2.npy`, `clash_3d_c2s2m2_c2s2.npy`, `clash_3d_c2s2m2_c2s2m2.npy`, `clash_3d_c2s2m2_cytb6f.npy`, `clash_3d_c2s2m2_lhcii.npy`
  - `clash_3d_cytb6f_cytb6f.npy`, `clash_3d_cytb6f_lhcii.npy`
  - `clash_3d_lhcii_lhcii.npy`
- **Data Keys used**: no keys needed 

#### `Tables/Table.S3 -- input parameters/`
- **Content**: Input parameters for supplementary simulations (currently empty - described in manuscript)

---

## File Formats

### Data Files
- **`.npz`** - NumPy compressed array format containing simulation results and membrane snapshots
- **`.npy`** - NumPy array format containing numerical data (clash matrices)
- **`.pkl`** - Python pickle format containing processed data dictionaries (RDF/NNDF)
- **`.xlsx`** - Microsoft Excel format for raw experimental data
- **`.pdb`** - Protein Data Bank format for 3D structural coordinates

### Naming Conventions
- **`WDS_*Results.npz`** - Well-defined system simulation results files
- **`RDF_NNDF_Data_Dict*.pkl`** - Radial and Nearest Neighbor Distribution Function data dictionaries
- **`clash_3d_*.npy`** - 3D clash matrices between protein pairs
- **`*_opm.pdb`** - Protein structures from Orientations of Proteins in Membranes database

---

## Protein Complexes

The data includes simulations and analysis of the following photosynthetic membrane protein complexes:

- **C2** - Photosystem II core complex (dimer)
- **C2S2** - Photosystem II-LHCII supercomplex (C2 + 2×PSII-LHCII)
- **C2S2M2** - Extended PSII-LHCII supercomplex (C2 + 2×PSII-LHCII + 2×LHCII)
- **cytb6f** - Cytochrome b6f complex
- **LHCII** - Light-harvesting complex II (trimer)

---

## Data Summary

- **Total simulation result files (`.npz`)**: ~190 files
- **Structural files (`.pdb`)**: 5 structures
- **Clash matrices (`.npy`)**: 15 matrices
- **Processed data dictionaries (`.pkl`)**: ~20 files
- **Raw experimental data (`.xlsx`)**: 2 files

---

## Usage Notes

1. **`.npz` files** can be loaded using NumPy in Python:
   ```python
   import numpy as np
   data = np.load('filename.npz')
   # Access arrays using data['key_name']
   ```

2. **`.pkl` files** can be loaded using pickle in Python:
   ```python
   import pickle
   with open('filename.pkl', 'rb') as f:
       data = pickle.load(f)
   ```

3. **`.pdb` files** can be visualized using molecular visualization software such as PyMOL, VMD, or Chimera, or processed using BioPython.

4. **`.npy` files** can be loaded using NumPy:
   ```python
   import numpy as np
   data = np.load('filename.npy')
   ```

---

## Contact

For questions about the data or methods, please refer to the corresponding author information in the manuscript.

---

## Additional Information

Detailed descriptions of simulation parameters, analysis methods, and data processing pipelines can be found in the Materials and Methods section of the main manuscript and Supplementary Information.

**Note**: Some directories marked "input parameters" may contain parameter descriptions within the manuscript tables rather than separate data files.

