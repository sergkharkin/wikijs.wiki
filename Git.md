Создание удаленного репозитория на github и пуш в него:

Создание локального:
git init
git add <files>
git commit -m "dlksflksd"
git remote add origin git@github.com:sergkharkin/wikijs.git
curl -u 'USER:TOKEN' https://api.github.com/user/repos -d '{"name":"REPO"}'
# Remember replace USER with your username and REPO with your repository/application name!
git remote add origin git@github.com:USER/REPO.git
git push origin master

USER имя пользователя на github
TOKEN токен, созданный в github (Developer settings)
REPO название репозитория на github


