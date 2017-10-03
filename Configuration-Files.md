# Project Configuration (per project)

```
{
\t
}
```

# General Configuration

Location and file name: config/general.conf

## Structure

```
{
	"assetDirectories": {
		"gameDefaultAssetsDirectory_WIN":"./assets",
		"gameDefaultAssetsDirectory_MAC":"./assets",
		"gameDefaultAssetsDirectory_LINUX":"./assets",
		"gameAssetsDirectory":"./assets"
	}
}
```

The actual values can be what ever you want for where assets will be stored.

# Entity Configuration

Location and file name: config/entities.conf

## Structure

```
{
	"entityTypes": ["Players", "Spawn Points", 
		"Particle Effects", "Inanimate Objects", 
		"Brushes", "Animate Objects", 
		"Sounds", "Lights"]
}
```

This isn't really something that you should change unless a new type of entity is created in the actual engine that can then be implemented in to the editor. The current values are not final.