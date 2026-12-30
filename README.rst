..
   SPDX-License-Identifier: AGPL-3.0-or-later

   -------------------------------------------------------
   Copyright © 2024, 2025, 2026
               Pellegrino Prevete

   All rights reserved
   -------------------------------------------------------

   This program is free software: you can redistribute it
   and/or modify it under the terms of the
   GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the
   License, or (at your option) any later version.

   This program is distributed in the hope that it will
   be useful, but WITHOUT ANY WARRANTY; without even the
   implied warranty of MERCHANTABILITY or FITNESS FOR A
   PARTICULAR PURPOSE.
   See the GNU Affero General Public License
   for more details.

   You should have received a copy of the
   GNU Affero General Public License
   along with this program.
   If not, see <https://www.gnu.org/licenses/>.


=====================
mkbootloader
=====================

The ``mkbootloader`` program
installs a bootloader onto
a disk image.

Supported bootloaders are
GRUB, SYSLINUX and
SystemD Boot.


Requirements
============

Support for each bootloader depends
on whether

* `GRUB Tools <https://grub-tools.humaninstrumentalityproject.org>`_,
* `SYSLINUX Tools <https://syslinux-tools.humaninstrumentalityproject.org>`_ or
* `SystemD Boot Tools <https://systemd-boot-tools.humaninstrumentalityproject.org>`_

are installed on the system.

For linting the shell scripts the following
package is required:

* shellcheck


Installation
============

To install ``mkbootloader`` system-wide
use the included ``Makefile``:

.. code:: sh

   make install


Contribute
==========

Development of ``mkbootloader`` takes place
on The Martian Company's Github (for now):
  https://github.com/themartiancompany/mkbootloader.

All past and present authors
of ``mkbootloader`` are listed
in `AUTHORS <AUTHORS.rst>`_.


License
=======

``mkbootloader`` is licensed under the terms
of the **AGPL-3.0-or-later**
(see `LICENSE <LICENSE>`_).
