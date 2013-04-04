# Generating Documentation

Dedupev1 is documented using doxygen. To generate the API Documentation you need to install doxygen and graphiz. From the root directory of your cloned repository you can generate the documantation running

    doxygen Doxyfile

You can watch the documentation in your brower starting at <code>docs/html/index.html</code>.

You can also generate a printable pdf-version of the documentation. I think it is no good idea to print it, but it is usefull to do a full text search on the whole documentation. To generate it you need pdflatex. On Ubuntu maverick I installed the following

    sudo apt-get install texlive-latex-base lexlive-latex-recommended  texlive-latex-extra texlive-lang-german texlive-fonts-recommended

After running doxygen you can now generate the pdf-version of the API documentation by calling <code>make</code> in <code>docs/latex</code>. The docomentation is then placed in the same directory in the file <code>refman.pdf</code>.

# Writing Documentation

We use a Javadoc-Way for documentation. The main page is created by the documentation in <code>core/include/core/dedup.h</code>. Here you can also see how to intergrate further pages.

## Doxygen documentation

* http://www.stack.nl/~dimitri/doxygen/commands.html

## Images

Images are integrated using the command image in doxygen. If you want to add the image architecture in docs into a page you have to add the following command:

    **
    * Bla
    *
    * \image html docs/architecture.jpg
    * \image latex docs/architecture.eps
    **

To get the eps-Version of the img I used the command convert of imagemagick under ubuntu:

    sudo apt-get install imagemagick
    convert architecture.jpg architecture.eps