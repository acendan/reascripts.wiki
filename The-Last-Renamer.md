# Documentation ![toolbar_square_lastrenamer_icon](https://github.com/user-attachments/assets/35e926cd-3525-4179-ac74-5b16cc62cdaa)

Welcome to The Last Renamer documentation!

This page primarily serves as the docs for the YAML specification which defines a custom naming scheme. Before diving in, a bit of housekeeping:

- Stephen Schappler put together a nice little toolbar icon for The Last Renamer! Simply unzip it in your REAPER install's `/Data/toolbar_icons` folder, and the icon should show up in Reaper's toolbar icon customization panel. Download it here if you're interested: [LastRenamerToolbarIcon.zip](https://github.com/user-attachments/files/17199235/LastRenamerToolbarIcon.zip)
- If anything on this page is outdated or confusing, please reach out to me at: aaron.cendan@gmail.com. 

Above all else, I want this page to stay as up-to-date and useful as possible!

# Naming Convention Scheme

This section describes the YAML spec for defining naming conventions, referred to as a **scheme**. 

A few things worth noting before diving into the spec:

- Required fields are denoted with an asterisk (*). 
- When making or modifying a scheme, I encourage using the "Validate Scheme" button in the Settings tab of The Last Renamer to ensure it can be loaded properly. The error messages provided by the 3rd party YAML parsing library are relatively vague, so I recommended clicking "Validate Scheme" as early and often as possible to more easily catch problems.
- If you add comments to your YAML file, only use in-line comments at the end of a line. Avoid placing comments on their own new line if possible. I also recommend avoiding all special characters inside of your comment. `# a useful comment`
- While single-word strings don't _need_ to be wrapped in double quotes, if you have any spaces in your strings (particularly in arrays), please encapsulate them like this: `[Thing, "Another Thing"]`

