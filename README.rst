PyPI Cloud
==========

**WARNING**: Pypicloud has transitioned to maintenance mode. For details, see `#325
<https://github.com/stevearc/pypicloud/issues/325>`_

:Build: |build|_ |coverage|_
:Documentation: |docs|_

.. |build| image:: https://travis-ci.org/stevearc/pypicloud.png?branch=master
.. _build: https://travis-ci.org/stevearc/pypicloud
.. |coverage| image:: https://coveralls.io/repos/stevearc/pypicloud/badge.png?branch=master
.. _coverage: https://coveralls.io/r/stevearc/pypicloud?branch=master
.. |docs| image:: https://readthedocs.org/projects/pypicloud/badge/?version=latest
.. _docs: http://pypicloud.readthedocs.org/

This package is a Pyramid web app that provides a PyPI server where the packages
are stored on Amazon's Simple Storage Service (S3), Google's Cloud Storage
(GCS) or Azure's Blob Storage.

Quick Start
===========
::

    pip install "pypicloud[server] @ git+https://github.com/nimnull/pypicloud"
    pypicloud-make-config -t server.ini
    pserve server.ini

Go to http://localhost:6543/ to view the web interface.

For more detailed step-by-step instructions, check out the `getting started
<http://pypicloud.readthedocs.org/en/latest/topics/getting_started.html>`_
section of the docs.

Docker
------
The image is published as `nimnull/pypicloud
<https://hub.docker.com/r/nimnull/pypicloud>`_ for linux/amd64 and linux/arm64.
It runs uWSGI as an unprivileged user and reads its config from
``/etc/pypicloud/config.ini``::

    docker run --rm -it --user "$(id -u):$(id -g)" -v "$PWD":/out \
        nimnull/pypicloud ppc-make-config -r /out/config.ini
    docker run -p 8080:8080 \
        -v $PWD/config.ini:/etc/pypicloud/config.ini:ro \
        nimnull/pypicloud

The ``Dockerfile`` that builds it lives in this repository.
