# Requirements

`mantastic` requires the use of `gum` that is available for most Linux distributions and is available via the **z/OS Open Tools** `zopen` installer.

The only other requirement is the creativity of the developer.

# Coding Suggestions

To start with this assumes you are semi-familiar with shell script coding.

When being prompted using `gum` if the user uses the `escape` key the `gum` command will return with a return code `$RC` of `130`.

These are suggested, or sample, routines for use in a *prompter*. Some of these examples are copied from the `mantastic` code:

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
                        . . . 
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
#   5  - purple                                                  #
#   9  - red                                                     #
#  12  - light blue                                              #
#  33  - darker blue                                             #
#  46  - green                                                   #
#  51  - turq shade                                              #
#  86  - aqua                                                    #
#  201 - hot pink                                                #
#  202 - orange                                                  #
#  214 - orange                                                  #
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

The first part allows the installer of the package to change the default color used by `gum`. Test the colors to be sure that they look good with your display as you may find that one of the colors looks great for part of the display but the other parts no so much.

The exports are to define some of the `gum` environment variables and to set the terminal type to `xterm-256color` which I've found to be needed for the colors to work (I could be wrong and/or there may be a better terminal).

The last part is something that was discovered when working with some shell commands as a requirement. They may not be required for all projects but it can't hurt (that I've found so far).

## Banner Identification

I like to let the user know about the tool so this banner using `gum style` will do that.

```
 gum style \
          --foreground $COLOR --border-foreground $COLOR --border double \
          --align center --width 50 --margin "1 2" --padding "2 4" \
          'z/OS Open Tools Man Viewer' $VER
```

The color uses the variable that was previously set to display a message. The `$VER` variable was set early in the script to document the version/release of the script thus:

```
#!/bin/sh
clear
VER="0.26"
```

I added the `clear` to the start of the script so that the user starts with a clean screen - that is up to you to decide if you want to do that or not.

The various options for `gum style` that are available are:

```
  --foreground=""           Foreground Color ($FOREGROUND)
  --background=""           Background Color ($BACKGROUND)
  --border="none"           Border Style ($BORDER)
  --border-background=""    Border Background Color ($BORDER_BACKGROUND)
  --border-foreground=""    Border Foreground Color ($BORDER_FOREGROUND)
  --align="left"            Text Alignment ($ALIGN)
  --height=0                Text height ($HEIGHT)
  --width=0                 Text width ($WIDTH)
  --margin="0 0"            Text margin ($MARGIN)
  --padding="0 0"           Text padding ($PADDING)
  --bold                    Bold text ($BOLD)
  --faint                   Faint text ($FAINT)
  --italic                  Italicize text ($ITALIC)
  --strikethrough           Strikethrough text ($STRIKETHROUGH)
  --underline               Underline text ($UNDERLINE)
```

## Prompting for Options

When there are various command options then the desired option can be prompted for using the `gum choose` command:

```
SEL=$(gum choose "createparm" "fileinfo" "fsinfo" "help" "query" "configquery" "level" --header "Select DSFS Action:" \
     --header.foreground="$COLOR")
```

This will present the user with a selection list of the various options defined in the selection list, delimited with, or without quotes (both `'` and `"` are allowed).

The $SEL variable will have the selection.

The `--header` defines the instructions displayed above the selection list.

The `gum choose` options available are:

```
      --ordered                   Maintain the order of the selected options
                                  ($GUM_CHOOSE_ORDERED)
      --height=10                 Height of the list ($GUM_CHOOSE_HEIGHT)
      --cursor="> "               Prefix to show on item that corresponds to the
                                  cursor position ($GUM_CHOOSE_CURSOR)
      --header=""                 Header value ($GUM_CHOOSE_HEADER)
      --cursor-prefix="○ "        Prefix to show on the cursor item (hidden if
                                  limit is 1) ($GUM_CHOOSE_CURSOR_PREFIX)
      --selected-prefix="◉ "      Prefix to show on selected items (hidden if
                                  limit is 1) ($GUM_CHOOSE_SELECTED_PREFIX)
      --unselected-prefix="○ "
                                  Prefix to show on unselected items (hidden if
                                  limit is 1) ($GUM_CHOOSE_UNSELECTED_PREFIX)
      --selected=,...             Options that should start as selected
                                  ($GUM_CHOOSE_SELECTED)
      --timeout=0                 Timeout until choose returns selected element
                                  ($GUM_CCHOOSE_TIMEOUT)

Selection
  --limit=1          Maximum number of options to pick
  --no-limit         Pick unlimited number of options (ignores limit)
  --select-if-one    Select the given option if there is only one
```

