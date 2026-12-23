BPM Library: INI
================

Read INI files into memory, then list sections and keys, get and set values, remove them, or write the INI back out as a string. Uses [bpm](https://github.com/bpm-rocks/bpm) for packaging; it needs the [array](https://github.com/bpm-rocks/array), [assign](https://github.com/bpm-rocks/assign), [is](https://github.com/bpm-rocks/is) and [string](https://github.com/bpm-rocks/string) libraries.

    #!/usr/bin/env bash
    . bpm
    bpm::include ini

    ini::prefix prefix
    ini::parse "$prefix" "$(cat settings.ini)"
    ini::get sections "$prefix"            # ("" "SERVER" ...)
    ini::getLast port "$prefix" server port    # "8080"
    ini::getAll hosts "$prefix" server alias   # every "alias=" line, in order
    ini::set "$prefix" server host example.com
    ini::toString text "$prefix"

Section and key names are case insensitive unless the file is parsed with `ini::parse --keep-case`. Every function stores its result in the variable named by the first argument, so no subshell is needed.


Installation
============

Add to your `bpm.ini` file the following dependency.

    [dependencies]
    ini=^2.3.0

Run `bpm install` to add the library with its dependencies. Finally, use it in your scripts.

    #!/usr/bin/env bash
    . bpm
    bpm::include ini

`bpm::include ini` loads `is`, `assign`, `strict`, `array` and `string` first. Programs that use it can be built into one file with `bpm bundle`. Without bpm, source `libis`, `libassign`, `libstrict`, `libarray`, `libstring` and then `libini`.


Requirements
============

* Bash 3.2 or newer.
* bpm 2.x (`bpm=>=2.0.0 <3.0.0` in `bpm.ini`). bpm 1.x installs ini 1.x.
* [array](https://github.com/bpm-rocks/array), [assign](https://github.com/bpm-rocks/assign) and [is](https://github.com/bpm-rocks/is) `^2.0.0`, and [string](https://github.com/bpm-rocks/string) `^3.0.0`.
* No external commands.


Example
=======

Assume we have the following INI file, `example/test.ini`.

    [section name]
    key1=value1

    [Section Name]
    key 2 = value 2

    [repeated]
    key=value1
    key=value2
    key=value3
    feeling=happy
    key=value4

Here is the bulk of a script that reads the file and displays information. The full script is `example/test-script`.

    . bpm
    bpm::include ini

    # Get a unique prefix for loading the file
    ini::prefix prefix

    # Load the file into memory.
    ini::parse "$prefix" "$(cat ./test.ini)"

    # Get the list of section names.
    ini::get sectionNames "$prefix"
    set | grep ^sectionNames=
    # sectionNames=([0]="" [1]="SECTION NAME" [2]="REPEATED")

    # Get the keys, note that the section is not case sensitive.
    ini::get keys "$prefix" "section name"
    set | grep ^keys=
    # keys=([0]="KEY1" [1]="KEY 2")

    # Get the values and note that keys are not case sensitive.
    ini::get key1 "$prefix" "section name" KEY1
    set | grep ^key1=
    # key1=value1
    ini::get key2 "$prefix" "section name" "Key 2"
    set | grep ^key2=
    # key2='value 2'

Repeated keys (`key` in `[repeated]`) become an array of all their values. Repeated sections are merged.

Lines that start with `#` or `;` are comments.

Prefixes and target variable names must be plain variable names (letters, digits and underscores, not starting with a digit). The functions return 1 for anything else, so a name such as `z[$(cmd)]` can never run code. Use `ini::prefix` to get a prefix.


Repeated keys
=============

A key that is written more than once keeps every value, in the order of the file, even when its section is repeated. Two functions read keys whatever their count:

* `ini::getAll TARGET PREFIX SECTION KEY` always sets an array: every value in order, one value for a single key, or no values for a missing key. The target is replaced as a whole.
* `ini::getLast TARGET PREFIX SECTION KEY` sets a string: the last value, as most INI readers do for keys that should be written once, or an empty string for a missing key.

For this file:

    [alpha]
    path = ~/old
    path = ~/src/alpha
    tag = v1.0
    tag = v1.1

the functions give:

    ini::getAll tags "$prefix" alpha tag       # tags=("v1.0" "v1.1")
    ini::getLast path "$prefix" alpha path     # path="~/src/alpha"

`ini::get` still returns a string for a single value and an array for a repeated key. It writes a string into the target without clearing it, so a target that held a longer array keeps its other elements. Prefer `ini::getAll` and `ini::getLast` for keys.


Keeping the case of names
=========================

By default, section and key names are uppercased: `[Alpha]` and `[ALPHA]` are the same section, lookups ignore case, and lists of sections and keys are in upper case. Only the ASCII letters `a` to `z` are folded, and the result does not depend on the locale: `[Ä]` and `[ä]` are two different sections, and `[straße]` is stored as `STRAßE`. (Before 2.2.0, other letters were folded too on Bash 4.2 and newer, depending on the locale, so the same file could give different names on different machines.) To keep names as they are written, parse with `--keep-case`:

    ini::parse --keep-case "$prefix" "$(cat projects.ini)"
    ini::get sections "$prefix"            # ("" "Alpha" "beta")
    ini::getLast path "$prefix" Alpha path

With `--keep-case`, names are compared exactly: `[Alpha]` and `[alpha]` are two sections, and `ini::get`, `ini::getAll`, `ini::getLast`, `ini::set` and `ini::remove` need the name as written. The setting belongs to the prefix; it lasts until the prefix is parsed again (with or without the option) or removed with `ini::remove PREFIX`. To build an INI with `ini::set` that keeps case, start with `ini::parse --keep-case "$prefix" ""`.

Names are only ever used as data. They are hex encoded to make the variable names, in either mode, so names such as `a$(touch x)`, `a;b`, `../x` or names with spaces are safe and come back unchanged.


Backslashes and equals signs
============================

Lines are read as they are. A backslash is an ordinary character: `path=C:\temp\` gives `C:\temp\`, and a line that ends with a backslash is not joined with the next line. A key's value is everything after the first `=`, so `token=abc=` gives `abc=`. The last line does not need to end with a newline.

Before 2.1.0, a backslash escaped the next character (`\\` was one backslash), a backslash at the end of a line joined it with the next line, and a single `=` at the end of a value was dropped. Files that used `\\` for one backslash now get two.


API
===

[//]: # (AUTOGENERATED FROM libini - START)

`ini::get()`
------------

Retrieves a list of sections, list of keys, or a key's value.

* $1 - Target variable.
* $2 - Prefix, required.
* $3 - Section, optional. Required if you want to access a key.
* $4 - Key name, optional

Examples

    # Assume the following INI file:
    #
    # [sectionName]
    # keyName = theValue

    ini::parse INI "$iniFileContents"
    ini::get target INI
    set | grep ^target=
    # target=([0]="" [1]="SECTIONNAME")

    ini::get target INI sectionName
    set | grep ^target=
    # target=([0]="KEYNAME")

    ini::get target INI sectionName keyName
    # target="theValue"

A key's value is a string when the key is written once and an array when it is repeated. A string is written into the target without clearing it first, so if the target already holds an array, the other elements stay. Use `ini::getAll` or `ini::getLast` to read keys, especially keys that may be repeated.

Returns 1 if the target or prefix is not a valid variable name.


`ini::getAll()`
---------------

Retrieves every value of a key as an array, in the order they appeared. A key that is written once gives an array with one value and a missing key gives an empty array. The target is always replaced as a whole, so this is the safe way to read keys that may be repeated, such as several `tag=` lines.

* $1 - Target variable.
* $2 - Prefix, required.
* $3 - Section, required.
* $4 - Key name, required.

Examples

    # [alpha]
    # tag = v1
    # tag = v2

    ini::getAll tags INI alpha tag
    # tags=([0]="v1" [1]="v2")

    ini::getAll tags INI alpha missing
    # tags=()

Returns 1 if the target or prefix is not a valid variable name or if an argument is missing.


`ini::getLast()`
----------------

Retrieves the last value of a key as a string. Use this for keys that should only be written once: when a key is repeated, the last one wins, as in most INI readers. A missing key gives an empty string.

* $1 - Target variable.
* $2 - Prefix, required.
* $3 - Section, required.
* $4 - Key name, required.

Examples

    # [alpha]
    # path = old
    # path = ~/src/alpha

    ini::getLast path INI alpha path
    # path="~/src/alpha"

Returns 1 if the target or prefix is not a valid variable name or if an argument is missing.


`ini::keyName()`
----------------

Encode a prefix, section and key in order to generate a safe variable name for Bash. Section names and key names are case insensitive unless the INI was parsed with `--keep-case` (see `ini::parse`).

* $1 - Target variable for the generated name.
* $2 - Prefix for environment variables, required.
* $3 - Section, optional. Required if you want to access a key.
* $4 - Key name, optional.

Examples

    ini::keyName name INI sec key
    # name="INI_534543_4B4559"

Returns 1 if the target or prefix is not a valid variable name.


`ini::parse()`
--------------

Parses an INI file into the environment.

* --keep-case - Optional. Keep the case of section and key names. They are

    stored as written and looked up exactly, so `[Alpha]` and
    `[alpha]` are two sections. Every function that uses this
    prefix follows the setting until the prefix is parsed again
    or removed with `ini::remove PREFIX`.

* $1 - Prefix for environment variables that will be assigned.
* $2 - INI file contents

Lines starting with `#` or `;` (after leading whitespace) are comments and are ignored. Comments after a value are kept as part of the value. Every other line is read as it is: a backslash is an ordinary character, so `path=C:\temp\` keeps both backslashes, and a line that ends with a backslash is not joined with the next line. (Before 2.1.0, a backslash escaped the next character and joined lines.) A key's value is everything after the first `=`. Spaces around names and values are removed. The last line does not need to end with a newline.

Variables are stored in memory, encoded in hex to ensure the variable names are valid variables.

    PREFIX=(array of unencoded section names)
    PREFIX_SECTIONENCODED=(array of unencoded key names)
    PREFIX_SECTIONENCODED_KEYENCODED=value

Sections are listed in the order their headers first appear, once each, including sections that have no keys. (Before 2.3.0, a section was listed only once it had a key, so `[name]` alone was not listed and sections were in the order of their first key.)

Duplicated section names are merged together. Duplicated keys will have their values changed into an array so all of the values will be captured, in order; read them with `ini::getAll` (every value) or `ini::getLast` (the last value, for keys that should only be written once). For example, the INI on the left will be parsed into variables similar to the right side. Keep in mind that section names and keys are case insensitive unless `--keep-case` is used; then the names keep their case and only names that are written the same are merged.

    [Section1]       PREFIX=(SECTION1 SECTION2
    Key=value
    kEy=value2       PREFIX_SECTION1=(KEY)

    [Section2]       PREFIX_SECTION2=(ANOTHER)
    another=value
                     PREFIX_SECTION1_KEY=(value value2 value3)
    [SECTION1]
    KEY=value3       PREFIX_SECTION2_ANOTHER=value

You should not use the generated environment variables directly. Instead, use the other utility functions (eg. `ini::get`) to access the values.

The prefix must be a plain variable name (letters, digits and underscores, not starting with a digit). Use `ini::prefix` to get one that is not in use; a prefix that matches a variable used inside these functions, such as `value` or `sections`, does not work.

Examples

    ini::prefix prefix
    ini::parse --keep-case "$prefix" $'[Alpha]\nPath = ~/src/alpha'
    ini::get sections "$prefix"
    # sections=([0]="" [1]="Alpha")
    ini::getLast path "$prefix" Alpha Path
    # path="~/src/alpha"

Parsing into a prefix that is in use replaces what it held.

Returns 1 if the prefix is not a valid variable name.


`ini::prefix()`
---------------

Generates a unique INI file prefix that has not yet been used.

* $1 - Destination variable name for the INI prefix.

Returns 1 if the destination is not a valid variable name.


`ini::remove()`
---------------

Removes a key from a section or a section from a loaded INI. Frees up memory by unsetting environment variables. If no section is specified, removes all of the INI from memory.

Removing the root section (the section named "") removes its keys but keeps the section, so keys added to it later are still written first.

* $1 - Prefix for environment variables, required.
* $2 - Section name, optional.
* $3 - Key name, optional.

Returns 1 if the prefix is not a valid variable name.


`ini::set()`
------------

Assigns a value to a property

This will set the value if it isn't already assigned. If it is assigned, it will add the value to the array in memory.

* $1 - Prefix for environment variables, required.
* $2 - Section name, required.
* $3 - Key, required.
* $4 - Value, required.

Returns 1 if the prefix is not a valid variable name.


`ini::toString()`
-----------------

Transfers the in-memory contents of the INI file back into a string.

You will lose all of your comments that were in the INI file. The order of the sections may not be preserved. The order of the keys may not be preserved. Any values that were overwritten in the original INI file shall be eliminated.

Think of it as a cleansing to see what's really parsed instead of losing data. A section with no keys is written as its header alone. (Before 2.3.0, sections with no keys were left out.)

* $1 - Destination variable name for the string.
* $2 - INI prefix

Returns 1 if the destination or prefix is not a valid variable name.



[//]: # (AUTOGENERATED FROM libini - END)


Upgrading from 2.2.x
====================

Version 2.3.0 lists sections that have no keys. A `[name]` line with nothing under it used to be left out of `ini::get sections PREFIX` and `ini::toString`; it is now listed, and sections are listed in the order their headers first appear instead of the order of their first key. Scripts that loop over sections and expect every section to have keys should check for an empty key list.

Parsing is much faster for large files: the time now grows linearly with the number of sections instead of with its square (on Bash 3.2, a 300-section file went from 11.3 s to 1.6 s and a 1000-section file from 89 s to 7.7 s). Parsing into a prefix that is already in use now clears it first, so nothing from the earlier contents is left behind.

It depends on [string](https://github.com/bpm-rocks/string) `^3.0.1`, which encodes names byte by byte in every locale, so ini no longer needs its own workaround.


Upgrading from 2.1.x
====================

Version 2.2.0 depends on [string](https://github.com/bpm-rocks/string) `^3.0.0`, which is much smaller because its Unicode case tables moved to a separate library. Without `--keep-case`, section and key names are folded with ASCII rules only, the same on every machine and locale. Files whose names only use ASCII letters, digits and punctuation give the same results as before. Names with other letters, such as `[Ä]` and `[ä]`, used to be one section on Bash 4.2 and newer in a UTF-8 locale and are now two; parse with `--keep-case` and use one spelling if you need exact control.

It also fixes names with non-ASCII letters when `LC_ALL` is a UTF-8 locale on Bash 3.2: names were encoded one character at a time using only the first byte, so `[é]` and `[è]` (and `[ä]` and `[Ä]`) were the same section. Names are now always encoded byte by byte, in every locale.


Upgrading from 1.x
==================

The functions and their results are the same as in 1.2.1. Version 2.0.0 is packaged for bpm 2:

* It needs bpm 2.0.0 or newer (`bpm=>=2.0.0 <3.0.0`). Install bpm 2 and depend on `ini=^2.0.0`.
* `libini` no longer runs `. bpm` and `bpm::include` for its dependencies when it is loaded. `bpm::include ini` loads `array`, `assign`, `is` and `string` (and `strict`) from `bpm.ini`. If you source `libini` yourself, source its dependencies first.


License
=======

This project is placed under an [MIT License](LICENSE.md).
