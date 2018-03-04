## How to Deploy the Project to Heroku
###### 2018-03-04 16:09:40
1. ionic build (cd your project folder in terminal or cmd -> type in ionic build)
2. `git add .` -> ` git commit -m 'your comments'` -> `git push origin master` (upload to github)
3. Open Heroku go to your personal project -> choose Deploy -> Deployment method choose GitHub to connect -> 
Manual deploy a GitHub branch and Click Deploy Branch (Deploy your project to Heroku with connected your GitHub)

Tips:
- Ionic serve just testing on your local machine.
- Ionic build is a right way which pushes to online.
- 项目能成功部署到Heroko是基于Ionic build的成功才能实现，并成功显示项目内容。但如果没有提前build项目，则在Heroku上部署后只能看到空白的页面。
