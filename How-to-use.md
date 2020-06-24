Assume that you have already installed things listed in [Installation](https://github.com/git-tex/tex-make/wiki/Installation)

This page will show you the basic usages of the template.

Follow the following steps

1. Clone or downloads the template.

2. Open the terminal (Linux/Mac) or PowerShell (Windows)

3. Use `cd` command to move to the directory that contains the template.

4. Update the `.cls` file

```shell
# Linux/Mac
make updatecls

# Windows
.\make updatecls
```

5. Build PDF

```shell
# Linux/Mac
make all
# or
make main.pdf.o

# Windows
.\make all
# or
.\make main.pdf.o
```

This should build PDF without any error. After this proccess, you can view the PDF in your PDF viewer (Acrobat Reader, Evince, Google Chrome, Foxit Reader...)

6. Build and preview PDF

In the `$HOME` directory, create a `.latexmkrc` with the following content:

```perl
$pdf_update_method = 4;
$pdf_previewer = "google-chrome";
# you might replace google-chrome with acrobat-reader, evince, ...
# this is the name of the executable file of the PDF previewer
```

To know how to customize this `.latexmkrc` file, see [Customize](https://github.com/git-tex/tex-make/wiki/Customize)

After this, you and build and preview the output (if there is no compile time error):

```shell
# Linux/Mac
make main.pdf

# Windows
.\make main.pdf
```
