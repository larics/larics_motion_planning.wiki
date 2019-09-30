In order to search for obstacle free path and check for state validity, some kind of map has to be provided.

# Configuration
Currently, only [octomap](https://octomap.github.io/) map type is supported.

```yaml
octomap:
  path_to_file: <string - path to octomap .binvox.bt file>
  search_depth: <int - search depth of octomap (1,16)>
```

