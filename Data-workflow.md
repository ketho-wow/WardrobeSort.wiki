# Download DBC files
* ItemAppearance.db2
* ItemDisplayInfo.db2
* ItemDisplayInfoMaterialRes.db2
* TextureFileData.db2

You can download the DBCs and FileData in CSV format from wow.tools [DBC browser](https://wow.tools/dbc/) and [listfile](https://wow.tools/casc/listfile/download/csv)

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