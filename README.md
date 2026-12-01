# aima-data [![license](https://img.shields.io/github/license/aimacode/aima-data)](LICENSE.md)

Data files for the algorithms of the book *[Artificial Intelligence: A Modern Approach](https://aima.cs.berkeley.edu)*.
The idea is that the same data files can be used with any of the implementations: `aima-java`, `aima-python`, `aima-lisp`, or eventually `aima-javascript`.

The data is divided into five types:

1. Range data for Robot Localization
2. Machine Learning data sets
3. English text
4. Logic problems
5. OpenStreetMap maps

We'll list the source files for each of the five:

## Range data for Robot Localization
```text
    ascii-robotdata1.log        The data
    ascii-robotdata1.txt        Description of the data
```

## Machine Learning Data Sets
```text
    iris.csv                        Data on different types of iris flowers
    orings.csv                      Data from O-rings on space shuttle missions
    restaurant.csv                  Restaurant example from the textbook
    zoo.csv                         Animals and their characteristics

    iris.txt                        Descriptions of the above files
    orings.txt
    zoo.txt

    MNIST/
        train-images-idx3-ubyte     60,000 training images
        train-labels-idx1-ubyte     60,000 labels for training images
        t10k-images-idx3-ubyte      10,000 testing images
        t10k-labels-idx1-ubyte      10,000 labels for testing images
        mnist.txt                   Description of MNIST files
```

## English text
```text
    MAN/
        *.txt               Various Unix "man page" entries
    EN-text/
        wordlist.txt        A list of 173000 English words
        spam.txt            Collection of spam emails
        gutenberg.txt       Copyright notice from Project Gutenberg, where rest comes from
        flatland.txt        The novel Flatland
        pride.txt           Pride and Predjudice
        sense.txt           Sense and Sensibility
        zola.txt            Works of Emile Zola
        sgb-words.txt       The list of 5757 five-letter English words
        federalist.txt      The Federalist papers, written by Hamilton, Jay and Madison
```

## Logic problems
```text
    zebra.cnf           The Zebra (Einstein) puzzle encoded in CNF (DIMACS-style header
                        with symbolic clauses), for SAT-based solving
```

## OpenStreetMap maps
The example maps of the `aimax-osm` project of `aima-java`, read with its `Bz2OsmReader` (they were the release `aimax-osm-v3` of `aima-java`):
```text
    osm/berlin.osm.bz2         Berlin
    osm/romania.osm.bz2        Romania
    osm/ulm.osm.bz2            Ulm
    osm/venezia.osm.bz2        Venice
```

## Authors

In order of the lines they wrote in the current files: [Tamer Tas](https://github.com/tmrts), [Lucas Moura](https://github.com/lucasmoura), [Anthony Marakis](https://github.com/antmarakis), [SnShine](https://github.com/SnShine); see also [all the contributors](https://github.com/aimacode/aima-data/graphs/contributors).

## Other aimacode projects

[`aima-python`](https://github.com/aimacode/aima-python) · [`aima-java`](https://github.com/aimacode/aima-java) · [`aima-csharp`](https://github.com/aimacode/aima-csharp) · [`aima-scala`](https://github.com/aimacode/aima-scala) · [`aima-julia`](https://github.com/aimacode/aima-julia) · [`aima-lisp`](https://github.com/aimacode/aima-lisp) · [`aima-javascript`](https://github.com/aimacode/aima-javascript) · [`aima-pseudocode`](https://github.com/aimacode/aima-pseudocode) · [`aima-exercises`](https://github.com/aimacode/aima-exercises) · [`aima-glossary`](https://github.com/aimacode/aima-glossary)
