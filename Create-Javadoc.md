# Documentation via Doxygen

### First configuration of doxygen (probably not necessary if the tapas.doxyfile exists. )
Download Doxygen and install it (admin rights necessary) or use the zip file. You have two options after the start of the Doxywizard (Doxygen GUI)

Recommended: Use the TAPAS.doxyfile in the TAPAS folder and load it via File → Open in the Doxywizard tool and go to the Run Doxygen tab
Manual configuration:
- Project:
    - Project name: enter TAPAS, project synopsys and project version
    - Source code directory: >your workspace<\tapas\src
    - - [x] Scan recursively
    - State destination directory, could be in the TAPAS folder but do not commit it
- Mode:
    - - [x] Optimize for Java output
- Output:
    - - [x] HTML(Recommended with navigation panel and search function) 
    - Maybe with LaTeX output for later pdf generation
- Diagrams:
   - It seems there is no difference for us between No diagrams and Use built-in class diagram generator
  
### Run doxygen
- Execute doxygen[.exe] TAPAS.doxyfile


### Upload Documentation to GitHub
Note: Do not add the created docs files to the master branch (or any feature branch). 
We do the update of the docs manually for now. For the future an automated update of the documentation is desired. 
- Checkout (or clone into a new directory) the branch gh-pages `git checkout gh-pages`. 
- Copy the created doc files to the gh-pages branch and add or update them 
    - It is recommended to delete the docs branch before adding/copying the new doc files because old classes could have been removed from the TAPAS src and should be no longer in the documentation
- Check if the documentation has the structure: root folder of TAPAS gh-pages branch -> docs -> html -> all doc files
- Commit and push the gh-pages branch

The result can be seen [here](https://github.com/DLR-VF/TAPAS/wiki/TAPAS-Source-Code-Documentation). 