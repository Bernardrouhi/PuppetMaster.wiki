[<< Home Page](../Home)
- - -
# PuppetMaster v1.0.0

Here are the basic information and instruction for PuppetMaster v1.0.0

## Contents
- [Maya Stable Versions](#maya-stable-versions)
- [Installation](#installation)
- [Environment Variable](#environment-variable)
- [Picker Interface Information (.pii)](#Picker-interface-information)
- [Usage](./usage.md)

- - -

## Maya Stable Versions

PuppetMaster tested on Maya listed blow:

- Maya 2016 (Not Tested)  
- Maya 2017 (Not Tested)  
- Maya 2018 (Tested/Ok)  
- Maya 2019 (Tested/Ok)  
- Maya 2020 (Tested/Ok)  

## Requires
- Maya  
- jason 0.1.7+

## Installation  
- Download the **"1.0.0"** zip file from *"release"* pages > *"Releases"* Tab.
- Extract the zip file and copy the **"PuppetMaster"** folder and past it into Maya **"scripts"** folder `~/Documents/maya/[VERSION]/scripts/`.
- Launch the Maya.
- In **"Script Editor"** window **"python"** languge type:
```python
import puppetMaster.main as main
app = main.PMQWidget()
app.show()
```

## Environment Variable

Environment variables are implemented into the plugin to help with automation and manual work, use them to your advantage.

Linux  
```shell
>>> export PM_ROOT_DIR=/root/MyProject/PM_files
>>> export PM_TEMPLATES_DIR=/root/MyProject/PM_templates
```

Window  
```shell
>>> set PM_ROOT_DIR=M:/MyProject/PM_files
>>> set PM_TEMPLATES_DIR=M:/MyProject/PM_templates
```

> **PM_ROOT_DIR** Default directory of .pii files.  
> **PM_TEMPLATES_DIR** Default directory of .pii templates.   

## Picker Interface Information  
Information of UI are stored in Picker Interface Information (.pii) format file type.

here are some information about .pii file structure.
```json
{
    "version": "1.0.0", 
    "nodes": [
        {
            "type": "text_node", 
            "text": "Branch", 
            "position": [130.0,-302.0], 
            "size": 20, 
            "text_color": [0,0,0], 
            "background_color": [255,255,255], 
            "selection": ["max:hat"], 
            "shape": "square" 
        }, 
        {
            "type": "button_node", 
            "text": "Clear Selection", 
            "position": [826.2482,420.9999], 
            "size": 20,
            "text_color": [0,0,0], 
            "background_color": [191,0,0], 
            "command_type": "python", 
            "command": "from maya import cmds\ncmds.select(clear=True)" 
        }
    ],
    "background": ""
}
```
- **version**: version of exported ".pii" file.  
- **nodes**: List of nodes in the scene.  
    - **type**: Type of the node (there are 2 types "__text_node__" or "__button_node__").  
    - **text**: Text to display on the node.  
    - **position**: X and Y location of the node.  
    - **size**: Size of the text.  
    - **text_color**: RGB color of the text.  
    - **background_color**: RGB color of the node background.  
    - **selection**: List of object to select in scene (only use by "__text_node__" type).  
    - **shape**: List of shapes to display on scene ("__square__", "__circle__", "__triangle__" and "__plus__").  
    - **command_type**: Language of the command (there are 2 types "__python__" and "__mel__" and only use by "__button_node__" type).  
    - **command**: Commands to be executed on click (only use by "__button_node__" type).  
- **background**: Raw information of background image.  

[<< Home Page](../Home)