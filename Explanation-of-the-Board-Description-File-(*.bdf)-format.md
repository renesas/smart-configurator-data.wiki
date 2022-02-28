# Introduction
This document describes the Board Description File format for storing board related information required for Smart Configurator.
The purpose of this file is to describe board information in a format that can be loaded to the tool so that users who want to use this board will have board specific clock and pin information loaded by default. 

![Picture1](https://user-images.githubusercontent.com/6845688/155729076-5248d4b0-5c7b-42b6-81f7-0fe3905907a2.png)

Strictly, no knowledge of the BDF format is required to create a BDF file.
This is because the BDF file can be created by using the "Export" button on the Boards page of the Smart Configurator editor.

Nevertheless, the key parts if of the BDF file will be explained below: 

# Creating a Board Description File
1. In e2 studio or CS+, create a new RX/RL78 C project and make sure the Smart Configurator tool is selected. 
2. In the Smart Configurator editor, configure Clock, System and Pin information matching to your intended board
3. In the Boards page, click the "Export" button and provide a name for the *.bdf file. 

# File information
## Clock information
All clock settings made in the Clocks page will be dumped under the \<clock\> element. 
If there are any settings that should be changed, it is recommended that you re-export the BDF file after entering new values on the Clocks page. 
When this BDF is imported and selected as the active board, the clock settings will default to the values set in the BDF file \<clock\> element. 

![image](https://user-images.githubusercontent.com/6845688/155947524-932d3013-0f1e-431f-aefb-fdde397cd80f.png)
![image](https://user-images.githubusercontent.com/6845688/155948245-a06b5a94-e82e-4287-99a7-3061a98d8c9c.png)


## System information
The \<system\> contains a single piece of information on the On-chip debug settings. 
This information will be reflected back to the Systems page. 
An additional effect of this information is that it will also be reflected as the default on-chip debug settings on the e2studio debug settings. 

![image](https://user-images.githubusercontent.com/6845688/155947574-20360dee-c41d-40f2-ac5e-6bf3996f8751.png)
![image](https://user-images.githubusercontent.com/6845688/155948341-b8eaede4-9df7-4bf3-8378-49dd7d853637.png)

## Pin information
The \<pin\> element contains a list of all pin assignements that should be made for your board. 
When this BDF is imported and selected as the active board, pin functions will automatically be assigned to the port as specified in each \<function\> element.  

![image](https://user-images.githubusercontent.com/6845688/155948671-4893fb75-382f-4d9e-ad6c-6c90904085d7.png)
![image](https://user-images.githubusercontent.com/6845688/155948164-0a1971ab-6fc5-4539-b449-84bfbe8987e2.png)

