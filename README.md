# gaaqoo

[![PyPI version](https://badge.fury.io/py/gaaqoo.svg)](https://badge.fury.io/py/gaaqoo)
[![Test](https://github.com/uraxy/gaaqoo/actions/workflows/test.yml/badge.svg)](https://github.com/uraxy/gaaqoo/actions/workflows/test.yml)

Convert images into ones suitable for digital photo frames.
- **Reduce file size to save SD card spaces**: Scale down images to fit just to the screen size of your digital photo frame.
- **Adjust orientation**: Rotate images based on EXIF `Orientation`.
- **Overlay shooting datetime**: Overlay EXIF `DateTimeOriginal`.
- **Convert smart**: Detect new or updated images in src directory recursively, and convert those into dst directory.

'gaaqoo' was named after 'gaku' which means 'frame' in Japanese.

----------

# Install
[![PyPI version](https://badge.fury.io/py/gaaqoo.svg)](https://badge.fury.io/py/gaaqoo)
```shell
$ pip install gaaqoo
```


# Usage

```shell
$ gaaqoo --help
usage: gaaqoo [-h] [-V] [-f FILE.yml]

Convert images into ones suitable for digital photo frames.

optional arguments:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  -f FILE.yml, --config FILE.yml
                        config YAML file (default:
                        ~/.config/gaaqoo/default.yml)
$
```


# Config (YAML)

~/.config/gaaqoo/default.yml
**(have to create by yourself for now.)**

```YAML
# -*- coding: utf-8 -*-

SRC_DIR: ~/Pictures/gaaqoo-src
DST_DIR: ~/Pictures/gaaqoo-dst
SUFFIX: ['.jpg', '.JPG', '.jpeg', '.JPEG']
# exclude if filepath contains there
EXCLUDE: ['_EXCLUDE_', '_NG_']
DST_IMG_SIZE: [800, 480]
# FONT: /path/to/font.ttf
FONT_SIZE: 30
DATETIME_FORMAT: '%Y/%m/%d %H:%M'
```

`FONT` is optional. Without this setting, the bundled Noto Sans is used.
To use another TrueType font, set `FONT` to its file path.

`DATETIME_FORMAT` is optional and uses Python's `strftime` directives.
For example, `'%d-%m-%Y %H:%M:%S'` includes seconds. Without this setting,
the overlay keeps the original format, such as `2016/07/10 17:19`.
Existing output files are skipped. To try a different format, use a new
empty destination directory.


# Example
[Nagoya Castle](http://www.nagoyajo.city.nagoya.jp/13_english/index.html) :-)

||image|width x height|orientation|
|:--:|:--:|:--:|:--:|
|**src**|<img width="800px" src="https://github.com/uraxy/uraxy.github.io/blob/master/gaaqoo/examples/src/example01-Orientation-stripped-for-docs.jpg?raw=true"/>|4320x3240|[EXIF] Orientation=6 (Rotate 90 CW)|
|**dst**|<img width="180px" src="https://github.com/uraxy/uraxy.github.io/blob/master/gaaqoo/examples/dst/example01-Orientation-6.jpg.gaaqoo_f6e4f547.jpg?raw=true"/>|360x480 (fits for 800x480)|Horizontal (normal)|


# License
MIT License

The bundled font `gaaqoo/fonts/NotoSans-Regular.ttf` is Noto Sans,
licensed under the SIL Open Font License 1.1 (see `gaaqoo/fonts/OFL.txt`).


# Dependencies
- Python (>= 3.11)
- Pillow (>= 13.0.0)
- PyYAML (>= 6.0)


----------
# For developers

## Run the tests
```shell
$ uv sync
$ uv run pytest
```

## EXIF orientation example images
- [exif-orientation-examples](https://github.com/recurser/exif-orientation-examples)


## Image rotation based on EXIF orientation when tools show it
Without rotation, so suitable for debugging:
- `display` (ImageMagick)

With rotation:
- `display -auto-orient`
- `nautilus` (file manager)
- `eog`


## EXIF tools
- [ExifTool](http://www.sno.phy.queensu.ca/~phil/exiftool/install.html)
    - `exiftool example.jpg`
- [jhead](http://www.sentex.net/~mwandel/jhead/):
    - `jhead example.jpg`
    - `jhead -autorot example.jpg`
- [Exiv2](http://www.exiv2.org/): `exiv2 -pv example.jpg`

```shell
$ jhead -autorot example.jpg
$ jhead -mkexif example.jpg  # keep DateTimeOriginal. drop GPS, Orientation, and others.
$ exiftool example.jpg
```
