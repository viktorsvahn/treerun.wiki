# Tree structure
```
root-dir                    <-- arbitrary root directory
├── input.yaml              <-- input file must be in root-dir
├── dir1
│   ├── subdir1
│   │   ├── subsubdir1
│   │   │   ├── run.sh
│   │   │   └── test-mod    <-- mod is whatever follows the --modifier flag
│   │   │       └── run.sh
│   │   ├── subsubdir2
│   │   │   ├── run.sh
│   │   │   └── test-mod
│   │   │       └── run.sh
│   │   └── subsubdir3
│   │       ├── run.sh
│   │       └── test-mod
│   │           └── run.sh
│   └── subdir2
│       ├── subsubdir1
│       │   ├── run.sh
│       │   └── test-mod
│       │       └── run.sh
│       ├── subsubdir2
│       │   ├── run.sh
│       │   └── test-mod
│       │       └── run.sh
│       └── subsubdir3
│           ├── run.sh
│           └── test-mod
│               └── run.sh
└── dir2
    ├── subdir1
    │   ├── subsubdir1
    │   │   ├── run.sh
    │   │   └── test-mod
    │   │       └── run.sh
    │   ├── subsubdir2
    │   │   ├── run.sh
    │   │   └── test-mod
    │   │       └── run.sh
    │   └── subsubdir3
    │       ├── run.sh
    │       └── test-mod
    │           └── run.sh
    └── subdir2
        ├── subsubdir1
        │   ├── run.sh
        │   └── test-mod
        │       └── run.sh
        ├── subsubdir2
        │   ├── run.sh
        │   └── test-mod
        │       └── run.sh
        └── subsubdir3
            ├── run.sh
            └── test-mod
                └── run.sh
```
# Basic input structure

```
Tree:
  First directory level:   <-- arbitrary name (shown during selection)
    - dir1                 <-- directories must be preceded by dashes
    - dir2
  Second directory level:
    - subdir1              <-- each dir above contains all these
    - subdir2
  Third directory level:
    - subsubdir1           <-- each dir above contains all these
    - subsubdir2
    - subsubdir2

Modes:
  Mode 1:                  <-- name of mode (shown during selection)
    cmd: ./run.sh          <-- command to be run ('command: ' is equally valid)
  Mode 2:
    cmd: ./run.sh
    dir: test-{mod}        <-- subdir under subsubdir* where {mod} is replaced
                               by whatever follows the --modifier (or -m) flag
```

# More advanced modes
## Many arguments
```
Modes:
  Mode 3:
    args:
      - arg1
      - arg2
      - '> arg3'
    cmd: python3
    dir: test_run-{mod}
```

## Pruning
```
Modes:
  Pruned mode: 
    cmd: ./run.sh
    dir: subdir1
  Extended prune mode: 
    cmd: ./run.sh
    dir: subdir1/prune_extend  <-- this type of extension is generally applicable
```

```
root-dir
├── input.yaml
├── dir1
│   ├── subdir1             <-- pruned mode runs from here
│   │   ├── subsubdir1
│   │   │   ├── run.sh
│   │   │   └── test-mod
│   │   │       └── run.sh
│   │   ├── subsubdir2
│   │   │   ├── run.sh
│   │   │   └── test-mod
│   │   │       └── run.sh
│   │   └── subsubdir3
│   │       ├── run.sh
│   │       └── test-mod
│   │           └── run.sh
│   └── subdir2
│       ├── subsubdir1
│       │   ├── run.sh
│       │   └── test-mod
│       │       └── run.sh
│       ├── subsubdir2
│       │   ├── run.sh
│       │   └── test-mod
│       │       └── run.sh
│       ├── subsubdir3
│       │   ├── run.sh
│       │   └── test-mod
│       │       └── run.sh
│       └── prune_extend    <-- extended prune mode runs from here
│           └── run.sh
└── dir2
    ├── subdir1             <-- pruned mode runs from here
    │   ├── subsubdir1
    │   │   ├── run.sh
    │   │   └── test-mod
    │   │       └── run.sh
    │   ├── subsubdir2
    │   │   ├── run.sh
    │   │   └── test-mod
    │   │       └── run.sh
    │   ├── subsubdir3
    │   │   ├── run.sh
    │   │   └── test-mod
    │   │       └── run.sh
    │   └── prune_extend    <-- extended prune mode runs from here
    │       └── run.sh
    └── subdir2
        ├── subsubdir1
        │   ├── run.sh
        │   └── test-mod
        │       └── run.sh
        ├── subsubdir2
        │   ├── run.sh
        │   └── test-mod
        │       └── run.sh
        └── subsubdir3
            ├── run.sh
            └── test-mod
                └── run.sh
```

# Additional placeholders/handles
```yaml
Tree:
  ...

Modes:
  ...

Handles:
  handle1: haha
  handle2: hehe
```
When using `{handle1}` anywhere within the YAML file the program will interpret this as 'haha'. It is possible to include 'mod' statically using this approach, though it should be noted that the `--modifier` (or `-m`) flag will override this.

# Remove a directory
We now consider the case where we want to remove a directory (`some_dir`) from `test-1/` from the end-points of the tree. To do this, simply run `rm -rf some_dir/` (at your own peril) from the aforementioned directory as:
```yaml
Modes:
  rmdir (some_dir):
    cmd: rm -rf some_dir/
    dir: test-{mod}
```
and supply `--modifier 1`.
# Copy from a template directory
We are now interested in copying the contents of the directory `/directory/that/contains-templates/templates/`. We can do this and simultaneously create the necessary sub-directories of `templates/` using `cp -a`. Furthermore, we nee to supply the root-directory of `templates/`. The most straightforward approach is to have the `templates/` in the same directory as the top level of the tree, as this allows us to use the `root` modifier. Specifically `cp -a {root}/templates/* .` will recursively copy all the contents of `templates/` to the directory `test-1` end-points of the tree if `--modifier 1` has been supplied.
```yaml
Root: /directory/that/contains-templates

Tree:
  ...

Modes:
  copy templates:
    cmd: cp -a {root}/templates/* .
    dir: test-{mod}
```
# Run from arbitrary subdir
The shell is best utilised for running scripts in arbitrary sub-directories. The scenario is this: you want to run a script from all directories that contain a certain pattern. Then employ:
```yaml
Modes:
  Run from arbitrary sub-dirs: 
    cmd: cd pattern*; ./run.sh
```
which will `cd` into all within the end-point directory that contains the `pattern`, followed by running `./run.sh`.

In this does not work, one can try to use a for loop:
```yaml
Modes:
  Run from arbitrary sub-dirs: 
    cmd: for d in ./pattern*/ ; do (cd "$d"; some_command); done
```

# Level handles
Assume the basic tree structure shown in [[input#Basic input structure]]. If we want to run a command at the end of the tree that somehow contains the name of some level, for instance `subdir1` or `subdir2`, then we can make use of  `{Second directory level}` as a handle within the YAML definition of the command. An example would be
```yaml
Modes:
  Level handle/placeholder: 
    cmd: somecommand arg1 {Second directory level}
```
which would run `cmd` in all paths and use `subdir1` as the second argument in all of its subdirs, and vice versa. Note that this functionality is not implemented for `dir`.