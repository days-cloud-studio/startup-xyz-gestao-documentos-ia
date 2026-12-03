git checkout main && git pull origin main
git checkout -b feat/sprint1-arquitetura-borda
# edita arquivos...
git add . && git commit -m "docs: detalha borda Cognito, WAF e REST API"
git push -u origin feat/sprint1-arquitetura-borda
gh pr create --fill