# Euler Numbers E(n) — Factorization Database

**Live site: <https://hilbertfrank1285.github.io/euler-factordb/>**

This project tracks the prime factorisation of the Euler numbers E(n) for every
even n from 0 to 35,000. (The odd-index Euler numbers are zero.) The numbers grow
fast: E(35000) has 136,981 digits. So for nearly all of them only some factors are
known, and what is left over, the *cofactor*, is a composite number still waiting
to be split.

The Euler numbers (also called secant numbers) are the coefficients of the series
sech x = Σ Eₙ xⁿ / n!: 1, −1, 5, −61, 1385, … Their absolute values are
[OEIS A000364](https://oeis.org/A000364).

## What the site shows

For every E(n):

- the factors known so far, and who found them and when;
- the size of the remaining cofactor;
- what [FactorDB](https://factordb.com) knows about the number;
- the ECM and P±1 work already done on it;
- the runs that are most worth doing next, by the odds of finding a factor per
  hour of computer time.

Everything can be downloaded as CSV with **↓ Export CSV**.

## Helping: run ECM and send your results

Anyone can help, and nothing you do on the site changes the shared data until
the maintainer has checked it.

You need [GMP-ECM](https://gitlab.inria.fr/zimmerma/ecm) (`ecm`, or `ecm.exe` on
Windows) and a free GitHub account.

1. On the site, press **↓ Export ECM**. Say how much work you want and how many
   cores you have, and choose Windows or Linux. You get ready-to-run scripts and
   the numbers to run them on. Work the maintainer already has running is left
   out, so nobody does the same run twice.
2. Put the files in one folder with GMP-ECM and run the scripts. Each writes an
   `ecm_import_….txt` file with its results.
3. Press **🤝 Contribute results** and pick those files. The site checks them, asks
   for your name and a short note (what you ran, and on what hardware), and
   downloads a submission file. It also opens a pre-filled GitHub issue. Drag the
   file into the issue's last box and submit.

The maintainer reviews every submission. Every factor is checked against E(n),
and accepted work is credited with your name. A factor is its own proof. Curves
that found nothing are taken on trust, so please describe in your note what you
ran.

Factors found here are also reported to FactorDB.

## What is in this repository

| | |
|---|---|
| `index.html` | the whole site: one HTML file, served by GitHub Pages |
| `euler_values_A_B.json.gz` | the values \|E(n)\| for A ≤ n ≤ B: gzipped JSON, `{"n": "decimal digits", …}`. 31 files, about 530 MB |
| `euler_values_index.json` | the list of those files |
| `data/` | the site's records: what FactorDB said about each number, the factors found, and every ECM and P±1 run logged. Written by the site; the format may change |
| `.github/ISSUE_TEMPLATE/` | the issue form that **🤝 Contribute results** opens |

The value files are free to use for anything else. Each holds a plain map from n
to the decimal digits of |E(n)|.

## Thanks

- [GMP-ECM](https://gitlab.inria.fr/zimmerma/ecm), by Paul Zimmermann and others,
  does the factoring.
- [FactorDB](https://factordb.com) keeps the world's record of known factors.
