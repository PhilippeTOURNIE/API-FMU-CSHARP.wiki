# API FMU C# 
### Base on Functional Mockup Interface 2.0
>the goal of this project is to demonstrate the possibility to run a FMU Model write in C#. And use it in a simulation's soft. it is a Beta version which can run a  FMU Model in co-simulation or in model-exchange. 

### Technology
This project base on APi com for communicate with C++/C# and use MEF to discover FMU's Model. 

### Licence 
the licence is BSD.

### Constraints :

* require  windows, 
* code run only one instance of FMU Model.

### Structure of the solution

* FMICharp        : FMI sdk in c#,
* FMUManageCsharp : API which manage the live of FMUs c# during the simulation and communicate with client FMU c++,
* FMUCTemplate    :  wrapper contains fmi functions in c++ and relay to api.


### Schema

![Schema](https://github.com/PhilippeTOURNIE/API-FMU-CSHARP/blob/master/Doc/APIFMU.PNG)

API use MEF to load and run  FMUs Model. binairies must be  in this path  "\resource\myFMUcsharp.dll"

### Improvement

Tasks :
* automation the creation of FMU C# (xml, GUID, and Name),
* unload Assembly after simulation in API,

### Contact
philippe.tournie@cstb.fr

