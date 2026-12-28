# Welcome

This repository hosts a script to seize Kaplan turbine runners. This script implements the sizing methodology as presented by Abeykoon & Hantsch [[1]](https://doi.org/10.11159/htff17.151), which is an adaption of the method presented in [[2]](https://doi.org/10.1007/978-3-8351-9035-1).

The standalone [AxialFlowRunnerSizing.ipynb](AxialFlowRunnerSizing.ipynb) notebook applies a separate low-head axial-flow reference-runner scaling method from Alexander, Giddens, and Fuller. It includes reference-runner recalculation checks, a 2D blade outline, and an optional schematic 3D view.

# Getting Started

For getting started right away I recommend launch [![Binder](http://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/GeorgFerdinandSchneider/KaplanTurbineRunnerSizingTool/main?filepath=script.ipynb), which allows you to use and edit the script from your browser in a few seconds.

The calculation script can also be statically inspected in your browser [script.ipynb](script.ipynb).

If you intend to edit the script, I recommend running it on your local machine. This involves setting up python on you local machine with the dependencies as stated in [environment.yml](environment.yml) file. For this purpose I recommend using [Anaconda environment management](https://www.anaconda.com/) and [Jupyter Notebooks](https://jupyter.org/) as described [here](https://towardsdatascience.com/how-to-set-up-anaconda-and-jupyter-notebook-the-right-way-de3b7623ea4a).

Locally, launch jupyter notebook using the following command and inspect the script mentioned above.

```bash
jupyter notebook
```

# Literature

[1] Abeykoon, C., & Hantsch, T. (2017). [Design and analysis of a Kaplan turbine runner wheel](https://doi.org/10.11159/htff17.151). Proceedings of the 3rd World Congress on Mechanical, Chemical, and Material Engineering (MCM'17) Rome, Italy, June 8–10, 2017 ISSN: 2369-8136 DOI: 10.11159/htff17.151

[2] K. Menny, [Strömungsmaschinen – Hydraulische und thermische Kraft- und Arbeitsmaschinen](https://doi.org/10.1007/978-3-8351-9035-1), Springer, Germany, 2006.

# License

This code is released under the permissive Apache License 2.0. See the [LICENSE](https://github.com/GeorgFerdinandSchneider/KaplanTurbineRunnerSizingTool/blob/main/LICENSE) file for more details.  
