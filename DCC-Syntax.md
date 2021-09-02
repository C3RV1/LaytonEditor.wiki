DCC is a language created to store gds scripts in a human-readable way. The name means from `Data and Code Container` due to its ability to hold both data and code together.

DCC data can be of the following types:
* string (delimited by quotes)
* int (decimal or hexadecimal preceded by 0x)
* float
* bool (true or false)
* null

The content of a DCC file is divided into groups. Groups are defined like:

```
group_name: [
    <group data>
]
```

Comments can also be added with `#`.

Each group can hold 3 different content: unnamed data, named data and calls.

## Unnamed Data

Unnamed data is data for which the order matters. It's the equivalent of list data. An example within a group would be:

```
group_unnamed: [
    ="Unnamed data"
    ="Unnamed data2"
]
```

## Named data

Named data is data for which the order doesn't matter, but rather the identifiers. It's the equivalent of dictionary data. An example within a group would be:

```
group_named: [
    named_1: "data"
    named_2: "data2"
]
```

## Calls
Calls are what hold the actual code of the script. Calls can have unnamed parameters, but can't have named nor calls as parameters. An example of a call within a group would be:

```
script: [
    call_1("param_1", "param_2")
]
```

## Using previously defined named variables

Named variables can be referenced in function calls and they will take the same value as the declaration. This can be used to avoid having to change all values throughout the code.

Note: when compiling these references will be lost.

Example:
```
group: [
    var1: 10
    var2: 20
]

script_test: [
    # Will be replaced with call_2(10, 20)
    call_2(group.var1, group.var2)
]
```