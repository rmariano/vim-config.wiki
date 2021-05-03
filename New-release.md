1. Identify the new version for the next release (`X`).
1. Generate the changelog for the new version
```bash
make changelog TAG=X
```
3. This will generate the `prechangelog.rst` file. Edit it, adjusting the messages in the commit accordingly. Once this is correctly edited, generate the release
```bash
make release TAG=X
```
4. Review commit message, status, and the tag. Then push to a new pull request, and merge to `master`.