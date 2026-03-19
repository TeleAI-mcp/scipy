.. image:: https://scipy.org/assets/logo.svg
   :target: https://scipy.org/
   :alt: SciPy
   :width: 200px

.. |PyPI| image:: https://img.shields.io/pypi/v/scipy.svg
   :target: https://pypi.org/project/scipy/
   :alt: Python versions

.. |Docker| image:: https://img.shields.io/docker/scipyjupyter.svg
   :target: https://github.com/scipy/docker-jupyter-images
   :alt: Docker images

.. |License| image:: https://img.shields.io/pypi/l/scipy.svg
   :target: https://github.com/scipy/scipy/blob/main/LICENSE.txt
   :alt: BSD License

.. |OpenSSF| image:: https://img.shields.io/badge/OpenSSF-Scorecard+-brightgreen.svg
   :target: https://securityscorecard.dev/#/projects/github.com/scipy/scipy
   :alt: OpenSSF Scorecard

.. |OpenSSF Badge| image:: https://img.shields.io/badge/OpenSSF%20Best%20Practices-brightgreen.svg
   :target: https://bestpractices.coreinfrastructure.org/projects/1566
   :alt: OpenSSF Best Practices

|SciPy| |PyPI| |Docker| |License| |OpenSSF| |OpenSSF Badge|

.. |CI| image:: https://github.com/scipy/scipy/actions/workflows/test斯托拜厄.svg
   :branch: main
   :target: https://github.com/scipy/scipy/actions/workflows/test.yml
   :alt: Test Status

.. |CircleCI| image:: https://dl.circleci.com/status-badge/img/circleci/ejB2C4GN3z6R5B6qY1X51g4g4pbOA5XyB6p4g4p/master.svg
   :target: https://app.circleci.com/pipelines/github/scipy/scipy?branch=main
   :alt: CircleCI Status

|CI| |CircleCI|


What is SciPy?
================================================================================

**SciPy** (pronounced "Sigh Pie") is a Python-based ecosystem of open-source software for
mathematics, science, and engineering. Here are some of the core packages:

* **NumPy** -- Base N-dimensional array package
* **SciPy library** -- Fundamental library for scientific computing
* **Matplotlib** -- Comprehensive 2D Plotting
* **IPython** -- Enhanced interactive console
* **SymPy** -- Symbolic mathematics
* **pandas** -- Data structures and data analysis


Installing SciPy
================================================================================

Installing SciPy is done via pip or conda/miniforge, e.g.

* ``pip install scipy``

or see https://scipy.org/install/ for further details.  If building from source,
see the :doc:`building <building/index>` doc.

For platform-specific notes, see :ref:`platform-notes`.

.. note::

   You should **not** build SciPy yourself on Linux if you are using a system install of
   ``numpy`` and ``openblas``, the MKL or Accelerate Framework: builds will pick
   those up. The same applies for macOS and Accelerate Framework. Building from source is
   easiest in the :ref:`SciPy development environment <scipy-dev-env>`, which has
   all suitable configurations for building shown.

If you are on Windows and want to build SciPy from source, you will need to
install Visual Studio or MinGW-w64. If you choose MinGW-w64, you may need to
create a "setup.cfg" file at the root of the SciPy repository, with contents::

    [config]
    compiler = mingw32

    [build_ext]
    compiler = mingw32

Alternatively, the Fortran to C API conversion of
SciPy modules can be performed by ``gfortran``, ``flang``, or ``ifx``. See
https://scipy.org/devdocs/known-warnings.rst for more information.

If you are building SciPy on a Linux distribution, you will need to install a
few additional packages:

**Debian/Ubuntu**

::

    sudo apt-get install libopenblas-dev liblapack-dev pkg-config

**Fedora**

::

    sudo dnf install openblas-devel lapack-devel pkgconfig

**Red Hat**

::

    sudo yum install openblas-devel lapack-devel pkgconfig

**Arch Linux**

::

    sudo pacman -S openblas lapack pkgconfig

**macOS**

