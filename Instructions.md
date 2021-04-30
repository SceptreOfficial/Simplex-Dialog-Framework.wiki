***SDF IS STILL A WORK IN PROGRESS, SOME THINGS ARE SUBJECT TO CHANGE***

## Reference

* [Introduction](#Introduction)
* [Basic functions](#Basic-functions)
	* [fnc_dialog](#fnc_dialog)
	* [fnc_close](#fnc_close)
* [Advanced functions](#Advanced-functions)
	* [fnc_getControl](#fnc_getControl)
	* [fnc_getValue](#fnc_getValue)
	* [fnc_setDescription](#fnc_setDescription)
	* [fnc_setEnableCondition](#fnc_setEnableCondition)
	* [fnc_setOnValueChanged](#fnc_setOnValueChanged)
	* [fnc_setValueData](#fnc_setValueData)
* [List format control types](#List-format-control-types)
	* [CHECKBOX](#CHECKBOX)
	* [EDITBOX](#EDITBOX)
	* [SLIDER](#SLIDER)
	* [COMBOBOX](#COMBOBOX)
	* [LISTNBOX](#LISTNBOX)
	* [BUTTON](#BUTTON)
	* [BUTTON2](#BUTTON2)
	* [TREE](#TREE)
	* [CARGOBOX](#CARGOBOX)
	* [CARGOBOX2](#CARGOBOX2)
* [Grid format control types](#Grid-format-control-types)
	* [TEXT](#TEXT)
	* [STRUCTUREDTEXT](#STRUCTUREDTEXT)
	* [CHECKBOX](#CHECKBOX-1)
	* [EDITBOX](#EDITBOX-1)
	* [SLIDER](#SLIDER-1)
	* [COMBOBOX](#COMBOBOX-1)
	* [LISTNBOX](#LISTNBOX-1)
	* [BUTTON](#BUTTON-1)
	* [BUTTON2](#BUTTON2-1)
	* [TREE](#TREE-1)
	* [MAP](#MAP)
	* [MAP2](#MAP2)
	* [MAP3](#MAP3)
	* [MAP4](#MAP4)
    * [GROUP](#GROUP)

## Introduction

The **Simplex Dialog Framework** aims to simplify UI creation for mission makers and modders, while still allowing more advanced control over specific controls. SDF was inspired by the dynamic dialog functions from [Zeus Enhanced](https://zen-mod.github.io/ZEN/#/frameworks/dynamic_dialog) and [Achilles](https://github.com/ArmaAchilles/Achilles/wiki/Custom-Modules#dynamic-dialogs).

SDF may be included in your mission folder, or packaged inside your mod following the CBA naming scheme (PREFIX_SDF).

If you're using the mission script version, just use the "SDF" tag for all functions. For example: `SDF_fnc_dialog`

If you're packaging SDF as a component inside your mod, setup "$PBOPREFIX$", "config.cpp", and "script_component.hpp" files accordingly.

## Basic functions:

SDF has 2 dialog formats to choose from, **List** and **Grid**.

The **List** format is simple and straightforward to use. All controls will be positioned according to their order of creation. A *title bar* and *cancel* and *confirm* buttons are automatically created. This format is great for simple I/O applications.

The **Grid** format allows more advanced placement and sizing of the dialog and controls. This format opens up more possibilities and customization, but takes more time to setup. The coordinates are based on a custom UI grid, so only basic math is required to position your controls.

Both formats are handled a little differently and have unique control types, so the control arguments vary a bit.

##### *`fnc_dialog`*
```
Creates the SDF dialog. Detects if using list or grid formats.

Parameters (list format):
0: Title <STRING>
1: Content <ARRAY>
    [
        0: Control type <STRING>
        1: Description <STRING | ARRAY>
        2: Value data
        3: Force default value (Optional, default: true) <BOOL>
        4: 'onValueChanged' (Optional, default: {}) <CODE>
            0: _currentValue <BOOL | SCALAR | STRING>
            1: _customArguments <ANY>
            2: _ctrl <CONTROL>
        5: Enable Condition (Optional, default: {true}) <CODE>
            0: _currentValue <BOOL | SCALAR | STRING>
            1: _customArguments <ANY>
            2: _ctrl <CONTROL>
    ]
2: Close code (Optional, default: {}) <CODE | ARRAY>
    0: _onConfirm <CODE>
    1: _onCancel <CODE>
3: Custom arguments (Optional, default: []) <ANY>

Parameters (grid format):
0: Dialog size [w,h] <ARRAY>
1: Content <ARRAY>
    [
        0: Position [x,y,w,h] <ARRAY>
        1: Control type <STRING>
        2: Description <STRING | ARRAY>
        3: Value data
        4: Force default value (Optional, default: true) <BOOL>
        5: 'onValueChanged' (Optional, default: {}) <CODE>
            Arguments:
            0: _currentValue <BOOL | SCALAR | STRING>
            1: _customArguments <ANY>
            2: _ctrl <CONTROL>
        6: Enable Condition (Optional, default: {true}) <CODE>
            Arguments:
            0: _currentValue <BOOL | SCALAR | STRING>
            1: _customArguments <ANY>
            2: _ctrl <CONTROL>
    ]
2: 'Escape' close code (Optional, default: {}) <CODE>
3: Custom arguments (Optional, default: []) <ANY>
```

##### *`fnc_close`*
```
Closes the dialog. Used primarily in the grid format for buttons.

Parameters:
0: Close code <CODE>
1: Cache values <BOOL>
```

## Advanced functions:

##### *`fnc_getControl`*
```
Grabs the control UI object from provided control index.

Parameters:
0: Control index <SCALAR>
```

##### *`fnc_getValue`*
```
Gets the current value of a control from provided control index

Parameters:
0: Control index <SCALAR>
```

##### *`fnc_setDescription`*
```
Changes a control's description text and tooltip

Parameters:
0: Control index <SCALAR>
1: Description <STRING | ARRAY>
```

##### *`fnc_setEnableCondition`*
```
Changes a control's enable condition

Parameters:
0: Control index <SCALAR>
1: Enable Condition <CODE>
```

##### *`fnc_setOnValueChanged`*
```
Changes the code that executes when a control's value is updated

Parameters:
0: Control index <SCALAR>
1: 'onValueChanged' <CODE>
```

##### *`fnc_setValueData`*
```
Changes a control's value data

Parameters:
0: Control index <SCALAR>
1: Value data
```

## List format control types:

##### CHECKBOX
```
Simple checkbox

Value data: <BOOL>
Returns: <BOOL>
```

##### EDITBOX
```
Editable text box

Value data: <STRING>
Returns: <STRING>
```

##### SLIDER
```
Slider with edit box

Value data: [[min, max, decimals], default position] <ARRAY>
Returns: Slider position <SCALAR>
```

##### COMBOBOX
```
Dropdown list box

Value data: [items, default selection, return data] <ARRAY>
Returns: Selection index or return data if defined <SCALAR | ANY>
```

##### LISTNBOX
```
Large list box (style: ListNBox)

Value data: [rows, default selection, control height, return data, onDoubleClick code] <ARRAY>
Returns: Selection index or return data if defined <SCALAR | ANY>
```

##### BUTTON _or_ BUTTON1
```
A single button

Value data: <CODE>
Returns: <CODE>
```

##### BUTTON2
```
2 side-by-side buttons

Value data: [left code, right code] <ARRAY>
Returns: [left code, right code] <ARRAY>
```

##### TREE
```
A tree style list box

Value data: [tree, control height, bool: return path or data] <ARRAY>
Returns: Selection data or tree path <STRING | ARRAY>
```

##### CARGOBOX _or_ CARGOBOX1
```
Side-by-side listboxes where items can be added from the "store" to "cargo"

Value data: [items, control height, count limit, weight limit, clear cargo on value data change] <ARRAY>
Returns: Cargo items <ARRAY>
```

##### CARGOBOX2
```
Same as cargobox, but the "store" is a tree style list box

Value data: [tree, control height, count limit, weight limit, clear cargo on value data change, minimum tree input level] <ARRAY>
Returns: Cargo items <ARRAY>
```

## Grid format control types:

##### TEXT
```
Simple text with no interaction

Value data: <STRING>
Returns: <STRING>
```

##### STRUCTUREDTEXT
```
A structured text box with no interaction

Value data: <STRING>
Returns: <STRING>
```

##### CHECKBOX
```
Simple checkbox

Value data: <BOOL>
Returns: <BOOL>
```

##### EDITBOX
```
Editable text box

Value data: <STRING>
Returns: <STRING>
```

##### SLIDER
```
Slider with edit box

Value data: [[min, max, decimals], default position] <ARRAY>
Returns: Slider position <SCALAR>
```

##### COMBOBOX
```
Dropdown list box

Value data: [items, default selection, return data] <ARRAY>
Returns: Selection index or return data if defined <SCALAR | ANY>
```

##### LISTNBOX
```
Large list box (style: ListNBox)

Value data: [rows, default selection, control height, return data, onDoubleClick code] <ARRAY>
Returns: Selection index or return data if defined <SCALAR | ANY>
```

##### BUTTON _or_ BUTTON1
```
A single button with horizontally centered text

Value data: <CODE>
Returns: <CODE>
```

##### BUTTON2
```
A single button with no formatting

Value data: <CODE>
Returns: <CODE>
```

##### TREE
```
A tree style list box

Value data: [tree, control height, bool: return path or data] <ARRAY>
Returns: Selection data or tree path <STRING | ARRAY>
```

##### MAP _or_ MAP1
```
A map control to select a single position

Value data: [marker type, text, color, angle, size] <ARRAY>
Returns: Selected position <ARRAY>
```

##### MAP2
```
A map control to select an rectangular area

Value data: [brush, color] <ARRAY>
Returns: Area array [center,width,height,isRectangle] <ARRAY>
```

##### MAP3
```
A map control to select an elliptical area

Value data: [brush, color] <ARRAY>
Returns: Area array [center,width,height,isRectangle] <ARRAY>
```

##### MAP4
```
A map control allowing custom initiation code for advanced users

Value data: Init <CODE>
Returns: <ANY>
```

##### GROUP
```
Control group (WIP)

Value data: Control content <ARRAY>
Returns: <ANY>
```
