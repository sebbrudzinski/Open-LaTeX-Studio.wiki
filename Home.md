# Welcome to the Open-LaTeX-Studio wiki!

### Getting help
Open LaTeX Studio is a relatively new project and it does not have a well-estabilished documentation yet. We will be happy to help you with any issues or problems you may encounter though, via our mailing list:
* https://groups.google.com/forum/#!forum/open-latex-studio
* open-latex-studio@googlegroups.com

### Info for developers
* If you want to work on any feature or bug, please simply assign yourself to any issue and send a pull request, once you are done. 
* To develop the application you should have NetBeans v8.0 or newer and JDK 8 or newer.
* Currently, the application assumes that it can call "pdflatex" from any directory (ie. that the path to the distribution is set in an environment variable). If it's not the case for you, please add the path to your LaTeX distribution to the PATH environment variable. A ticket has been created to add the ability to provide the path yourself.

### Dropbox collaboration development
In order to develop Dropbox-related features, you will require Dropbox App Key, which for obvious reasons isn't public. If you would like to develop Dropbox-related features, you will need to create a developer app here: https://www.dropbox.com/developers/apps. Once you've created the development app you will receive Dropbox App Key that must be provided in the properties file.