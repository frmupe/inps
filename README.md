# README
This repository contains the input files used for the radiation dose estimations presented in the Supporting Information of the article:

**[Insert Title Here]**
*by [Author1], [Author2], et al.*

## File Descriptions

| File Name | Crystal ID | Description |
|-----------|------------|-------------|
| `XS1-9.5-first-dataset.txt` | **XS1-9.5** | Simulation for the S1 complete dataset strategy (two 45° wedges separated by a 45° gap). |
| `XS4-4.0-full-dataset.txt` | **XS4-4.0** | Simulation for a complete 360° data collection. |
| `XS4-9.5-full-dataset.txt` | **XS4-9.5** | Simulation for a complete 360° data collection. |
| `XS4-4.0-first-wedge.txt` | **XS4-4.0** | Simulation for a single 12° wedge (representing 1/30th of the full dataset). Used for dose-dependent analysis. |

## Usage

To run a simulation using RADDOSE-3D:

```bash
java -jar raddose3d.jar -i XS4-4.0-first-wedge.txt -p /path/to/pdb_or_files/
```
