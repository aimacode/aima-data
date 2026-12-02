# aima-data [![license](https://img.shields.io/github/license/aimacode/aima-data)](LICENSE.md)

Data files for the algorithms of the book *[Artificial Intelligence: A Modern Approach](https://aima.cs.berkeley.edu)*.
The idea is that the same data files can be used with any of the implementations: `aima-java`, `aima-python`, `aima-lisp`, or eventually `aima-javascript`.

The data is divided into five types:

1. Range data for Robot Localization
2. Machine Learning data sets
3. Text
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
    insurance.bif                   The Insurance Bayesian network (car insurance risk), in BIF
    zoo.csv                         Animals and their characteristics

    iris.txt                        Descriptions of the above files
    orings.txt
    restaurant.txt
    zoo.txt

    MNIST/Digits/
        train-images-idx3-ubyte     60,000 training images
        train-labels-idx1-ubyte     60,000 labels for training images
        t10k-images-idx3-ubyte      10,000 testing images
        t10k-labels-idx1-ubyte      10,000 labels for testing images
        mnist.txt                   Description of MNIST files
    MNIST/Fashion/                  Fashion-MNIST, the same four files with images of clothes
```

## Text
```text
    MAN/
        *.txt               Various Unix "man page" entries
    EN-text/
        wordlist.txt        A list of 173000 English words
        spam.txt            Collection of spam emails
        flatland.txt        The novel Flatland
        pride.txt           Pride and Predjudice
        sense.txt           Sense and Sensibility
        zola.txt            Works of Emile Zola
        sgb-words.txt       The list of 5757 five-letter English words
        federalist.txt      The Federalist papers, written by Hamilton, Jay and Madison
    FR-text/
        olivier_twist.txt   Oliver Twist by Charles Dickens, in French
        persuasion.txt      Persuasion by Jane Austen, in French
        zola.txt            Nana by Emile Zola
    GE-text/
        faust.txt           Faust by Goethe, in German
    gutenberg.txt           Copyright notice from Project Gutenberg, where the texts come from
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

## Contributing

A new data file goes in the folder of its type, with a line in the lists above (and a `.txt` description when its format needs one); fork the repository and open a pull request, one change per pull request, saying which aimacode project reads the file.

## Authors

In order of the lines they wrote in the current files: [Tamer Tas](https://github.com/tmrts), [Donato Meoli](https://github.com/dmeoli), [Antonis Maronikolakis](https://github.com/antmarakis), [Surya Teja Cheedella](https://github.com/SnShine); see also [all the contributors](https://github.com/aimacode/aima-data/graphs/contributors).

I also thank, for their earlier contributions, [Lucas Moura](https://github.com/lucasmoura).

## Other aimacode projects

[`aima-python`](https://github.com/aimacode/aima-python) · [`aima-java`](https://github.com/aimacode/aima-java) · [`aima-csharp`](https://github.com/aimacode/aima-csharp) · [`aima-scala`](https://github.com/aimacode/aima-scala) · [`aima-julia`](https://github.com/aimacode/aima-julia) · [`aima-lisp`](https://github.com/aimacode/aima-lisp) · [`aima-javascript`](https://github.com/aimacode/aima-javascript) · [`aima-pseudocode`](https://github.com/aimacode/aima-pseudocode) · [`aima-exercises`](https://github.com/aimacode/aima-exercises) · [`aima-glossary`](https://github.com/aimacode/aima-glossary)
