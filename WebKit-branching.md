### Get commits to cherry-pick

```
git log --since="Dec 17 2024" --oneline --reverse -- Source/JavaScriptCore > ../commits.txt
rm -rf .git/rr-cache
awk '{print $1}' ../commits.txt | git cherry-pick --stdin

```

Optional strategy:
```
--keep-redundant-commits -X ours
```

### Turn list of ids (xxxxxx@main) to ToT shas:

```
#!/bin/env python3
import re

with open('totCommits.txt') as file:
    totIDs = [line.rstrip() for line in file]

print(totIDs)

with open('totLog.txt') as file:
    commits = []
    currentCommit = None
    for line in file:
        commit = re.search(r'commit ([0-9a-f]*)\n', line)
        id = re.search(r'https://commits.webkit.org/([0-9]{6}@main).*\n', line)
        if commit:
            currentCommit = commit
        if id:
            commits.append((currentCommit.group(1), id.group(1)))

print(commits[0])

commits = [commit[0] for commit in commits if commit[1] in totIDs]

print(commits)

with open('toPick.txt', 'w') as file:
    file.write('\n'.join(commits))
```

Commit counts:
```
git shortlog --summary --since "January 1st 2022" > ~/Desktop/commits.txt
```