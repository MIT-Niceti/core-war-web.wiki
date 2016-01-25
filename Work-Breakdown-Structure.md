# WBS - Work Breakdown Structure

## Graphical representation
### Root (without leaves)
![WBS_Root](https://raw.githubusercontent.com/MIT-Niceti/core-war-web/master/wiki/WBS_Root-top_v1.0.png)

### Root to back-office leaves
#### Root to back-office controllers/workers
![WBS-Root-to-controllers](https://raw.githubusercontent.com/MIT-Niceti/core-war-web/master/wiki/WBS_Back-office-Controllers_v1.0.png)
#### Root to back-office models
![WBS-Root-to-models](https://raw.githubusercontent.com/MIT-Niceti/core-war-web/master/wiki/WBS_Back-office-Model_v1.0.png)

### Root to front-office leaves
![Root-to-front-office](https://raw.githubusercontent.com/MIT-Niceti/core-war-web/master/wiki/WBS_Front-office_v1.0.png)

## Textual representation

*Note: The textual representation is more updated than the graphic one. It will be updated in the coming days. (25/01/16)*

|   | Brick | Description | Work done % |
|---|-------|-------------|---|
| 1 |Back Office|Server side work|0|
|1.1.|Controllers/Workers|Pieces/Bricks of code doing the real work|0|
|1.1.1.|Virtual machine|Place where the champions will be able to fight|0|
|1.1.1.1.|Virtual machine compiled assembly|Detailled definition of the compiled assembly (headers, opcodes, ...)|0|
|1.1.1.2.|Virtual machine behavior|Detailled definition of the environment and VM behavior|0|
|1.1.1.3.|Champions interpretation|Champions reading, application of 1.1.1.1.|0|
|1.1.1.4.|Champions execution|Champions/VM behavior, application of 1.1.1.2.|0|
|1.1.1.5.|Virtual machines controller|Node.js/C++ bridge; Control the virtual machines clusters|0|
|1.1.2.|Champion compiler|Translate human assembly language to virtual machine byte-code|0|
|1.1.2.1.|Virtual machine non-compiled assembly|Detailled definition of the assembly language (before compilation)|0|
|1.1.2.2.|Virtual machine compiled assembly|Same as 1.1.1.1.|0|
|1.1.2.3.|Boost.spirit library setup & integration|Setup & integration of this C++ parsing library|0|
|1.1.2.4.|Assembly to bytecode module|Application of 1.1.2.1. + 1.1.2.2.|0|
|1.1.2.5.|Bytecode to champion module|Application of 1.1.2.2.|0|
|1.1.2.6.|Compiler controller|Node.js/C++ bridge; Control the compiler|0|
|1.1.3.|Database|Persistant storage|0|
|1.1.3.1.|Server database setup & integration|Setup & integration of Mariadb or MongoDB|0|
|1.1.3.2.|Sequelize setup & integration|Setup & integration of node.js Sequelize library (ORM)|0|
|1.1.4.|Users controller|Create/Update/Delete an user|0|
|1.1.5.|Lobby/Matchmaking controller|Create/Update/Delete/Find a lobby|0|
|1.2.|Models|Link views and controllers and provide default data|0|
|1.2.1.|Virtual machines| |0|
|1.2.1.1.|Status|Get virtual machine and fighting champions status|0|
|1.2.1.2.|Logs|Get virtual machine and fighting champions logs|0|
|1.2.2.|Champions| |0|
|1.2.2.1.|Champions library|Access user personal champions library|0|
|1.2.2.2.|Champions compilation|Champions compilation status/logs|0|
|1.2.3.|Matchmaking/Lobby management|Access available lobby datas|0|
|1.2.4.|Users management|Access user profile/data|0|
|2|Front Office|Served from web server, executed on client side|0|
|2.1.|View|Web graphical user interface|0|
|2.1.1.|Home|Design mock-up & Make the html/css/js graphical interface|0|
|2.1.2.|User profile|Design mock-up & Make the html/css/js graphical interface|0|
|2.1.3.|Champions library|Design mock-up & Make the html/css/js graphical interface|0|
|2.1.4.|Lobby/Matchmaking|Design mock-up & Make the html/css/js graphical interface|0|
|2.1.5.|Arena/Fight|Design mock-up & Make the html/css/js graphical interface|0|
