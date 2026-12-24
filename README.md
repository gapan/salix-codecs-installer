# salix-codecs-installer

A tool for installing multimedia codecs in [Salix](https://www.salixos.org).

Some multimedia codecs are patent encumbered and pose distribution problems in
certain countries, so support for all codecs is not included by default in
Salix. Without them, you can play files encoded with free codecs, but you
cannot play commercial DVDs or use some proprietary formats.

**Please check the legislation in your country and install the codecs only if
it is legal for you to do so.**

## Usage

There are two versions, which both need to be run as root:

- `salix-codecs-installer`: for the command line, using `dialog`
- `salix-codecs-installer-gtk`: graphical, using GTK 3. It is also available
  in the applications menu as "Install multimedia codecs".

Both of them:

1. update the slapt-get package cache
2. show a list of the codec packages that are not installed yet, including
   their dependencies and suggested packages, so you can select which ones to
   install
3. install the selected packages
4. offer to remove salix-codecs-installer itself, as it's no longer needed

The packages are installed from the repositories that are set in
`/etc/slapt-get/slapt-getrc`. The list of codec packages is in
[`src/codecs-list.txt`](src/codecs-list.txt).

## Requirements

Both versions need `slapt-get` and `spkg`. In addition:

- the command line version needs `bash`, `dialog` and `gettext`
- the graphical version needs Python 3, GTK 3, `gnupg` and the PyGObject,
  `chardet`, `urlgrabber` and `textconfig` Python modules. The menu entries use
  `gksu`, or `kdesu` in KDE.

Building needs `make`, `gettext` and `intltool`.

## Installation

```sh
make
```

followed by, as root:

```sh
make install
```

You can set `DESTDIR` to change the installation target:

```sh
make install DESTDIR=/my/custom/installation/target
```

## Translations

Translations are managed on [Transifex](https://www.transifex.com), in the
`salix` project.

## License

salix-codecs-installer is distributed under the terms of the GNU General
Public License, version 3. See [COPYING](COPYING) for the full text.
