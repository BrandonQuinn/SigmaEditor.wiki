## Project Configuration (per project)

This is very much in development and many changes are to come.

```
{
	"projectName": string,
	"worldWidth": integer,
	"worldHeight": integer,
	"decals": [
		{"name": string, "filename": string}
	],
	"scripts": [
		{"filename": string}
	],
	"textureList": [
		{"name": string, "filename": string}
	],
	"soundList": [
		{"name": string, "filename": string}
	],
	"textureLayers": [
		{"index": integer}
	],
	"assetLayers": [
			"name": string,
			"index": integer,
			"sounds": [
				{
					"name": string, 
					"filename": string, 
					"xpos": float, "ypos": float
				}
			],
			"spawnPoints": [
				{
					"team": integer, 
					"xpos": float, "ypos": float
				}
			]
		}
	]
}
```

## Editor Configuration

File is located at ./conf/editor.config

```
{
	"recentProjects": [
		{"name": string, "path": string}
	]
]
```