## Prompting for Multiple Selection Options

Sometimes the user is allowed to select more than one option. This is done by adding either `--nolimit` or `--limit #` to the `gum choose` command.

If you anticipate more than 10 selection options then add `--height=##` (where ## is from 1 to 99).

`--nolimit` will allow the user to select one or more of the available options
`--limit #` where `#` is any number, will allow the user to select from 1 to the limit number of options

If the user just presses the `enter` key without selecting an option, which is done by moving the cursor using the arrow keys and then pressing the space bar, then the $SEL will be blank.

Each selection is separated by a new line so use something like this to change the new line to a blank:

`SELECTED=$(echo "$SELECTED" | tr '\n' ' ')`

## Prompting for text input

To request the user enter some text using the `gum input` command.

```
    LRECL=$(gum input --header "Enter the LRECL for the model:" --header.foreground="11")
```

In this example the user is prompted to enter a value for LRECL.

The `gum input` options are:

```
      --placeholder="Type something..."
                               Placeholder value ($GUM_INPUT_PLACEHOLDER)
      --prompt="> "            Prompt to display ($GUM_INPUT_PROMPT)
      --cursor.mode="blink"    Cursor mode ($GUM_INPUT_CURSOR_MODE)
      --value=""               Initial value (can also be passed via stdin)
      --char-limit=400         Maximum value length (0 for no limit)
      --width=40               Input width (0 for terminal width)
                               ($GUM_INPUT_WIDTH)
      --password               Mask input characters
      --header=""              Header value ($GUM_INPUT_HEADER)
      --timeout=0              Timeout until input aborts ($GUM_INPUT_TIMEOUT)
```

## Display Data

There are various commands to display data to the user ranging from `less` to `more` to `vi`. Each has a valid use but `gum` provides a viewer that uses the colors and layout that has a better user interface (imho).

`gum pager` will display a file to the user.

Sample use:

```
cat /etc/profile | gum pager
```

The available options are:

```
      --show-line-numbers    Show line numbers
      --soft-wrap            Soft wrap lines
      --timeout=0            Timeout until command exits ($GUM_PAGER_TIMEOUT)
```

## Collecting Data via a Shell Command

In some cases you will need to collect data using a shell command. If that data collection takes awhile then use the `gum spin` command to let the user know that the command is doing something.

There are a number of `spinners` and this is what I use in the code to easily select the one I want and to allow the installer to change it:

```
#----------------------------------------------------------------#
# Define the spinner                                             #
# line, dot, minidot, jump, pulse, points, globe, moon,          #
# monkey, meter, hamburger                                       #
#----------------------------------------------------------------#
SPIN="line"
#SPIN="dot"
#SPIN="minidot"
#SPIN="jump"
#SPIN="pulse"
#SPIN="points"
#SPIN="globe"
#SPIN="moon"
#SPIN="monkey"
#SPIN="meter"
#SPIN="hamburger"
```

For example this collect a list of `zopen` installed packages into a file and spins while it is processing:

```
gum spin --title "Generating list of all installed packages" -s "$SPIN" \
  --show-output --spinner.foreground="$COLOR" --title.foreground="$COLOR" \
  -- zopen query --installed > "$TEMP"
```

The available options are:

```
      --show-output           Show or pipe output of command during execution
                              ($GUM_SPIN_SHOW_OUTPUT)
  -s, --spinner="dot"         Spinner type ($GUM_SPIN_SPINNER)
      --title="Loading..."    Text to display to user while spinning
                              ($GUM_SPIN_TITLE)
  -a, --align="left"          Alignment of spinner with regard to the title
                              ($GUM_SPIN_ALIGN)
      --timeout=0             Timeout until spin command aborts
                              ($GUM_SPIN_TIMEOUT)

Style Flags
  --spinner.foreground="212"    Foreground Color ($GUM_SPIN_SPINNER_FOREGROUND)
  --title.foreground=""         Foreground Color ($GUM_SPIN_TITLE_FOREGROUND)
```

## Testing

You can test various `gum` commands from the shell prompt without writing a script.

For example, this tests the `gum choose` command by setting a variable and then displaying (`echo`) that variable after the command.

```
SEL=$(gum choose a b d d --header "select one" --limit 2);echo '>'$SEL'<'
```

## Summary

There are more capabilities available with `gum` and you can find them at [Gum Syntax](https://github.com/lbdyck/prompters/wiki/Gum-Syntax).