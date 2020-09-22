If you created previously some inventories using [generator-living-atlas](https://www.npmjs.com/package/generator-living-atlas), you can still get benefits for the web interface. 

Follow this steps:
- Follow the assistant in https://generator.l-a.site and fill the forms as much accurate as possible.
- Bookmark your generator URL for future uses (for instance, if you want to enable some service in the future)
- Generate & download your inventories and theme
- Copy the generated `.yo-rc.json` from the zip over your previously old `.yo-rc.json` generated in the past with the `yo living-atlas` command. This file should be in the parent of your old inventories directory.
- Rerun a recent version of the generator from the command line:
```
npm i -g generator-living-atlas
yo living-atlas --replay-dont-ask
```

This should update your old inventories using the new `.yo-rc.json`, that is where yeoman stores your answers.
