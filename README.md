# Hanoi House Price Prediction

Group 11 | Data Science | Hanoi University of Science and Technology

[Read the report (PDF)](main.pdf)

We compare six regression models for predicting asking prices in Hanoi using listings from 2020 and 2026. We test whether adding eight spatial features improves predictions over a baseline of 33 features.

## Build the report

Install TeX Live with Vietnamese language support and latexmk. From the repository root, run

~~~sh
latexmk -pdf main.tex
~~~

The build uses pdfLaTeX and writes the report to `main.pdf`. The cover is in `Content/Cover.tex` and the figures are in `Image/`. All figures are included, so building the report requires no datasets or Python scripts.
