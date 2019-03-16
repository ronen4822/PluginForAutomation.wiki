**Pressing RE -> Generate skeletons**

The plugin will automatically search for the C:\git\PythonDdsWrapper directory

Step 1) The plugin will copy all the files from C:\git\PythonDdsWrapper\CompiledFiles\Pyd to the site-packages directory

Step 2) The plugin will run the generating script in C:\git\PythonDdsWrapper\Python\Parsers\ClassParser.py

Step 3) The plugin will re-generate all skeletons automatically (to make sure that we actually have a stubs directory) and that our pyd is registered

Step 4) The plugin will copy all files from C:\git\PythonDdsWrapper\Python\ResultFiles to the generated stubs location

**Pressing RE -> Change python-dds-wrapper path**

Will change the search directory for the Generate skeletons button (feel free to do so as long as the directory contains all necessary files)

**IMPORTANT** 

Make sure that ClassParser generates files to ResultFiles\NameOfPyd\

Make sure that the pyd is in CompiledFiles\Pyd\NameOfPyd\