Before beginning this tutorial, please install DeepPhe for [Windows](Windows-Installation-Instructions).

# Overview

This tutorial will take you through the following steps:
1. Starting the DeepPhe Database
2. Starting the DeepPhe GUI
3. Configuring the DeepPhe GUI to process the provided example fictitious patient reports
4. Processing the fictitious patient reports and saving the results to the DeepPhe Database, and to various output files
5. Viewing the results in the DeepPhe Visualizer

## Starting the DeepPhe Database

The first thing we will need to do is start the DeepPhe database so the DeepPhe GUI has a place to store results, and those results can be viewed in the DeepPhe Visualizer.

DeepPhe uses a Neo4j Database to store results.  To start the DeepPhe database, go to your DeepPhe installation directory ("DeepPhe" in your Applications folder by default), and click the start-neo4j.command.  

<img src="images/Windows_Quickstart/win_quick_step1.png" width="500"/>

Once the DeepPhe Database is running you will see a terminal that looks as follows.

<img src="images/Windows_Quickstart/win_quick_step_2.png" width="500"/>

Those familiar with databases can monitor this window for debug messages written by DeepPhe.  Most users can happily ignore this window, but it *must* remain open while using DeepPhe or the DeepPhe-Visualizer.

## Starting the DeepPhe GUI

Now that the database is running, we are ready to start the DeepPhe GUI.  

Open your Start Menu and click on the DeepPheGUI shortcut. 

<img src="images/Windows_Quickstart/win_quick_start_GUI.png" width="500"/>

## Configuring the DeepPhe GUI 

Welcome to the DeepPhe GUI

<img src="images/Preparing_input_files/Config_Params.png" width="1000"/>

Before we run, we first need to configure the GUI to process the example patient reports.  Set the parameters as follows:

* <code>InputDirectory:</code> /Users/yourHomeDirectory/DeepPheDocs
* <code>OutputDirectory:</code> /Users/yourHomeDirectory/DeepPheDocsOutput (directory must exist on filesystem)
* <code>StartNeo4j:</code> (leave blank)
* <code>StopNeo4j:</code> (leave blank)
* <code>Neo4jUri:</code> bolt://127.0.0.1:7687
* <code>Neo4jUser:</code> neo4j
* <code>Neo4jPass:</code> neo4jpass

## Process Patient Reports

We are all set and ready to run.  To run DeepPhe, click the green button at the top of the screen that looks like a person on a run.

DeepPhe will run and display a "COMPLETE" message when it's finished.

<img src="images/Windows_Quickstart/win_quick_finished.png" width="1000"/>

Depending on the version of DeepPhe you are running, DeepPhe will either close automatically or ask you to press a button to close DeepPhe.  If the DeepPhe software didn't close automatically, you can close it now.

## View Results in the DeepPhe Visualizer

With the patient reports processed by DeepPhe, we can now view the results written to the database in the DeepPhe Visualizer.


Open your start menu and then click the Start Visualizer shortcut:

<img src="images/Windows_Quickstart/win_quick_start_viz.png" width="500"/>

This script will start Node.js, install some required packages...

<img src="images/Windows_Quickstart/win_quick_terminal_view_viz.png" width="500"/>

The DeepPhe Visualizer will automatically open in a browser window.

<img src="images/Windows_Quickstart/win_quick_viz_complete.png" width="1000"/>

## View Text File Output

Coming soon.
