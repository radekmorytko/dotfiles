# Kinesis advantage2 keyboard mappings for linux (omarchy), macOS (pending)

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

`[up]` key is mapped to `[down]` action (in isolation it means both `up` and `down` arrows are mapped to).


## HOWTO

* enter power user mode (`progm+shift+esc`)
* mount the vDrive `progm + f1`
* create / modify the existing layout, e.g. `1_qwerty.txt`
* once saved, unmount the vDrive, e.g. `umount /run/media/radek/ADVANTAGE2`
* unmount vDrive via the keyboard `progm + f1`
* activate / reload the layout: `progm + {hotkey}`, e.g. `progm + 1`
