---
Manual Group: TLL
Manual Section: '1'
Subtitle: Copy or convert data from input to output
---

# tll-convert

## Synopsis

`tll-convert [-L LUA-SCRIPT] INPUT OUTPUT`

## Description

Read messages from input and write them into output channel with optional conversion.

## Options

### Positional arguments

`INPUT` source file or channel

`OUTPUT` destination file or channel

### Options

`-h` `--help` show this help message and exit

`--no-overwrite` do not overwrite output file

`-c` `--config` load CONFIG for additional parameters

`-C` compression type: none or lz4, passed to output channel as compression parameter

`--io` IO type: posix or mmap, passed to input and output channels as file.io parameter

`-S` `--scheme` output scheme, by default input scheme is copied into output, if set and no lua script is given - add `convert+` prefix to convert data

`--no-scheme` do not set output scheme, have priority over --scheme flag

`--no-auto-convert` do not add convert+ prefix when output scheme is specified

`--loglevel` logging level

`-L FILE` `--lua-file FILE` lua file with conversion script, for supported functions see manpage for tll-channel-lua

`-m MODULE` `--module MODULE` additional channel modules, can be given several times

`-E CHANNEL` `--extra-channel CHANNEL` extra channels, can be given several times

`-O KEY=VALUE` `--open KEY=VALUE` open parameters, can be specified multiple times

`--resolve ADDRESS` address of resolve server to use in resolve:// channels

`--defaults KEY=VALUE` default parameters, can be specified multiple times

`--poll` enable polling, can reduce CPU load if script is used to monitor network channel like pub+tcp

`--help-rst` print help in RST format for manpage

## Examples

Compress file with lz4:

```
tll-convert -C lz4 input.dat output.dat
```

Change field in the message:

```
tll-convert -L convert.lua input.dat output.dat
```

Script file:

```lua
function tll_on_data(seq, name, data)
    if name ~= "Heartbeat" and data.header.user == "User" then
        data = tll_msg_copy(data)
        data.header = tll_msg_copy(data.header)
        data.header = "NewUSer"
    end
    tll_output_post(seq, name, data)
end
```

Translate messages to new scheme with new fields:

```
tll-convert -L convert.lua --scheme new.yaml input.dat output.dat
```

Script file:

```lua
function tll_on_data(seq, name, data)
    tll_output_post(seq, name, data)
end
```

## See also

`tll-channel-lua(7)`
