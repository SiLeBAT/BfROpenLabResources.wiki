All tutorials are located in the **GitHubPages** project under **documents**. The tutorials are written in LaTeX and in simple structure. Thereby they can be easily converted to HTML and deployed on **https://foodrisklabs.bfr.bund.de** or to Markdown and deployed on **http://silebat.github.io/BfROpenLab**.

# Scripts

The following scripts are located in the **de.bund.bfr.knime.tex2html** project. All scripts must be executed via **Run As** < **Groovy Script**. Therefore the Groovy plugins must be installed in Eclipse.

* **Tex2Html.groovy**: Specify the name and language (english or german) of the tutorial, then run this script. The generated HTML code will be printed to the console. This code can then be copied to a WordPress page.

* **Tex2Markdown.groovy**: This script generates Markdown code for all english tutorials. The **md** files will be saved in the **de.bund.bfr.knime.tex2html** project. Just copy these files to the **/pages/fcl/tutorials** folder in the **gh-pages** branch of BfROpenLab to update the **http://silebat.github.io/BfROpenLab** website.
