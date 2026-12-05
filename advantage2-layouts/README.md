# Kinesis advantage2 keyboard mappings for linux (omarchy), macOS (pending)

## Current configurations

`l_qwerty.txt` - layout for `l`aptop (linux, omarchy).

Left thumb cluster, from left to right:
* super (cmd)
* left control

Right thumb cluster, from left to right:
* alt (option), good for writing Polish characters
* right super (cmd)

### Testing

Use `evtest` to verify the current layout.

Installation in omarchy: `sudo pacman -S evtest`.
Then run it in terminal.

## Mappings configuration of kinesis advantage2

### Layouts: location tokens and action tokens

Location tokens: what is the "token" for the given key, e.g. `lctrl` is a token for the left thumb (top-left corner) key.

Action token: what are the names of the actions, e.g. "Left Windows" maps to "lwin".

Note: keycodes can be found in the kinesis docs, section 13.1, present in the vDrive or [here](https://kinesis-ergo.com/wp-content/uploads/Adv2-Users-Manual-01-07-19_us.pdf)

### Syntax

`[Location Token]>[Action Token]`

Example:
```
[up]>[down]
```

`[up]` key is mapped to `[down]` action (in isolation it means both `up` and `down` arrows are mapped to the same action).


### Current status

To get the current status use `progm + esc` ideally combined with a "here string":

```
dotfiles master  ❯ <<EOF
∙ 
∙ Model> Advantage2
∙ Firmware> 1.0.431.us (4MB), 11/14/2017
∙ Active layout file> l_qwerty.txt
∙ Thumb keys mode> none
∙ Macro play speed> off=0, slow=1, normal=3, fast=9> 3
∙ Status report play speed> off=0, slow=1, normal=3, fast=4> 3
∙ Keyclick status> off
∙ Toggle tone status> off
∙ Stored macros> 0
∙ Keys remapped> 7
∙ Power user mode> on
∙ EOF
```


## HOWTO

* enter power user mode (`progm+shift+esc`)
* mount the vDrive `progm + f1`
* create / modify the existing layout, ideally a custom one, e.g. `1_qwerty.txt`
* once saved, unmount the vDrive, e.g. `umount /run/media/radek/ADVANTAGE2`
* unmount vDrive via the keyboard `progm + f1`
* activate / reload the layout: `progm + {hotkey}`, e.g. `progm + 1`
