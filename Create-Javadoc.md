# Documentation via Doxygen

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
- Run doxygen[.exe] TAPAS.doxyfile

[[/images/worddav238811cd0b7efaeaff46282c77c2856a.png|text text]]
