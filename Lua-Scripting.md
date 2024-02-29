The analysers can be scripted using the [Lua programming language](www.lua.org)
# Configuring

# Lua API
The analysers expose an API that can be used to add additional functionality

## Core API

### Memory Related
**ReadByte(address)**\
Reads byte from memory and returns the value

**ReadWord(address)**\
Reads a word (16 bits) from memory and returns the value

**GetMemPtr(address)**\
Returns a pointer to an address in memory. This can be used for subsequent API calls that operate on memory

## ZX Spectrum API

## Amstrad CPC API
