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

## Default Settings

It can be helpful to document the defaults soon after the header - here is an example:

```
#----------------------------------------------------------------#
# Define the color for the banner                                #
#   5 - purple                                                   #
#  12 - blue shade                                               #
#  33 - darker blue                                              #
#  46 - green                                                    #
#  51 - turq shade                                               #
#----------------------------------------------------------------#
COLOR=51

export GUM_INPUT_PROMPT_FOREGROUND="#$COLOR"
export GUM_INPUT_PLACEHOLDER=". . ."
export GUM_IMPORT_PROMPT="* "
export TERM=xterm-256color

#----------------------------------------------------------------#
# Define the TAG REDIR for our needs                             #
#----------------------------------------------------------------#
export _TAG_REDIR_IN=txt
export _TAG_REDIR_OUT=txt
export _TAG_REDIR_ERR=txt
```

The first part allows the installer of the package to change the default color used by `gum`.

The exports are to define some of the `gum` environment variables and to set the terminal type to `xterm-256color` which I've found to be needed for the colors to work (I could be wrong and/or there may be a better terminal).

The last part is something that was discovered when working with some shell commands as a requirement. They may not be required for all projects but it can't hurt (that I've found so far).

