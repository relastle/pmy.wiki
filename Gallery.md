# Gallery of pmy's application

Template is [here](https://github.com/relastle/pmy/wiki/Gallery-template).

---

## git checkout/co

### GIF (demonstration)

![git co](./images/pmy_git_co_demo.gif)

### JSON rule

```json
{
"regexpLeft": "(?P<body>git (co|checkout)) *(?P<query>.*)$",
"cmdGroups": [
  {
    "tag": "🌱:branch",
    "stmt": "git branch --format=\"%(refname:short)\" 2>/dev/null",
    "after": "awk '{print $0}'"
  },
  {
    "tag": "🔖:tag",
    "stmt": "git tag 2>/dev/null",
    "after": "awk '{print $0}'"
  },
  {
    "tag": "🍺:commit",
    "stmt": "git log --oneline -30 --color 2>/dev/null",
    "after": "awk '{print $1}'"
  }
],
"fuzzyFinderCmd": "fzf -0 -1 --ansi -q \"<query>\"",
"bufferLeft": "<body> ",
"bufferRight": "[]"
}
```

## git cherry-pick/cp

### GIF (demonstration)

![git cp](./images/pmy_git_cp_demo.gif)

### JSON rule

```json
{
  "regexpLeft": "git (cp|cherry-pick) *$",
  "cmdGroups": [
    {
      "tag": "🍒:commit",
      "stmt": "git log --oneline --branches --tags",
      "after": "awk '{print $1}'"
    }
  ],
  "bufferLeft": "[]",
  "bufferRight": "[]"
}
```

## git subcommand completion

completion of git subcommand (with its description shown)

### GIF (demonstration)

![git sub](./images/pmy_git_sub_demo.gif)

### JSON rule

```json
{
"regexpLeft": "^git (?P<query>[a-z]*)$",
"cmdGroups": [
  {
    "tag": "",
    "stmt": "%git_sub%",
    "after": "awk '{print $1}'"
  }
],
"fuzzyFinderCmd": "fzf -0 -1 -n 1 -q \"<query>\"",
"bufferLeft": "git ",
"bufferRight": "[]"
}
```

### Snippet file (if necessary)

```txt
clone      Clone a repository into a new directory
init       Create an empty Git repository or reinitialize an existing one
add        Add file contents to the index
mv         Move or rename a file, a directory, or a symlink
reset      Reset current HEAD to the specified state
rm         Remove files from the working tree and from the index
bisect     Use binary search to find the commit that introduced a bug
grep       Print lines matching a pattern
log        Show commit logs
show       Show various types of objects
status     Show the working tree status
branch     List, create, or delete branches
checkout    Switch branches or restore working tree files
commit     Record changes to the repository
diff       Show changes between commits, commit and working tree, etc
merge      Join two or more development histories together
rebase     Reapply commits on top of another base tip
tag        Create, list, delete or verify a tag object signed with GPG
fetch      Download objects and refs from another repository
pull       Fetch from and integrate with another repository or a local branch
push       Update remote refs along with associated objects
```
