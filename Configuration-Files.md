# Project Configuration (per project)

This is very much in development and many changes are to come.

```
{
	"projectName": string,
	"worldWidth": integer,
	"worldHeight": integer,
	"textureList": [
		{"name": string, "filename": string}
	],
	"soundList": [
		{"name": string, "filename": string}
	]
}
```

# General Configuration

Location and file name: config/general.conf

## Structure

```
{
	"assetDirectories": {
		"gameDefaultAssetsDirectory_WIN": string,
		"gameDefaultAssetsDirectory_MAC": string,
		"gameDefaultAssetsDirectory_LINUX": string,
		"gameAssetsDirectory": string
	}
}
```

The actual values can be what ever you want for where assets will be stored.

# Entity Configuration

Location and file name: config/entities.conf

## Structure

```
{
	"entityTypes": array of strings
}
```

This isn't really something that you should change unless a new type of entity is created in the actual engine that can then be implemented in to the editor. The current values are not final.