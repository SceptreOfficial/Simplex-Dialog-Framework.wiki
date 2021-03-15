Run these snippets in the debug console using the mission script version of SDF.

```sqf
// List dialog
private _sounds = (configProperties [configFile >> "CfgSounds","isClass _x",true]) apply {configName _x};

["List Dialog",[
	["EDITBOX","Editbox","default"],
	["CHECKBOX","Checkbox",true],
	["BUTTON","Button",{systemChat "button clicked"}],
	["SLIDER","Slider",[[0,100,1],50]],
	["COMBOBOX","Combobox",[["option A","option B","option C"],0]],
	["LISTNBOX","ListNBox",[_sounds,0,6,_sounds,{playSound (_this # 0)}],false],
	["CARGOBOX","Cargobox",[assignedItems player apply {[_x,_x]},5],false]
],{
	systemChat str _this;
}] call sdf_fnc_dialog;
```

```sqf
// Grid dialog
private _sounds = (configProperties [configFile >> "CfgSounds","isClass _x",true]) apply {configName _x};

[[10,20],[
	[[0,0,10,1],"STRUCTUREDTEXT","<t align='center'>Sound Sampler</t>",sdf_profileRGBA],
	[[0,1,10,13],"LISTNBOX","",[_sounds,0,_sounds,{playSound (_this # 0)}],false],
	[[0,14,10,1],"BUTTON","CLOSE",{{systemChat str _this} call sdf_fnc_close}]
]] call sdf_fnc_dialog;
```