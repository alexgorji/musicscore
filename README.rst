musicscore
==========

``musicscore`` is a Python library for creating MusicXML scores with a
hierarchical, object-oriented API. It exports scores that can be opened in
music notation software. It builds on `musicxml
<https://github.com/alexgorji/musicxml>`_; see `Related projects`_.

Features
--------

* Build scores from parts, measures, staves, voices, beats, chords, and notes.
* Work with rests, tuplets, lyrics, articulations, dynamics, and score layout.
* Set clefs, key and time signatures, and metronome marks.
* Quantize durations to fit beat subdivisions.
* Export the result as MusicXML.

Installation
------------

Requires Python 3.11 or newer; the test suite runs on Python 3.11–3.14 on
Linux and macOS. Install the `package from PyPI
<https://pypi.org/project/musicscore/>`_:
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

To build the documentation locally, install the documentation requirements in
the Poetry environment and use the existing Sphinx Makefile:

.. code-block:: console

   poetry install
   poetry run python -m pip install -r docs/requirements.txt
   poetry run make -C docs html

Related projects
----------------

``musicscore`` uses `musicxml <https://github.com/alexgorji/musicxml>`_ to
represent MusicXML elements and can be used on its own to create scores.
`musurgia <https://gitlab.com/alexgorji/musurgia>`_ is one project that builds
on ``musicscore`` for algorithmic and computer-aided composition.

License
-------

This project is distributed under the MIT license. See ``LICENSE``.
