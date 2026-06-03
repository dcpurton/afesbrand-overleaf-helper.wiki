# AFES Unified Branding with LaTeX and Overleaf

## ABSTRACT

This page outlines and documents the [`afesbrand`](https://github.com/dcpurton/afesbrand) [LaTeX](https://www.latex-project.org/) package. LaTeX is a high quality macro based typesetting system. The afesbrand package extends the LaTeX typesetting system to produce all kinds of AFES unified branding elements as recommended on the AFES Unified Branding site.

One aspect of the unified branding that is especially hard to produce without Adobe Creative Suite is the wave effect. The `afesbrand` package implements a simple macro to produce this effect:

```TeX
\AFESBrandWaveEffect[style=a]{There is one who gives meaning to it all}
```

With the default settings, this will produce the following figure which can then be exported for further processing:

<div align="center">
  <img width="250" alt="There is one who gives meaning to it all" src="https://github.com/user-attachments/assets/cf2645e6-1ad0-453f-ac74-2ffa817524ed" />
</div>

## GETTING STARTED

LaTeX is free software and can be installed on your local computer, however the easiest way to get started is to use [Overleaf](https://www.overleaf.com/). Overleaf is an online LaTeX environment. A free basic account is sufficient for creating branding elements which can be copied or imported into some other application (e.g., Canva, Affinity, Inkscape, PowerPoint, etc.).

To simplify the workflow even further, I've created a simple Google Chrome extension, [afesbrand-overleaf-helper](https://chromewebstore.google.com/detail/afes-brand-factory-overle/pogloogignimnphbpgmpaglademgimki). The extension simplifies:

- Creating and/or opening an AFES Brand Factory project on Overleaf.
- Downloading output files (PDF, SVG and PNG).
- Copying output files to clipboard (SVG and PNG).
- Checking for new versions of the afesbrand LaTeX package.
- Accessing full documentation for the afesbrand LaTeX package.

### Installing the Chrome extension

Open [AFES Brand Factory Overleaf Helper](https://chrome.google.com/webstore/detail/pogloogignimnphbpgmpaglademgimki) in the Chrome Web Store.

Click `Add to Chrome` and the extension will install.

Once the Chrome extension is installed click on the little puzzle piece in the top right hand corner of the Chrome window and your should see a an AFES icon. You can pin this if helpful.

### Setting up the AFES Brand Factory project in Overleaf

Click on the extension icon and then click on the `Create new` button. This will create a new Overleaf project named *AFESBrandFactory*. If you are not logged into Overleaf you will be prompted to log in or create an account. The project will then be compiled and you should see the above example of the AFES wave effect.

You only need to create the project once. It will remain in your account for the future. If you are prompted to upgrade, clicking on the `Create new` button will create a *new* project in Overleaf called *AFESBrandFactory (1)*. You can delete or rename projects.

Note that the free tier of Overleaf has a very short compile timeout. If your compile times out, try to recompile as subsequent compiles are usually quicker.

If you have a university email account it's possible you have premium access to Overleaf included. Try signing on with SSO and your university credentials.

### Using the Chrome extension

Once you have successfully created the AFES Brand Factory project and it has compiled, click on the extension icon again and you should be able to copy the output as an SVG or PNG as well as download the output as a PDF, SVG or PNG. Unfortunately it's currently not possible to paste an SVG into Canva, so you will need to download and then import the file. It is possible to copy SVG data into other applications (e.g., Inkscape, Affinity Vector, PowerPoint, etc.).

If the AFES Brand Factory Overleaf project is closed or not active, you can open it using the Open button in the extension.

Full documentation for the `afesbrand` LaTeX package is available by clicking on the Help button in the extension.

<div align=center>
  <img width="80%" src="https://raw.githubusercontent.com/dcpurton/afesbrand-overleaf-helper/main/screenshot.png"/>
</div>

## GETTING HELP

There is minimal documentation in the `main.tex` file which you will see when the AFES Brand Factory Overleaf project opens and full documentation available at [`afesbrand.pdf`](https://github.com/dcpurton/afesbrand/releases/latest/download/afesbrand.pdf). For each brand element, the documentation shows the syntax of the command including optional and mandatory arguments. The supported options and associated values are listed and there is usually example code and associated output shown.

For more general help with LaTeX, Overleaf has a quick [general introduction](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes) to LaTeX and a more extended introductory course is available at [LearnLaTeX.org.](https://www.learnlatex.org/en/)

All LaTeX documents have a similar structure:

They begin with a `\documentclass`. The AFES Brand Factory project uses the `standalone` class. This is good for producing single design elements with the output file cropped to the content.

Then there is a preamble. This is where the `afesbrand` package is loaded, default colours are set, and affiliate logo packs can be loaded.

Then the main body of the document begins with `\begin{document}` and ends with `\end{document}`. Main design element commands go here.

Any text following a `%` sign is a comment.

Most of the commands in the `afesbrand` LaTeX package follow a similar format:

```TeX
\AFESBrandCommandName[<optional argument>]{<mandatory argument>}
```

In LaTeX, commands begin with a backslash `\`, optional arguments are surrounded by brackets `[...]` and mandatory arguments are surrounded by braces `{...}`. In the `afesbrand` package all commands begin with `\AFESBrand...` and generally optional arguments are a comma separated list of `key=value` options.

```TeX
\documentclass{standalone}
​
\usepackage{afesbrand}
​
% Set your local colours
%
%   hero    = huntergreen | royalblue   | sunnyyellow   | tangerineorange
%   neutral = dustyblue   | slatenavy   | lemonyellow   | naturalgrey
%   accent  = sagegreen   | digitalpink | mustardyellow | lightorange
​
\AFESBrandSetColours{
    , hero    = huntergreen
    , neutral = naturalgrey
    , accent  = dustyblue
}
​
\begin{document}
​
\end{document}
```

### Affiliate logo packs

If you'd like logos for your affiliate added to the distribution or help in making logos for your affiliate [contact me](mailto:david.purton@afes.org.au).