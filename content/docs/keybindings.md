---
title: Key bindings
summary: How to change keys, and what each action does.
description: How to change key bindings in Mightty, including global keys, and a reference of every action and its default key.
order: 4
---
# Key bindings

Key bindings are set in the [config file](/docs/settings/#the-config-file) with `keybind` lines. Each line binds a key to an action:

```
keybind = cmd+shift+t=new_tab
keybind = ctrl+shift+h=text:echo hello\r
keybind = cmd+k=unbind
keybind = global:ctrl+grave_accent=toggle_quick_terminal
```

The menus and the command palette show the first key bound to each action.

## Writing a key

A key is written as zero or more modifiers followed by the key itself, joined with `+`. The modifiers are `cmd`, `ctrl`, `alt` and `shift`.

The key is either the character it types without modifiers, such as `t`, `[` or `=`, or one of these names:

| Keys | Names |
|---|---|
| Editing | `enter` or `return`, `tab`, `space`, `escape`, `backspace`, `delete` |
| Navigation | `up`, `down`, `left`, `right`, `home`, `end`, `page_up`, `page_down` |
| Function keys | `f1` to `f12` |
| Punctuation | `plus`, `minus`, `equal`, `comma`, `period`, `slash`, `backslash`, `semicolon`, `apostrophe`, `left_bracket`, `right_bracket`, `grave_accent` |

## Several actions on one key

Separate actions with `;` to run them in order:

```
keybind = cmd+k=clear_screen; text:echo cleared\r
```

A `;` that isn't followed by an action name is part of the action before it, so `ctrl+up=csi:1;5A` is one action.

## Keys pressed in turn

Join keys with `>` to bind a sequence. Press the first key, let go, then press the next:

```
keybind = ctrl+a>c=new_tab
keybind = ctrl+a>d=new_split:right
keybind = ctrl+a>ctrl+a=text:\x01
```

After the first key, a badge in the top-right corner of the pane shows the keys pressed so far, such as `⌃A …`. A key that doesn't finish a binding beeps, and <kbd>Escape</kbd> cancels.

A new binding replaces any that start with it, and any it starts with. Binding `ctrl+a>c` removes a binding for `ctrl+a` alone, and the other way round.

## Key tables

A key table is a set of bindings that are on only while the table is. Bind a key in a table by putting the table's name and `/` before it, and switch to the table with `key_table:NAME`:

```
keybind = ctrl+a>r=key_table:resize
keybind = resize/left=resize_split:left,10
keybind = resize/right=resize_split:right,10
keybind = resize/up=resize_split:up,10
keybind = resize/down=resize_split:down,10
keybind = resize/enter=end_key_table
```

While a table is on, the badge shows its name, and its keys work as many times as you press them. Other keys beep, but <kbd>⌘</kbd> keys still work, so the menus are always there. <kbd>Escape</kbd> or the `end_key_table` action turns the table off.

A table's name has letters, digits, `-` and `_`.

## Keys left unbound

`catch_all` in place of a key binds every key the table doesn't. In a key table, it can leave the table when any other key is pressed, instead of beeping:

```
keybind = resize/catch_all=end_key_table
```

Without a table, `catch_all=ACTION` applies to every key Mightty would otherwise pass to the program. `catch_all` never catches <kbd>⌘</kbd> keys, <kbd>Escape</kbd> in a table, or a key pressed after the start of a sequence.

## Removing a binding

- `keybind = cmd+k=unbind` removes the binding for that key. The key is then passed to the program running in the pane. Unbinding a sequence, such as `ctrl+a>c=unbind`, also removes longer sequences that start with it.
- `keybind = clear` removes every binding, including the defaults.

## Global keys

A key that starts with `global:` works in any app, not only when Mightty is in front. Global keys don't need Accessibility permission from macOS. A global key is a single key with a single action: it can't be a sequence or switch key tables.

## Every action

{{actions}}
