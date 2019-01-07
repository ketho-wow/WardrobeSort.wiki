# Get File Data IDs
1. Compile or download [WoW-Tools/CASCExplorer](https://github.com/WoW-Tools/CASCExplorer)
2. (Optional) Download most recent `listfile.txt` from [wowdev/wow-listfile](https://github.com/wowdev/wow-listfile) or [bnet.marlam.in](https://bnet.marlam.in/listfile.php) and drop into CASCExplorer folder
3. Run CASCExplorer, open WoW storage, `Tools -> Analyse unknown files`
![](https://i.imgur.com/ARLkdST.png)
4. Extract File Data IDs (with `ObjectComponents` and `TEXTURECOMPONENTS` in the path) from `debug.log` (with regexes)
```
0137270 B54B53E23C5AAD05 All_WoW item/objectcomponents/cape/cape_cloth_a_02pink.blp
0137271 0F4C02934A42BAC2 All_WoW item/objectcomponents/cape/cape_cloth_a_02purple.blp
0137272 97B2338E5BE4D5E2 All_WoW item/objectcomponents/cape/cape_cloth_a_02red.blp
```
```lua
FileData = {
	[137254]="cape_blood_a_01black",
	[137255]="cape_blood_a_01blue",
	[137256]="cape_blood_a_01gold",
}
```

# Parse DBC files

* ItemAppearance.db2
* ItemDisplayInfo.db2
* ItemDisplayInfoMaterialRes.db2
* TextureFileData.db2

1. Extract the DBC files with CASCExplorer / [LuaCASC](https://www.townlong-yak.com/casc/1.6/) and parse with [DBC Viewer](https://github.com/tomrus88/dbcviewer) / [LuaDBC](https://www.townlong-yak.com/casc/dbc/)
2. Or just download from [bnet.marlam.in DBC browser](https://bnet.marlam.in/dbc.php)

# Map Visual IDs to File Data IDs
DBC structures seem to be changed every patch

Patch 8.0.1:
```
Item/ObjectComponents: ItemAppearance[1>3] -> ItemDisplayInfo[1>14] -> TextureFileData[4>1] -> FileData
Item/TEXTURECOMPONENTS: ItemAppearance[1>3] -> ItemDisplayInfoMaterialRes[4>3] -> TextureFileData[4>1] -> FileData
```
```lua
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
```lua

ItemAppearance = {
	[38752] = 174557,
}

ItemDisplayInfo = {
	[174557] = 61075,
}

TextureFileData = {
	[61075] = 252085,
}

FileData = {
	[252085] = "helm_misc_bunnyears_a_01lemon",
}
```
```lua
VisualID = {
	[38752] = "helm_misc_bunnyears_a_01lemon",
}
```