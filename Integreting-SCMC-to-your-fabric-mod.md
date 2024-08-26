Now in SCMC as of version `0.9.4.2`! You can now make your mod's name, description & link titles in keys to be translated automatically by SCMC. How can you do this?

Add this to your customs object in your `fabric.mod.json` file
```json
    "scmc": {
      "checkmytranslationstext": true
    }
```

When SCMC is reading your mod's metadata, it will automatically check and find this (if translations are enabled via SCMC config which are on by default)

I recommand adding this code if you have any localization terms for your mod names or you want to actually localize the mod's metadata.