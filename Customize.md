A month after being created and implemented, this template is basically completed. I believe this template now can provide just enough features. I have also tested and fixed potential bugs.

The features and configuration files of this template might be considered to be ideal. But it will be improved upon feature requests and user feedbacks.

There is a very small possibility that you have to customize them. Read the instructions in the below sections in case you want to understand the processes under the hood, or how to customize them to fit your need.

## **latexmk**
-   Command line tool that automates the process of compiling LaTeX document.
-   Check out [latexmk on CTAN](https://ctan.org/pkg/latexmk)
-   [See how to customize latexmk configuration](https://github.com/git-tex/tex-make/wiki/latexmk)

## **chktex**:
-   A linter, a program reports typographic and other errors in LaTeX document.
-   Check out [chktex on CTAN](https://ctan.org/pkg/chktex)
-   [See how to customize chktex configuration](https://github.com/git-tex/tex-make/wiki/chktex)

## **latexindent.pl**
-   The Perl script processes LaTeX file, indent content so as to highlight the structure, which gives better readability.
-   Check out [latexindent on CTAN](https://ctan.org/pkg/latexindent)
-   [See how to customize latexindent configuration](https://github.com/git-tex/tex-make/wiki/latexindent.pl)

## **GNU Makefile**:
-   An ultility that automatically determines which pieces of a large program need to be recompiled.
-   I use it to contain compile scripts and others.
-   See more about GNU Makefile [here](https://www.gnu.org/software/make/manual/make.html#Overview)
-   [See how to customize makefile in this template](https://github.com/git-tex/tex-make/wiki/makefile)

## **PowerShell**
-   A shell on Windows 7 SP1 and later versions.
-   I use it as a replacement of `GNU Makefile`, since Windows OS doesn't have `GNU Makefile` already.
-   Read about PowerShell on [Microsoft Docs](https://docs.microsoft.com/en-us/powershell/scripting/overview)
-   [See how to customize powershell script in this template](https://github.com/git-tex/tex-make/wiki/powershell)
