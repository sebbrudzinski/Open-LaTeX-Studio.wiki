# Welcome to the Open-LaTeX-Studio wiki!

### Info for developers
* If you want to work on any feature or bug, please simply assign yourself to any issue and send a pull request, once you are done. 
* To develop the application you should have NetBeans v8.0 or newer and JDK 8 or newer.
* Currently, the application assumes that it can call "pdflatex" from any directory (ie. that the path to the distribution is set in an environment variable). If it's not the case for you, please add the path to your LaTeX distribution to the PATH environment variable. A ticket has been created to add the ability to provide the path yourself.