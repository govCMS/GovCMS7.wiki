This is a collection of handy commands and tricks from govCMS users. Feel free to add any tidbits you find useful!  

## Ahoy

To add custom ahoy commands, add this to your `.ahoy.yml` file:

```
  mycommands:
    usage: my stuff
    imports:
      - 'path/to/mycommands.ahoy.yml'
```

And then in `mycommands.ahoy.yml`
```
---
ahoyapi: v2
usage: Project specific ahoy commands.

commands:
  mygreatcommand:
  ```

You can now run `ahoy mycommands mygreatcommand`. This is useful on saas since you can’t commit the `.ahoy.yml` then it’s annoying to lose your changes. This also minimises the number of changes a colleague needs to make to start using my custom commands.


