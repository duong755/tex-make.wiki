Assume that you have already installed things listed in [Installation](https://github.com/git-tex/tex-make/wiki/Installation)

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

