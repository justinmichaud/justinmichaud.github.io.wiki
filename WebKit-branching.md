### Get commits to cherry-pick

```
git log --since="Dec 17 2024" --oneline --reverse -- Source/JavaScriptCore > ../commits.txt
awk '{print $1}' ../commits.txt | git cherry-pick --stdin

```

Optional strategy:
```
--keep-redundant-commits -X ours
```