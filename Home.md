Welcome to the COSC2408_Programming_Project_1 wiki!

Here's a little tutorial to get the project set up in visual studio:

## Getting Started

1. Install visual studio 2019 with the asp.net package (you've all already done).

2. Install git-bash from here [here](https://git-scm.com/download/win). All the default settings are fine.

3. Open the directory where you want the project folder to be in git-bash. You can either do this by right clicking while inside your directory in File Explorer and selecting 'Git Bash Here', or opening git-bash and cd'ing to the directory you want.

4. Run `git clone https://github.com/s3660898/COSC2408_Programming_Project_1`, and a folder will be created with the project files inside.

5. Open Visual Studio and select 'Open a Project or Solution', and open the CarShare.sln file located in the folder that git created.

Congratulations! The project is now set up.

## Switching Branches

The project should currently (18.03.20) contain two branches that you can switch between using Visual Studio's Git integration. These are the 'master' and 'develop' branches. Having only loaded the project for the first time, you should be in the master branch. To change branches:

1. Select View->Team Explorer from the top menu, you should see this window:

[[images/team_explorer.png]]

2. Select Branches and double click on the 'develop' branch highlighted in the picture below. If you do not see this branch, expand the 'remotes/origins' group seen in the drop down, and double click on the develop branch under it (also can be seen in the picture).

[[images/branches.png]]

You should now be able to switch between branches by double clicking on their names. Note that this changes the file structure if when you look at the project through the solution explorer.

## Switching the Target Project

If you change to the develop branch, you should see two projects in the solution explorer as seen below.

[[images/solution_explorer.png]]

The project 'CarShare' will contain all of the application code once we get started, and the project 'CarShareMockups' will contain simpler mock-up pages for design reference before actual implementation in the main project begins.

To change the target project, in the solution explorer, right click on the project you want and select 'Set as StartUp Project'.

[[images/startup_project.png]]

You can switch between the two projects like this to select which one will be compiled/run.

## Compiling and Running

Finally to compile and run either of the two projects, hit this button:

[[images/IIS_express.png]]

Congratulations! You should now one of the two bare-bones websites for the CarShare or CarShareMockups projects.
If something didn't work or you need a hand with something, feel free to give me a shout.