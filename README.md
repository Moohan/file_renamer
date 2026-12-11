# file_renamer

A Python 2 exercise from Udacity. It scrambles or unscrambles the filenames
of sample alphabet images. It does not encrypt the files themselves.

[`file_renamer.py`](file_renamer.py) works in a directory named `alphabet`
under the current working directory, using the bundled sample archives. At
the prompt, `e` adds random digits and writes `.jpg` filenames; `d` removes
all digits from the names. Removing digits does not restore any digits that
were already in an original name.

The script renames files in place and does not check for name collisions
or offer a dry run. Use it only on a disposable copy of the exercise files.
It is left here as a record of the exercise rather than a maintained bulk
file renamer.

[GNU GPL v3](LICENSE).
