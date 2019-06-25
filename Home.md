# Information on the Project

### Template initializer:
rcurrent/NA62Analysis/scripts/NA62AnalysisBuilder.py

### C++ template analyzer: 
rcurrent/NA62Analysis/Templates/templateAnalyzer.cc
rcurrent/NA62Analysis/Templates/templateAnalyzer.hh

## TODO:
(1) Make the Builder create a python script
(2) Have the python script do exactly the same thing as the C++ script 


### Notes on NA62AnalysisBuilder.py:
main() is at the end of the file, which calls parseArgs() which parses the arguments (the ones we care about are “new” and “prepare,” although I think only “new" is important)

“new” command makes the parser function (this function was badly made so it might be a little confusing) call “createAnalyzer” (line 980) which does stuff we don’t care about then calls “generateNewAnalyzer” (line 956). Lines 972-976 place the pre-made c++ template into the directory of the user’s choosing. All we have to do basically create the python file and change the path. 

