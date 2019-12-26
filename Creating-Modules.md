# Overview
This page will walk through the process for creating custom modules / editors. We will start by breaking down the module filesystem and then move into the module format.

# Module Filesystem
Paragon expects to find all data related to modules in the "Modules" directory that comes with the program. This directory is the modules filesystem. It contains four subdirectories:
* **Data**: Contains data for things like drop down menus.
* **FE13**: Contains all modules for FE13.
* **FE14**: Contains all modules for FE14.
* **FE15**: Contains all modules for FE15.

When a project is opened, Paragon will walk the directory for the project's game and open every module. Any file with a ".json" extension is considered a module. Note that Paragon will also check subdirectories. For example, for an FE14 project Paragon will search Modules/FE14/GameData if such a directory exists.

# The Module Format
Paragon modules are specified in [JSON](https://www.json.org/json-en.html). This notation provides a more structured format than Nightmare's txt format. It should make it easier to understand what each field in the module means and extend modules with new functionality.

Modules have two main sections: the header and the properties.

## Module Header
The header specifies characteristics of the module such as its name, its target file, and where to find it in the file. The module header has the following fields:
* **name**: The name of the module as it will appear in the modules list. Names **must** be unique - giving multiple modules the same name will result in errors. This field is required.
* **type**: A string indicating the type of the module. Two types are supported: "object" and "table". An object is associated with a single block of data. A table module operates on a contiguous set of objects. This field is required.
* **unique**: A boolean value indicating whether or not the module is unique. This is an optional field - if omitted, it will default to false. Unique modules have the following properties.
    * Only one instance of the module exists.
    * Associated with one, specific file. The file field must be filled out to indicate which one.
    * If the module is a table, it may be referenced by table modules.
* **entry_size**: An integer indicating the size of an object. Only required for table modules - object modules will ignore this field entirely.
* **file**: Indicates which file this module targets. This is a required field if "unique" is true. Otherwise, it's ignored.
* **location**: A specification of where the target object or table exists in the file. This is a required field. See the "Location and Count" section for more details.
* **count**: A specification of where a table count is in the target file and how large the count is in bytes. This is a required field for table modules. Otherwise, it's ignored. See the "Location and Count" section for more details.

### Location and Count
Paragon provides a few different ways to specify where data is. Paragon determines which way to use based off of the "type" field of location. The rest of the fields for location depend on the type. 

Count uses the same type and fields as location. However, for count an additional "width" field must be set to specify how big the count field is in bytes.

The location / count types and their required fields are listed below.

#### "static"
The data is at a fixed location in the file. For this type, the "address" field must be set. This field provides an integer value indicating the start of the data relative to the end of the file header. For example, if the data begins at address 0x24 relative to the beginning of the file, the address field should have a value of 4.

#### "dynamic"
The data is at a location indicated by a pointer. For this type, the "address" field is an integer value indicating the location of the pointer relative to the end of the file header.

An optional "offset" field can be specified. This field is an integer value which will be added to the pointer when calculating the data's location. For example, if the offset is set to 16 and the pointer's value is 100, the calculated location of the data is 110. If this field is omitted, it defaults to 0.

#### "sov_skip"
A special case to handle FE15's BIN files. The file begins with a specification of the data type it contains. The data the module edit occurs immediately after the specification.

Like dynamic, an optional offset field can be specified.

## Properties
The properties specifies the fields of the target object(s). Properties are specified as a dictionary where keys are the property names and values are a description of the property. The type field determines the properties type. For most property types, the editor field determines what editor Paragon will offer users for the property.

Each property occurs immediately after the previous one. Hence, you cannot leave "blank" areas between properties.

The following property types are available:

### "buffer"
A contiguous set of bytes. For this property, the "length" field must be set. This field is an integer value which indicates how many bytes the buffer contains.

The following editors are available for this property type:

#### "hexfield"
A masked line edit which restricts input hexadecimal characters. This is the default editor.

#### "stats"
Only available for buffer of eight bytes. Provides a spinbox for each byte / stat in the buffer. This is a convenience editor to avoid creating a separate property for each character stat.

### "f32"
A 32-bit floating point number. No additional fields are available for this property.

### "i8"
A signed 8-bit integer.

The following custom editors are available for this property type:

#### "combobox"
A drop down menu with a finite set of choices. The "data" field indicates the name of the file (without the .json extension) that specifies the menu items. See the existing data files for examples.

### "i16"
A signed 16-bit integer.

The following custom editors are available for this property type:

#### "combobox"
A drop down menu with a finite set of choices. The "data" field indicates the name of the file (without the .json extension) that specifies the menu items. See the existing data files for examples.

### "i32"
A signed 32-bit integer. No additional fields are available for this property.

### "mapped"
A string value which should be stored in pointer 2 when the target file is saved.

This property has two optional fields: "display" and "fallback_display". If "display" is true, the value in this field will be displayed in lists and menus when referring to its object. If "fallback_display" is true, the value in this field will be displayed in lists and menus when referring to its object if the "display" field's value is null or empty.

No custom editors are available for this property.

### "message"
A key string and a value string associated with an entry in a message archive. The field will read the key from the target file and use it to retrieve the value from the target message archive.

The "file" field **must** be set to the path of the target message archive in the ROM. This path will be localized, so you should use the path in the Japanese version. For example, for FE14 a message property that wants to edit "m/@E/GameData.bin.lz" in an American ROM should have a "file" value of "m/GameData.bin.lz". Paragon will automatically localize the path for whatever language the user's project is set to.

This property has two optional fields: "display" and "fallback_display". If "display" is true, the value in this field will be displayed in lists and menus when referring to its object. If "fallback_display" is true, the value in this field will be displayed in lists and menus when referring to its object if the "display" field's value is null or empty.

This property has no custom editors.

### "pointer"
A pointer to an object. This property must specify a "size" indicating the size of the object it points to in bytes. Like modules, pointer properties must provide a dictionary of properties that describe the object they point to. Unlike modules, this properties dictionary cannot contain pointer properties. In other words, you may not nest pointers.

### "reference"
A reference to an entry in another table module. The "target_module" field must provide the name of the module this field references. The "target_property" field must provide the name of the property this reference uses to refer to the entry in the target module.

For example, entries in the FE14 character module refer to skills in the FE14 skill module by ID. So the target module field is "Skills" and the target property field is "ID".

No custom editors are available for this property.

### "string"
A pointer to a string value.

This property has two optional fields: "display" and "fallback_display". If "display" is true, the value in this field will be displayed in lists and menus when referring to its object. If "fallback_display" is true, the value in this field will be displayed in lists and menus when referring to its object if the "display" field's value is null or empty.

No custom editors are available for this property.

### "u8"
An unsigned 8-bit integer.

The following custom editors are available for this property:

#### "spinbox"
The default spinbox for numbers. An optional "hex" field can be specified to have the spinbox use hexadecimal

#### "combobox"
A drop down menu with a finite set of choices. The "data" field indicates the name of the file (without the .json extension) that specifies the menu items. See the existing data files for examples.

#### "bitflags"
A set of up to 8 checkboxes indicating a bit in the property. The "flags" field must provide a list of names for each flag. If less than 8 flags are specified, no checkboxes will be shown for them. Likewise, Paragon will treat them as zero-values when determining the value in the editor.

### "u16"
An unsigned 16-bit integer.

The following custom editors are available for this property:

#### "spinbox"
The default spinbox for numbers. An optional "hex" field can be specified to have the spinbox use hexadecimal

#### "combobox"
A drop down menu with a finite set of choices. The "data" field indicates the name of the file (without the .json extension) that specifies the menu items. See the existing data files for examples.

# Development Tips
Paragon will not display an error message if a module fails to open - instead, the module will not appear in the modules list on the main screen.

To debug a module that doesn't appear on the main screen, use the log file (paragon.log). The log gives a detailed breakdown on everything that happens when Paragon runs. For modules, it will display various messages throughout the parsing process so that you can determine where your module fails. If a module fails to open, you should also get a stack trace.

When in doubt, use the existing modules as a reference.