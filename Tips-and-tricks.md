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

Then I can run `ahoy mycommands mygreatcommand`. This is useful on saas since I can’t commit the `.ahoy.yml` then it’s annoying if i lose my changes. Also it minimises the changes a colleague needs to do to get my commands.


