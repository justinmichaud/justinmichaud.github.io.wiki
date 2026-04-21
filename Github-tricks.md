Bulk accept invites:

```
gh api user/repository_invitations | jq -r '.[] | .id' | xargs -I {} gh api user/repository_invitations/{} -X PATCH
```