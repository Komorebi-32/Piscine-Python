*This project has been created as part of the 42 curriculum by bkaras-g.*

# Python Piscine

## Description

Exercises from the 42 Python Bootcamp, from the first script to image manipulation with NumPy and data analysis with pandas. The bootcamp has five modules. This repository holds the exercises I completed from four of them.

| Module | Topic | Exercises |
|---|---|---|
| `m00` | Python basics | Text and number utilities run from the command line (`exec.py`, `whois.py`, `count.py`, `operations.py`, `filterwords.py`), string formatting (`kata00` to `kata04`), an interactive cookbook (`recipe.py`), a Morse code encoder (`sos.py`) and a progress bar (`loading.py`) |
| `m01` | Object-oriented programming | A cookbook with `Book` and `Recipe` classes, and a small class hierarchy (`GotCharacter`, `Stark`) |
| `m03` | NumPy | `NumPyCreator` (arrays from lists, tuples, iterables or shapes), `ImageProcessor` (load and display PNG files) and `ScrapBooker` (crop and thin images) |
| `m04` | pandas | `FileLoader`, then `youngest_fellah`, which finds the youngest athletes of a given year in 120 years of Olympic results. Exercise 02 is unfinished |

## Instructions

You need Python 3 with NumPy, pandas and Matplotlib.

```bash
git clone https://github.com/Komorebi-32/Piscine-Python.git
cd Piscine-Python
python3 -m venv .venv && source .venv/bin/activate
pip install numpy pandas matplotlib
```

Run each script from its own folder, because the tests use relative paths:

```console
$ cd m00/ex08 && python3 sos.py SOS
... --- ...
$ cd ../ex04 && python3 operations.py 42 10
Sum:        52
Difference: 32
Product:    420
Quotient:   4.2
Remainder:  2
```

In `m01`, `m03` and `m04`, each exercise has a `test.py`.

The `m04` exercises need the file `athlete_events.csv`, placed in `m04/`. It is too large for this repository: download it from [Kaggle](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results).

## Resources

- [The Python tutorial](https://docs.python.org/3/tutorial/)
- [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html)
- [pandas: getting started](https://pandas.pydata.org/docs/getting_started/index.html)
- Subjects (PDF): [module 00](module00.pdf), [module 01](m01/module01.pdf), [module 03](m03/module03.pdf), [module 04](m04/module04.pdf)

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