If you have never worked with YAML before, [I strongly recommend watching this video](https://www.youtube.com/watch?v=BEki_rsWu4E) for a brief rundown on the terminology and general usage before diving in!

## Root

At the root level of your scheme (i.e. at the very top, without indentation), there are:

- `title`*: The title of the naming convention.
- `separator`*: The **character** used to separate fields of the name.
- `illegal`: An optional **list of characters** that are not allowed in the name. If absent, a basic list of illegal characters is used.
- `find`: An optional **list of characters** to find in the generated name. Requires an accompanying `replace`. Pro tip: you can use [Lua patterns](https://www.lua.org/pil/20.2.html) like `%s+`, which matches multiple consecutive spaces.
- `replace`: An optional **character** used to replace the character(s) in the `find` list. Requires an  accompanying `find`.
- `maxchars`: An optional **integer** for the maximum number of characters allowed in the generated filename.
- `dupes`: An optional **boolean** to allow for the same value in multiple fields. If `true`, duplicates are allowed. If `false` or absent, duplicates are not permitted.
- `notesmode`: An optional **string** to enable the display of notes at the bottom of the form. If set to "All", then all fields in your scheme that have a `note` property will be listed in the notes section. If set to "Last", then only the last field's note will be displayed (overwriting the ones above it in the form). This feature can be useful for displaying things like loudness targets or suggested render directory for a particular category of sound.
- `$helloWorld`, `$customThing`, `$blahBlahBlah`: **(v2.30+)** Before defining your fields below, you can set up custom wildcards here! These are particularly useful when you have long lists that are copy-pasted throughout your scheme. Think of it like an automatic find-and-replace; refer to example scheme for demo.
- `fields`*: The unique parts of a name that, together, define a scheme.

## Fields

The `fields` property is a list of field definitions. Each field can have the following properties:

- `field`*: The name of the field.
- `value`*: The type of data used for `value` defines the `type` of input, whether that's a dropdown, text input, checkbox, or enumeration. The following documentation sections describe all possible `value` types. 
- `help`: A description of the field, which will be used for the "(?)" icon next to the field, if present.
- `capitalization`: Optional capitalization for this field. Can be either: "UPPER", "lower", "Title", "Pascal" or absent to skip automatic capitalization (PascalCase is like Title Case without spaces).
- `required`: If present and set to `true`, then this field is marked as required in the form (with a red asterisk). Fields are not required by default.
- `skip`: If present and set to `true`, then this field will have no impact on the resulting name. This is primarily useful when making nested, interdependent fields (see below).
- `separator`: If present and set to a string, then this will override the default separator defined at the root level of your scheme.
- `note`: If present and set to a string, then this will show a note at the bottom of the renaming form based on the global `notesmode` property above. 
- `fields`: A list of nested field definitions or sub-fields. _These can only be used when the parent is a dropdown or a checkbox!_
- `id`: This is used in nested fields as a mechanism of ensuring this field only shows up if its parent is set to a specific value. 
    - If a nested field is underneath a dropdown and uses a string like `id: Animals`, then that field will only show up if the parent dropdown that contains it is set to `Animals`. If a nested field uses a table of strings, like `id: [Cars, Trucks, Motorcyles]`, then it will show up if the parent dropdown is set to _any_ of the ids listed.
    - If a nested field is underneath a checkbox and uses a boolean like `id: true`, then that field will only show up if the parent checkbox is toggled on! If you want the nested field to appear regardless of the state of its parent checkbox, simply remove the `id` field. 

## String - Text Inputs

![image](https://github.com/user-attachments/assets/df65b737-2a4c-48f1-a3b2-6b15b309b9b6)

If `value` is a string, like `value: "Hello World"`, then the field will be presented as a text input box.

The string used will serve as the default text in that field when users open The Last Renamer. If you don't want a default string, then `value: ""` will start out blank. I recommend pairing this with a placeholder `hint`, see below.

In addition to the normal `field` criteria, text inputs can also have:

- `hint`: A greyed-out placeholder string used when this field has been cleared out.

## Array of Strings - Dropdowns

![image](https://github.com/user-attachments/assets/f33a2722-1add-4494-903d-dd0fc6cdb560)

If `value` is an array of strings, like `value: [Phones, "Personal Computers", Cameras]`, then the field will be presented as a dropdown. 

As mentioned in the nested `fields` definition above, dropdowns are also very powerful when creating interdependent fields. Refer to the example scheme files for reference.

In addition to the normal `field` criteria, dropdowns can also have:

- `short`: An array of strings (typically used for shorthand or abbreviations) to replace the selected dropdown with in the resulting filename.
- `default`: An integer for the one-based index of the value to automatically select on load (if nothing was selected previously). For example, `default: 2` would select "Computers" from the list above. 

Side note: some code formatters like to append a trailing comma to the last element in a list. Please disable this setting in your formatter of choice or remove the additional commas by hand. If present, the parser will likely complain with something like: `ParseError: unexpected token ']'`

## Boolean - Toggles/Checkboxes 

![image](https://github.com/user-attachments/assets/bee9a8c0-b581-427e-a675-be9e92dbd3c3)

If `value` is a boolean, like `value: true`, then the field will be used for a checkbox.

As mentioned in the nested `fields` definition above, checkboxes are also very powerful when creating interdependent fields. Refer to the example scheme files for reference.

In addition to the normal `field` criteria, toggles can also have:

- `btrue`*: The value to use if the field is true. For example, `btrue: "lp"` could add "lp" to looping sounds.
- `bfalse`*: The value to use if the field is false. For example, `bfalse: ""` could skip adding anything to non-looping sounds.

## Integers - Enumeration 

![image](https://github.com/user-attachments/assets/c674ac2c-6a39-495e-8220-3b6036a89b2a)

If `value` is an integer, like `value: 1`, then the field will be used for enumeration. This means that for each target being processed, the number will increment upwards from the current value. I can't see a reason to start incrementation with something other than 1, but if you really want to start counting from 1000, be my guest.

In addition to the normal `field` criteria, enumerations can also have:

- `zeroes`: The number of leading zeroes to pad at the start of your enumeration. For example, `zeroes: 1` means the 7th item would have "07" in the name. 
- `singles`: If present and set to `true`, this enforces adding an enumeration (i.e. "01") to naming targets, even when it is the _only_ thing being processed. By default (or absent), enumeration is skipped on standalone targets.

# VS Code Schema

![image](https://github.com/user-attachments/assets/e3466073-e492-4d9a-b7b0-2fb6fb75e625)

Special thanks to Xan Williams for putting together the JSON Schema for VS Code! To install and use it for syntax highlighting and YAML validation:

1. In VS Code, go to File > Preferences > Settings
2. Search for `Yaml: Schemas` then click the `Edit in settings.json` hyperlink
3. In the newly created "yaml.schemas" field, add the path to the JSON schema file included with this repository, followed by the wildcard phrase to match with `*yaml` files. It should look something like: `"C:\\REAPER\\reascripts\\Various\\VSCode\\last_renamer_schema.json": "*.yaml"`. That file path will depend on your OS and wherever you install scripts via ReaPack.

If all worked out, then after saving the Settings file you can open one of your YAML scheme files and, in the lower right of VS Code, you should see "The Last Renamer YAML Syntax Schema"! 
