musicscore
==========

``musicscore`` is a Python library for creating MusicXML scores with a
hierarchical, object-oriented API. It supports Python 3.11 and newer and
exports scores that can be opened in music notation software.

Features
--------

* Build scores from parts, measures, staves, voices, beats, chords, and notes.
* Work with rests, tuplets, lyrics, articulations, dynamics, and score layout.
* Export the result as MusicXML.

Installation
------------

.. code-block:: console

   python -m pip install musicscore

Quick start
-----------

Create a score with a whole-note middle C and export it as MusicXML:

.. code-block:: python

   from pathlib import Path

   from musicscore.chord import Chord
   from musicscore.part import Part
   from musicscore.score import Score

   score = Score(title="Hello, MusicXML")
   part = score.add_child(Part("p1", name="Piano"))
   part.add_chord(Chord(60, 4))
   score.export_xml(Path("hello.xml"))

Documentation
-------------

For more examples and the API reference, see the
`documentation <https://musicscore.readthedocs.io>`_.

Development
-----------

Install the test dependencies and run the test suite with Poetry:

.. code-block:: console

   poetry install --with test
   poetry run pytest

License
-------

This project is distributed under the MIT license. See ``LICENSE``.
