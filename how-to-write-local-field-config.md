# Introduction

Since it is common for libraries to use locally defined MARC fieds, a lookup tool for MARC that did not allow users to add custom fields would be drastically less useful than it needs to be, this library has the ability to add a local_marc_fields.ini file in the user's config directory

## Steps to follow

1. Create a directory called marcFieldLookup in your user config directory like so
1. Create a file called marc_local_fields.ini in that that new directory

```bash
$ mkdir ~/.config/marcFieldsLookup
$ touch ~/.config/marcFieldsLookup/marc_local_fields.ini
```

1. open the new file and add field definitions like so

```bash
$ vim ~/.config/marcFieldsLookup/marc_local_fields.ini
```

The config file must conform to the configobj INI file format described [here](http://configobj.readthedocs.io/en/latest/configobj.html#the-config-file-format)

## Example config file

```python
[996]
tag=996
label=a custom MARC field
repeatable=false
    [subfields]
        [[a]] 
        tag=a
        label=a subfield for the custom field
        repeatable=false
        [[b]]
        tag=b
        label=another subfield for custom field 9996
        repeatable=false
[900]
tag=900
label=another custom MARC field
repeatable=false
```
### Rules to follow when writing your marc_local_fields.ini

1. The top sections must be MARC field numbers.
1. Every MARC field MUST have a tag key, a label key and a repeatable key.
1. Value of repeatable key MUST be either true or false.
1. Every MARC field MAY have a subfields sub-section indented 4 spaces from the MARC field section that it applies to.
1. Every subfields subsection MUST have at least 1 subfield.
1. Subfields must have the section name be the subfield code.
1. Every subfield must have a tag key, a label key and a repeatable key.
1. Subfield repeatable key value has same restriction as MARC field repeatable key value.
1. The value of tag key must be the same as the field or subfield that it is part of.