# README
This repository contains the input files used for the radiation dose estimations in the paper:

**[Insert Title Here]**

> by [Author1], [Author2], et al.

## File Descriptions

| File Name | Crystal ID | Description |
|-----------|------------|-------------|
| `XS1-9.5-first-dataset.txt` | **XS1-9.5** | For a complete dataset (two 45° wedges separated by a 45° gap). |
| `XS4-4.0-full-dataset.txt` | **XS4-4.0** | For a complete 360° data collection. |
| `XS4-9.5-full-dataset.txt` | **XS4-9.5** | For a complete 360° data collection. |
| `XS4-4.0-first-wedge.txt` | **XS4-4.0** | For a single 12° wedge (representing the first 1/30th of the full dataset). |

## Usage

To run:

```bash
java -jar /path/to/raddose3d.jar -i /path/to/input_file
```

where `input_file` is any of the files in this repository.
