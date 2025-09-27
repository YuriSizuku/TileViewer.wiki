We support both native shared library and lua script for decoding plugins. 
Moreover, you can also make a `dll` or `so` by c# or go. 

## c
The plugin definations is in [plugin.h](https://github.com/YuriSizuku/TileViewer/blob/master/src/plugin.h). The workflow is as `open -> (sendui) -> ||(recvui) -> (pre) -> decode -> (post) :|| -> close`. 

## c#

See [TileViewer.Plugin.Dotnet](https://github.com/UtawareruDD/TileViewer.Plugin.Dotnet) in detail. 

## go

## lua
The workflow is as `[decode_sendui] -> [decode_recvui] -> [decode_pre] -> decode_pixel -> [decode_post]`. You can use capi to get some necessory informations, and implement callbacks for your own decoder. 

* [tileviewer_basic.lua](https://github.com/YuriSizuku/TileViewer/blob/master/asset/plugin/luacapi/tileviewer_basic.lua), basic lua c api declear 
* [tileviewer_extra.lua](https://github.com/YuriSizuku/TileViewer/blob/master/asset/plugin/luacapi/tileviewer_extra.lua), extra lua c api, such as invoke wxwidgets ui

