# MATH 257 Project II: Gaussian process imputation of multiple financial series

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
