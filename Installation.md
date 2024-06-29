qPrimer Version: [v1.0.5](https://github.com/swu1019lab/qPrimer/releases/tag/v1.0.5)

## Dependencies
- [In-Silico PCR (isPcr)](): A tool for checking primer specificity
- Python 3.9+ and the following packages:
  - [biopython](https://biopython.org/): A set of tools for biological computation
  - [pandas](https://pandas.pydata.org/): A fast, powerful, flexible, and easy-to-use open-source data analysis and data manipulation library
  - [numpy](https://numpy.org/): The fundamental package for scientific computing with Python
  - [primer3-py](https://github.com/libnano/primer3-py): A Python wrapper for the Primer3 library
  - [jinja2](https://jinja.palletsprojects.com/): A fast, expressive, extensible templating engine

## Installation
# install the package from source
```shell
git clone https://github.com/swu1019lab/qPrimer.git
cd qPrimer
# install the package using build and pip commands
pip install build --user
python -m build
pip install dist/qprimer-1.0.4.tar.gz --user
```
