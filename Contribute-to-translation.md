With Mcw JsonAPI, I can generate language file automatically.

For me I am French (fr_fr) and the translation was generated for many mods.

Recently I update my api to make custom other translation.

[Languages Folder](https://github.com/Samlegamer/JsonsApis/tree/main/McwModsJsonAPI/McwJsonsAPI/languages) have folder for differents langs.

For make a custom language download this the base package in : https://github.com/Samlegamer/JsonsApis/releases
After dowloading pack, unzip in a folder...

![image](https://github.com/user-attachments/assets/07760e26-998c-444a-8a85-1c5a9c51a72a)

The making translation have two mode :

1) Macaw's Mods Translations

For this include all folder named (mcwXXXX) like mcwroofs or mcwfences.
In this tutorial I can take mcwfences folder for example :
![image](https://github.com/user-attachments/assets/57853cb7-ab32-44c7-84be-f0a85f543d6f)
This folder contains differents txt file for the macaw's translations like wood.txt :
```<%k_picket_fence>: "%l Picket Fence"```
```<%k_stockade_fence>: "%l Stockade Fence"```
```<%k_horse_fence>: "%l Horse Fence"```
```<%k_wired_fence>: "%l Wired Fence"```
```<%k_highley_gate>: "%l Highley Gate"```
```<%k_pyramid_gate>: "%l Pyramid Gate"```
```<%k_curved_gate>: "%l Curved Gate"```
The file have the id paramater like `<%k_picket_fence>`.
For making a correct translation need to modify the second parameter like `"%l Picket Fence"`.

`%l` is remplaced by the material like `Cherry Picket Fence`, if the lang need to move the material at the end like french, you can ajust this parameter.
Like `Pont de %l` -> `Pont de **cobblestone**`
For include a translation you can modify the files in mcw folders.

2) Mods Translations

For mods translations it's semi-differents.
The file have be name by a version specific, for example bop have this files :
![image](https://github.com/user-attachments/assets/2ffcf049-c203-420a-a9fa-4d3f50ce42ed)

`bopLeaveLang.txt` -> It's the translation for leaves lang for Bop mod 1.16.5-1.19.4 versions
`bopLeaveSnifferLang.txt` -> With Sniffer it's for 1.20.1+
`bopWoodLang.txt` -> It's the translation for woods lang for Bop mod 1.16.5-1.19.4 versions
`bopWoodSnifferLang.txt` -> With Sniffer it's for 1.20.1+

In `bopWoodLang.txt` :
```
Cherry
Dead
Fir
Hellbark
Jacaranda
Magic
Mahogany
Palm
Redwood
Umbran
Willow
```
Just changes the name english by the name in your translation, it's the same things in another leaves or rocks files.

To transmit translation in JsonAPI, open this [link](https://github.com/Samlegamer/JsonsApis/tree/1.0.0/McwModsJsonAPI/McwJsonsAPI/languages) and make a upload file and pull request your translation.
For inform me about the translation you can modify STATUE.txt for mark informations like :
```
It's Fr_fr Langs
BOP lang is complete
BYG is complete but not for Wild Update
```