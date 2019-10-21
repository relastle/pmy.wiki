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
