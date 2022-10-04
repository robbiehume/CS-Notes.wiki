## Doxygen 
* It can create HTML and LaTeX documents

* Commenting (3 types)
    * C style format: `/** <multiple comment lines>  */` 
    * Qt style format: `/*! <multiple comment lines>  */`
    * Multi-line comment format: `/// <single comment line>`
    * Double slash comments (`//`) aren't included in documentation        

### Setup
* Enable powertools
    * `sudo dnf config-manager --set-enabled powertools`
* Install Doxygen, Doxygen GUI, texlive and related packages
    * `sudo dnf install doxygen`
    * `sudo dnf install doxygen-doxywizard`
    * `sudo dnf install texlive-latex`
    * `sudo dnf install texlive-core`
    * `sudo dnf install doxygen-latex`
* Use GUI to generate everything

### Common Tags
* @brief
* @details
* @param
* @author
* @return
* @class

### Misc. tips
* @b makes a word bold
* Can include HTML formatting (`<br>`, `&emsp;`, etc.)
  

## LaTeX
* Generate pdf from LaTeX:
    * Inside `latex` directory, run `make pdf`
