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
	"textures": [
		{"name": string, "filename": string}
	],
	"sounds": [
		{"name": string, "filename": string}
	]
}
```

## Scene Configuration

This is a big one, each scene has no real assets included other than image for the ground textures. Everything else is a config value in it's configuration. The scene configuration has a list of EVERYTHING in the scene and the properties required for those things.

```
"name": string,
"width": long,
"height": long,
"creationDate": string,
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