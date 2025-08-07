# Parameter Sweeps for Systems Biology Models

## Overview

This project provides a framework for performing parameter sweeps of systems biology models, with a specific focus on the [COPASI](http://copasi.org/) software. The main goal is to allow users to define a parameter space, run simulations for each combination of parameters, and analyze the results.

The workflow is as follows:

1.  **Define a parameter sweep:** The user specifies a set of parameters and the values to be tested in a JSON file.
2.  **Generate the sweep space:** The `sweep.py` script generates all possible combinations of the specified parameters.
3.  **Run simulations:** For each parameter combination, the `runsweep.py` script modifies a COPASI model file (`.cps`), runs the simulation using the `CopasiSE` command-line executable, and saves the output.
4.  **Visualize results:** The `visualize.py` script generates plots (time-course, bar plots, etc.) from the simulation data.
5.  **Generate reports:** The `reports.py` script creates HTML reports containing the generated plots.

## How to Run

This project is written in Python 2.7. To run it, you will need to have Python 2.7, `virtualenv`, and the COPASI command-line tool installed.

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Set up a virtual environment:**
    ```bash
    virtualenv --python=python2.7 venv
    source venv/bin/activate
    ```

3.  **Install the required packages:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Download and install COPASI:**
    Download the appropriate version of COPASI for your operating system from the [COPASI releases page](https://github.com/copasi/COPASI/releases). Make sure that the `CopasiSE` executable is in your system's `PATH`.

5.  **Run a test:**
    To verify that the setup is correct, run the visualization script with the example sweep information file:
    ```bash
    python visualize.py Sweep_Information.json
    ```
    This will run a parameter sweep and generate plots and reports in the `figures` directory.

## Scripts

### `sweep.py`

This module is responsible for generating the parameter sweep space and for interacting with COPASI model files (`.cps`), which are XML-based.

*   `Generate_Sweeps(Rundata)`: Takes a dictionary defining the parameters and their values and returns a list of all possible parameter combinations.
*   `Generate_Xml(Xmlfile)`: Parses a `.cps` file and returns the XML root element.
*   `Get_Elem(root, XPathstr)` and `Set_Elem(elem, target, value)`: Helper functions for reading and writing values to the XML tree.
*   `SetCpsValues(root, parameter, conv=1.0)`: A higher-level function for setting a specific parameter's value in the COPASI file.

### `run.py`

This script contains functions for running a single COPASI simulation.

*   `OdeRun(input_cps)`: Calls the `CopasiSE` executable as a subprocess to run a simulation.
*   `Manage_Sweep(Runfile, Copasifile, SweepDataFile)`: Orchestrates a full parameter sweep, calling `OdeRun` for each parameter set.

### `runsweep.py`

This module defines the `RunSweep` class, which encapsulates the logic for a single run within a parameter sweep.

*   `RunSweep(inputfile, parameter, conv=1.0)`: The constructor takes the path to the COPASI file and a dictionary of parameters for the run.
*   `Change_Parameters()`: Modifies the COPASI file with the specified parameters.
*   `OdeRun()`: Executes the simulation.
*   `Get_Data()`: Parses the CSV output from the simulation.
*   `Cleanup()`: Removes temporary files.

### `visualize.py`

This script uses `matplotlib` to generate plots from the sweep results.

*   `PlotSweep` class: Manages the plotting process.
*   `timecourse(...)`, `barplot(...)`, `barsubplot(...)`: Functions for creating different types of plots.
*   The script can save plots as image files (`.png`, `.eps`) and also as pickled Python objects for later use.

### `reports.py`

This module generates HTML reports from the pickled plot data created by `visualize.py`.

*   `Time_Intervals(Picklefile, ...)`: Generates a report showing plots for different time intervals.
*   `Compare_Models(Picklefile1, Picklefile2, ...)`: Generates a report comparing the results from two different models or sweep runs.

## Input File Format

The parameter sweep is defined in a JSON file (e.g., `Sweep_Information.json`). This file specifies the COPASI model to use, the parameters to sweep, and the plots to generate.

Here is an example of the structure of the input JSON file:

```json
{
  "Copasifile": "cpsfiles/ErbB4-JAK2-STAT5_Base.cps",
  "sweep_id": "new_model",
  "conv": 6022141790000000,
  "end_times": [12, 24, 48],
  "plot_param": ["pSTATn-Nucleus", "SOCS-Cytoplasm"],
  "sweep_info": {
    "Nrg": {
      "Paramtype": "Initial Species Values",
      "substitute": {
        "compartment": "Cytoplasm",
        "species": "Nrg"
      },
      "value": [0.001, 0.01, 0.1, 1],
      "control": 0
    }
  }
}
```

*   `Copasifile`: Path to the base COPASI model file.
*   `sweep_id`: A unique identifier for this sweep.
*   `conv`: A conversion factor (if needed).
*   `end_times`: A list of time points (in hours) for analysis.
*   `plot_param`: A list of species to plot.
*   `sweep_info`: A dictionary where each key is a parameter to be swept. The value is an object containing:
    *   `Paramtype`: The type of parameter in COPASI (e.g., "Initial Species Values").
    *   `substitute`: A dictionary specifying the exact location of the parameter in the model.
    *   `value`: A list of values to be tested for this parameter.
    *   `control`: The control value for this parameter.
