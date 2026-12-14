---
Manual Group: TLL
Manual Section: '1'
Subtitle: Read and print data from TLL channel
---

# tll-read

## Synopsis

`tll-read [--config CONFIG] [--message MESSAGES] [-s BEGIN[:END]] CHANNEL`

## Description

Read messages from the channel and print them in human readable format if possible.

## Options

### Positional arguments

`CHANNEL` source channel, if proto:// is missing treat as file://CHANNEL

### Options

`-h` `--help` show this help message and exit

`-l` `--loglevel` logging level

`-c` `--config` load CONFIG for additional parameters, if CHANNEL is empty - take it from config

`-S SCHEME` `--scheme SCHEME` scheme url

`--no-autoclose` do not autoclose channel

`--ignore-errors` Skip messages that can not be unpacked

`--hex` Print hex dump for all messages

`--text` Print text representation instead of binary

`--with-size` Print message size

`--dump-seq` dump first and last seq of the channel and exit

`--dump-info` dump info subtree from channel config

`--help-rst` print help in RST format for manpage

`-s BEGIN[:[END]]` `--seq BEGIN[:[END]]` define range of messages that should be printed. One of three different forms can be used:

- BEGIN - print only one message at BEGIN
- BEGIN: - print all messages starting with BEGIN
- BEGIN:END - print messages between BEGIN and END (including borders)

Borders (BEGIN and END) may be in one of the following forms:

- +N - number of messages, for BEGIN - number of messages skipped from the start of the data stream, for END - number of messages printed from the BEGIN. For example `:+1` will print one message from the start and `+1:` will skip one and print everything else
- -N - sequence number equals to last seq - N, for example -0 is last message, can be used only for BEGIN. Notice that -10 can print only one message if sequence numbers are not contingous, for example for stream (0, 100, 200, ..., 1000) -10 will be 990 and only 1000 matches range of [990, inf)
- SEQ - sequence number of the message, integer value without + or - in the front

### Channel options

`-m MODULE` `--module MODULE` additional channel modules, can be given several times

`-E CHANNEL` `--extra-channel CHANNEL` extra channels, can be given several times

`-M` `--master` master object for reading channel

`--resolve ADDRESS` address of resolve server to use in resolve:// channels

`-O KEY=VALUE` `--open KEY=VALUE` open parameters, can be specified multiple times

`--poll` enable polling, can reduce CPU load if script is used to monitor network channel like pub+tcp

### Filtering

`-f` `--filter` lua filter expression that can use variables `seq`, `name`, `data`, `addr` and `time` and evaluates to boolean value. If expression is true then message is printed, otherwise it is skipped

`-F FILE` `--filter-file FILE` lua file with filter script, for supported functions see manpage for tll-channel-lua

`--seq-list SEQ0[,SEQ1...]` limit output to given seq numbers, comma separated list

`--message` filter by message name, can be specified several times

`--dump-code` dump generated lua filter code and exit, can be used to create skeleton file with empty functions

## Examples

### Seq ranges

Examples below are for `-s` or `--seq` argument. Note that when `-N:` variant is used it should be passed with `=` like `--seq=-10:`, otherwise argument parser will treat it as an option.

`:+10`: read first 10 messages

`+10:`: skip first 10 messages, print everything else

`+10`: skip first 10 messages and print one after

`-10:`: print everything starting from `last-seq - 10`, where `last-seq` is last sequence number reported by channel, not available if channel lacks `info.seq` variable in config.

`1000:+10`: print 10 messages starting from one with sequence number of `1000`. If channel does not support opening from seq (`seq` open parameter) then 10 messages from the start would be printed.

### Additional channels

Read udp data from PCAP dump and treat first 4 bytes as a seq number of the message and print each 100 message:

```
tll-read -m tll-pcap --master pcap://file.pcap --filter 'seq % 100 == 0' \
    'frame+pcap+udp://239.0.0.1:4444;frame.type=udp;frame=seq32'
```

Same can be done using config:

```
tll-read -c pcap.yaml --filter 'seq % 100 == 0'
```

```yaml
modules:
- tll-pcap
master: 'pcap://file.pcap'
channel: 'frame+pcap+udp://239.0.0.1:4444;frame.type=udp;frame=seq32'
```

### Lua filters

Select messages that are not `Heartbeat` and have `user` field in the `header` submessage equals to `User`:

```
name ~= "Heartbeat" and data.header.user == "User"
```

Alternatively same can be achieved using `--message` flag:

```
tll-read --message Heartbeat --filter 'data.header.user == "User"' ...
```

Count all such messages without printing them (script file that should be used with `-F` flag):

```lua
count = nil
function tll_on_open(cfg)
    count = 0
end
function tll_on_close()
    print("Heartbeat messages", count)
end
function tll_filter(seq, name, data, msgid, addr, time)
    if name ~= "Heartbeat" and data.header.user == "User" then
        count = count + 1
    end
    return false
end
```

### Binary grep

Sometimes different messages contain unique string that can be used to filter them without unpacking, something like `grep` command. To achieve this message mode should be set to `binary` and `string.find` Lua function should be used for matching:

```
tll-read 'example.dat;lua.message-mode=binary' --filter 'string.find(data, "JVc") ~= nil'
```

## See also

`tll-channel-lua(7)`
