# MATH 257 Project II Repository: Gaussian process imputation of multiple financial series

# Data
- Oil: [U.S. Energy Information Administration](https://www.eia.gov/dnav/pet/hist/RBRTEd.htm) who provide data under the U.S. Government Public Domain
- Gold: [Federal Reserve Bank of St.Louis](https://fred.stlouisfed.org/series/GOLDAMGBD228NLBM) who we could not find proper licensing information as the data was deleted from the provider but included in the author's github.
- NASDAQ: [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/?p=%5EIXIC) who provide data under the Yahoo Terms of Service
- USD: [Federal Reserve Bank of St.Louis](https://fred.stlouisfed.org/series/TWEXB) under Public Domain

## External Resources

The final report and code were written by \[Gia Thy Le, Charlin Duff, Kei Matsumoto\], but the following resources were used for preliminary research:

-   LLM-based chatbots (ex. ChatGPT Edu) strictly for searching for related documents and definitions.
-   Troubleshooting code for replication 

# Set up

Download the packages needed for the replication

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install torch==2.5.1 --index-url https://download.pytorch.org/whl/cpu
.venv\Scripts\python -m pip install --no-binary mogptk -r requirements.txt
.venv\Scripts\python -m ipykernel install --user --name math257-gp --display-name "Python (math257-gp)"
```

On macOS / Linux use `.venv/bin/python` instead of `.venv\Scripts\python`.

## Reproduce

1. **Results:** open `code/mogptk_gonu_example.ipynb` with the `math257-gp` kernel and run all cells
   (a few minutes on a laptop CPU). The last cell saves the figures to `output/figures/` and the tables
   (as LaTeX) to `output/tables/`.
2. **Slides:** Compile `slides/slides.tex` with any LaTeX distribution (MiKTeX, TeX Live),
   or upload `slides/` and `output/` together to Overleaf:

   ```powershell
   cd slides
   latexmk -pdf slides.tex
   ```

## References

- T. de Wolff, A. Cuevas, F. Tobar. Gaussian process imputation of multiple financial series. _ICASSP 2020_, 8444–8448.
- T. de Wolff, A. Cuevas, F. Tobar. MOGPTK: The multi-output Gaussian process toolkit. _Neurocomputing_ 424 (2021), 49–53.
