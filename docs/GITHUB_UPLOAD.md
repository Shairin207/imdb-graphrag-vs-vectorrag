# Upload to GitHub (Windows Command Prompt)

1. Extract the ZIP into `S:\ADOWNLOAD\IMDB` so the folder `imdb-graphrag-vs-vectorrag` is directly inside it. Do not use the old unclean project root.
2. Install Git for Windows and GitHub CLI if not already available. Reopen CMD after installation.
3. Run:

```bat
cd /d "S:\ADOWNLOAD\IMDB\imdb-graphrag-vs-vectorrag"
git --version
gh --version
gh auth login
gh auth status
git init -b main
git add .
git status
git commit -m "Initial commit: IMDb GraphRAG vs VectorRAG research project"
gh repo create Shairin207/imdb-graphrag-vs-vectorrag --private --source=. --remote=origin --push --description "Comparative evaluation of GraphRAG, VectorRAG and hybrid retrieval on IMDb movie data"
gh repo view --web
```

If Git asks for your identity, use `git config user.name "Shairin Akter Hashi"` and `git config user.email "YOUR_GITHUB_EMAIL"` with your own verified GitHub email or GitHub noreply email; retry the commit. Confirm `gh auth status` is signed into Shairin207 before creating.

The repository is created private intentionally because the report contains a student ID, detailed evaluation records include excerpts and reviewer information, and source redistribution rights are not fully confirmed. Review these and institutional rules before changing visibility. If this target repository exists already, do not recreate or force-push it; inspect the existing repository first.

For later changes:
```bat
git add .
git commit -m "Update project documentation"
git push
```
