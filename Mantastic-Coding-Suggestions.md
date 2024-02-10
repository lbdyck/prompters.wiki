# Requirements

`mantastic` requires the use of `gum` that is available for most Linux distributions and is available via the **z/OS Open Tools** `zopen` installer.

The only other requirement is the creativity of the developer.

# Coding Suggestions

These are suggested, or sample, routines for use in a *prompter*:

## Header

Every coding file needs a header to document the name of the file, function, syntax, examples, dependencies, etc. This is one example:

```
#----------------------------------------------------------------#
# Name: name                                                     #
#                                                                #
# Purpose: Describe the function or purpose of the command       #
#                                                                #
# Syntax:  command parameters                                    #
#                                                                #
#          parameter-1   explanation/sample                      #
#          parameter-2   explanation/sample                      #
#                                                                #
# Dependencies:  gum                                             #
#                                                                #
# Platforms:     Any shell where less or gum are installed       #
#                                                                #
# Author/Contributors (or whom to blame for this)                #
#   names and optional contact info                              #
#                                                                #
# Change History (top down):                                     #
#----------------------------------------------------------------#
# Repository: url for the repo                                   #
#----------------------------------------------------------------#
# Copyright by name year                                         #
#----------------------------------------------------------------#
```