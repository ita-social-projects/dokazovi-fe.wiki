## Chosen strategy - Git Flow
![Git Flow](https://i.imgur.com/QWH9Qgb.png)

***

We have next branches:
1. **master**
2. **hotfix**
3. **release**
4. **develop**
5. **feature**

All **feature** branches creates and merge *only* from/to **develop** branch.

Working process:
* **Step 1**
  * Clone this repo to your local computer using next command: `git clone https://github.com/ita-social-projects/dokazovi-fe.git`
* **Step 2**
  * Create new **feature** branch from **develop** branch using: `git checkout -b issue_4_feature_name`
  * Added new files and make commits to your **feature** branch using: `git add .`,`git commit -m "commit message"`
  * Push your **feature** branch to remote origin using: `git push --set-upstream origin issue_4_feature_name`
* **Step 2.1**
  * If remote **develop** is ahead of your local **develop** branch make `git checkout develop` and download new commits using: `git pull`
  * If your _working branch_ need newest commits from local develop, _stay on your working branch/or get back to your working branch_ and make merge using `git merge develop`  
* **Step 3**
  * Make pull request to remote **develop** using [dokazovi-fe](https://github.com/ita-social-projects/dokazovi-fe)
* **Additional information**
  * [Guide about making correct issues/commits and pull requests](https://github.com/ita-social-projects/dokazovi-fe/wiki/Issue-flow)
***

## Visual representation of different strategies:

### GitHub Flow
![GitHub Flow](https://i.imgur.com/lcpcEcM.png)

### GitLab Flow
![GitLab Flow](https://i.imgur.com/YiC4YbI.png)

***

## Useful links:
* [Git branching strategies](https://pradeeploganathan.com/git/git-branching-strategies/)
* [4 branching workflows for Git](https://medium.com/@patrickporto/4-branching-workflows-for-git-30d0aaee7bf)
* [One Flow strategy](https://www.endoflineblog.com/gitflow-considered-harmful)
* [Branching стратегии в Git](https://bool.dev/blog/detail/git-branching-strategies)

## Extenstion for Git Flow
* [Git Flow extension](https://github.com/nvie/gitflow)
***

## My presentation:
[Presentation](https://smallpdf.com/shared#st=076ee94d-07ef-4b96-97c1-b695f8f57bd0&fn=Presentation+%284-3%29+1024x768+px.pdf&ct=1604335009409&tl=share-document&rf=link)