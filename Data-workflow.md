# Get File Data IDs
1. (Optional) Download most recent `listfile.txt` from [wowdev/wow-listfile](https://github.com/wowdev/wow-listfile) or [bnet.marlam.in](https://bnet.marlam.in/listfile.php) and drop into CASCExplorer folder or select it with `View -> Open list file`
2. Run  [WoW-Tools/CASCExplorer](https://github.com/WoW-Tools/CASCExplorer), open WoW storage, `Tools -> Analyse Unknown Files`
![](https://i.imgur.com/NpDwvBa.png)
3. Extract File Data IDs (with `ObjectComponents` and `TEXTURECOMPONENTS` in the path) from the generated `debug.log` (with regexes)
```
0137254 9F4B822E37F6BE8F All_WoW item/objectcomponents/cape/cape_blood_a_01black.blp
0137255 12E45079244BF65C All_WoW item/objectcomponents/cape/cape_blood_a_01blue.blp
0137256 1CB65339190FE2B5 All_WoW item/objectcomponents/cape/cape_blood_a_01gold.blp
```
```lua
FileData = {
	[137254] = "cape_blood_a_01black",
	[137255] = "cape_blood_a_01blue",
	[137256] = "cape_blood_a_01gold",
}
```

# Parse DBC files

* ItemAppearance.db2
* ItemDisplayInfo.db2
* ItemDisplayInfoMaterialRes.db2
* TextureFileData.db2

Extract the DBC files with CASCExplorer / [LuaCASC](https://www.townlong-yak.com/casc/) and parse with [DBC Viewer](https://github.com/tomrus88/dbcviewer) / [LuaDBC](https://www.townlong-yak.com/casc/dbc/)

...or just download from [bnet.marlam.in DBC browser](https://bnet.marlam.in/dbc.php)

# Map Visual IDs to File Data IDs
DBC structures seem to change randomly every patch

Patch 8.0.1:
```
Item/ObjectComponents:
	ItemAppearance[1>3]
	ItemDisplayInfo[1>14]
	TextureFileData[4>1]
	FileData

Item/TEXTURECOMPONENTS:
	ItemAppearance[1>3]
	ItemDisplayInfoMaterialRes[4>3]
	TextureFileData[4>1]
	FileData
```
```lua
-- big tables in separate files
local dbc = {
	"ItemAppearance",
	"ItemDisplayInfo",
	"ItemDisplayInfoMaterialRes",
	"TextureFileData",
	"FileData",
}

for _, v in pairs(dbc) do
	require(v)
end

for k, v in pairs(ItemAppearance) do
	local dpi = ItemDisplayInfo[v] or ItemDisplayInfoMaterialRes[v]
	if dpi then
		local fd = FileData[TextureFileData[dpi]]
		if fd then
			print(k, fd)
		end
	end
end

```
Example ID
```lua

ItemAppearance = {
	[27921] = 40376,
}

ItemDisplayInfo = {
	[40376] = 15386,
}

TextureFileData = {
	[15386] = 137256,
}

FileData = {
	[137256] = "cape_blood_a_01gold",
}
```
```lua
VisualID = {
	[27921] = "cape_blood_a_01gold",
}
```