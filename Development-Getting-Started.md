## Intro
Clone the repository and open the solution file (DeepGTAV.sln) with visual studio 2019.

## Setting up the post build event
1. Right click on the `DeepGTAV` project and click properties
2. In the properties window click `Build Events -> Post-Build Event`
3. The `command line` argument will be `copy "bin\Release\*" "C:\Program Files\Rockstar Games\Grand Theft Auto V\*"`
    - Change `"C:\Program Files\Rockstar Games\Grand Theft Auto V\*"` to the root folder of your GTA5 installation
4. You should now be able to successfully build the project 