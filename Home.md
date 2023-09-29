### Langkah membuat branch baru (dilakukan di lingkungan pengembangan)
```
git pull gventuri main 

git checkout -b apuchat1.0 gventuri/main
git fetch

git checkout apu -- workspace/ .gitignore   
git add workspace/ .gitignore   
git commit -m "Use workspace directory and .gitignore from apu branch"   
```
### Push ke remote repository 
`git push origin apuchat1.0`

### Deployment ke server
git clone -b apuchat1.0 https://github.com/kuriotechid/APUChat.git APUChat


