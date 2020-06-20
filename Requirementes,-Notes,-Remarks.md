# Welcome to the RF_AUTOMATION wiki!
## Requirements:
python 3.X
-pip packages:
robotframework==3.2.1
robotframework-pabot==1.8.0
robotframework-seleniumlibrary==4.4.0
PyYAML==5.3.1

## How to, and remarks:
-parameters file (browser choice to be set) available in param\run_config.yaml
-test case 1 credentials set (5 invalid) available in param\credentials.yaml
-parallel launch command (windows cmd):
C:\Users\kostu\eclipse-workspace\MusalaCheck\test>pabot --testlevelsplit suite.robot
-Print on console requested in Test Case 3, due to 
pabot way of process handling is not
shown in the pabot launch (previous point),
instead for each test an indexed folder is created that contains 
the robot_stdout.outfile from the RF execution




