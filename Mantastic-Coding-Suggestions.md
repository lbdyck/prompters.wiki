# Requirements

`mantastic` requires the use of `gum` that is available for most Linux distributions and is available via the **z/OS Open Tools** `zopen` installer.

The only other requirement is the creativity of the developer.

# Coding Suggestions

These are suggested, or sample, routines for use in a *prompter*. These examples are copied from the `mantastic` code:

## Header

Every coding file needs a header to document the name of the file, function, syntax, examples, dependencies, etc. This is one example:

```
#----------------------------------------------------------------#
# Name: mantastic                                                #
#                                                                #
# Purpose: Provide the shell user with an easy to use prompt     #
#          to find and display man pages.                        #
#                                                                #
# Syntax:  mantastic man-string                                  #
#                                                                #
#          man-string is either a manpage or string to search    #
#                     in the man database                        #
#          -d         will just display the man page             #
#                     the specific man command                   #
#          -h, -help  display help information                   #
#                                                                #
# Dependencies:  gum plus less or more                           #
#                mandb - must be run after any install/upgrade   #
#                        of shell packages                       #
#                                                                #
# Platforms:     Any shell where less or gum are installed       #
#                                                                #
# Author/Contributors (or whom to blame for this)                #
#   Lionel B. Dyck (lbdyck@gmail.com)                            #
#                                                                #
# Change History (top down):                                     #
#    2024/02/08 LBD - 0.25 Change to use -d to display man now   #
#                          Allow mantastic ? for help            #
#    2024/02/08 LBD - 0.24 Bug fix for passed arguments          #
#    2024/02/08 LBD - 0.23 Improve help for and and or           #
#    2024/02/08 LBD - 0.22 Check for no option on call           #
#                          Fixup test if no filter provided      #
#    2024/02/07 LBD - 0.21 Check for no filter                   #
#    2024/02/03 LBD - 0.20 Add -h and -help                      #
#    2024/02/03 LBD - 0.10 Add option for direct to man          #
#    2024/02/02 LBD - 0.08 Add exports for _TAG                  #
#    2024/01/29 LBD - 0.07 Simplify color change for banner      #
#    2024/01/29 LBD - 0.06 Fix tail on man -k results            #
#    2024/01/28 LBD - 0.05 Fix prompt color                      #
#    2024/01/27 LBD - 0.04 Cleanup color and usage               #
#    2024/01/22 LBD - 0.03 add comment about more                #
#    2024/01/22 LBD - 0.02 add comments and generalize pager     #
#    2024/01/08 LBD - 0.00 creation                              #
#                                                                #
#----------------------------------------------------------------#
# Repository: github.com/lbdyck/prompters                        #
#----------------------------------------------------------------#
# Copyleft by Lionel B. Dyck 2024                                #
# Name credit to Igor Todorovski                                 #
#----------------------------------------------------------------#
```

I've had discussions with individuals who prefer the change history to be reversed so the last entry is the most current. I disagree as I prefer to present to the reviewer of the code the most recent first. This is a style decision that is up to each developer.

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

