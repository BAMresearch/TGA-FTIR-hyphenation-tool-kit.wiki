# TGA-FTIR-hyphenation-tool-kit
A Python package for handling hyphenated TGA and FTIR data, dedicated to be used in Jupyter Notebooks. Includes basic [plotting](https://github.com/BAMresearch/TGA-FTIR-hyphenation-tool-kit/wiki/class-TG_IR#34-tg_irplot) as well as as advanced [deconvolution](https://github.com/BAMresearch/TG_IR/wiki/Deconvolution) of FTIR data.

Visit the site on the [TG_IR](https://github.com/BAMresearch/TGA-FTIR-hyphenation-tool-kit/wiki/class-TG_IR) class for most information about the available methods and function parameters.

It is intended to be easily [adoptable](https://github.com/BAMresearch/TGA-FTIR-hyphenation-tool-kit/wiki/Adaptation) to different TGA devices.
As the coupling of TGA with evolved gas analysis, e.g. by FTIR, obtains several advantages automatization of data processing steps is also beneficial.
Therefore, automated [calibration](https://github.com/BAMresearch/TGA-FTIR-hyphenation-tool-kit/wiki/Calibration) of several standard measurements, e.g. of caclium oxalate monohydrate, is supported as well as typical [corrections](https://github.com/BAMresearch/TGA-FTIR-hyphenation-tool-kit/wiki/Correction-of-raw-data) of TGA and FTIR raw data by reference measurements.

# Setup
Requires [JupyterLab or Jupyter Notebook](https://jupyter.org/install.html).

Downloaded the code from the repository via "Download ZIP". Unpacking should yield the following folders and files in your working directory:
+ __TGA_FTIR_tools__ (the actual Python package)
+ __Templates and example Notebooks__
+ [Fitting_parameter.xlsx](https://github.com/BAMresearch/TGA-FTIR-hyphenation-tool-kit/wiki/Fitting_parameter)
+ LICENCE
+ README.md
+ [TGA_import_profiles.xlsx](https://github.com/BAMresearch/TGA-FTIR-hyphenation-tool-kit/wiki/Adaptation)
+ [settings.ini](https://github.com/BAMresearch/TGA-FTIR-hyphenation-tool-kit/wiki/Settings)

Copy a Jupyter Notebook from the folder _Templates and example Notebooks_ into the working directory and run this with Jupyter.