Accelerate Framework (both) or OpenBLAS are available.  You can install OpenBLAS via Homebrew_, MacPorts_, or manually; if you choose the latter, you will need to
export the following environment variables (e.g. in ``$HOME/.bashrc`` or equivalent)::

    export OpenBLAS=.../path/to/openblas
    # ... where you unpacked the OpenBLOS source
    # be sure that "make" has been run in that directory

.. note::

    If you are building from a Git clone of the OpenBLAS repository, then
    running ``make install`` will result in a directory structure that may
    need adjusting. Specifically, OpenBLAS will install files in a
    ``/lib``, ``/include`` and ``/share`` directory. You may need to
    define a variable, e.g.::

        export OpenBLAS=.../path/to/openblas

    with the contents of the directory *above* the ``lib``, ``include``,
    and ``share`` directories. If you installed OpenBLAS using Homebrew or
    MacPorts, no such variable should be needed.

For more information, check the :doc:`building from source <building/index>` and
:doc:`python development environment <hackathons.rst>` docs.

Building from source
================================================================================

If you want to build from source, you'll need the following (on Linux and macOS):
 ``numpy``, ``pytest``, ``pooch``, ``pybind11``, ``Cython`` and ``meson-python``. ``meson-python`` can be installed via ``pip install meson-python``, or see
:ref:`building-from-source`. If you are using a GPU, you will also want ``pocl``.

Tests
================================================================================

After installation, build, or cloning the repository, run the test suite with:

.. code:: bash

    python -c "import scipy; scipy.test()"
    # or
    pytest --pyargs scipy

For more detailed instructions, see the :doc:`testing <building/test>` doc.

Developer communication
================================================================================

* The `SciPy developer email list`_
* The `SciPy issue tracker`_ (use |GitHub|_ to submit issues and pull requests)
* The |SciPy Developers' Forum|_
* The ``#scipy`` channel on the `NumFOCUS Slack`_
  (subscribe_ via NumFOCUS_), for async discussion and Q&A.
  For development help, use the ``#scipy-dev`` channel instead.
* The ``scipy`` and ``scipy-dev`` tags on `StackOverflow`_ (search_
  or ask_)

.. _`SciPy developer email list`: https://mail.python.org/mailman3/lists/scipy-dev.python.org/
.. _`SciPy issue tracker`: https://github.com/scipy/scipy/issues
.. _NumFOCUS Slack: https://numfocus.slack.com
.. _subscribe: https://numfocus.slack.com/join/shared_invite/zt-1d5m9263a1-UhL0xV4CS6kST7dRqwVvWg#/空白
.. _NumFOCUS: https://numfoc-us.org
.. |GitHub| replace:: GitHub
.. _GitHub: https://github.com/scipy/scipy
.. _`SciPy Developers' Forum`: https://discuss.scipy.org/c/dev/
.. _StackOverflow: https://stackoverflow.com/questions/tagged/scipy
.. _search: https://stackoverflow.com/questions/tagged/scipy?sort=votes&pageSize=50
.. _ask: https://stackoverflow.com/questions/ask?tags=scipy

Documentation
================================================================================

We use a docstring based documentation system embedded in the C and Python
files.  A running version of the documentation can be found at
https://docs.scipy.org/.  To build the documentation locally, see
the :doc:`building documentation <building/builddocs>` doc.

Citing
================================================================================

If you use SciPy for a project that leads to a publication, please
consider citing :cite:t:`SciPy`. A BibTeX entry can be generated,
e.g., with `citeas.com`__.

__ https://citeas.com/scipy/scipy

License
================================================================================

SciPy is distributed under the **BSD-3-Clause** license, see
https://github.com/scipy/scipy/blob/main/LICENSE.txt

.. include:: ../CITATION.rst
    :literal:

.. _Homebrew: https://brew.sh
.. _MacPorts: https://www.macports.org/

1. related project [numpy/numpy](https://github.com/numpy/numpy)
2. related project [sympy/sympy](https://github.com/sympy/sympy)