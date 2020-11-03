# Branching Strategy

***
## Chosen strategy - Git Flow
![Git Flow](https://i.imgur.com/QWH9Qgb.png)
***
We have next branches:
1. **master**
2. **hotfix**
3. **release**
4. **develop**
5. **feature**

All **feature** branches creates and merge from/to **develop** branch.

Working process:
* **Step 1**
  * Clone this repo to your local computer using next command `git clone https://github.com/ita-social-projects/dokazovi-fe.git`
  * Create new **feature** branch from **develop** branch
* **Step 2**
  * Make commits to your **feature** branch
  * Checkout to your local **develop** branch download new commits from remote develop using `git pull origin develop`
  * Merge your **feature** branch to your local **develop** branch
* **Step 3**
  * Make pull request to remote **develop** using [dokazovi-fe](https://github.com/ita-social-projects/dokazovi-fe)

***

## Visual representation of different strategies:

### GitHub Flow
![GitHub Flow](https://i.imgur.com/lcpcEcM.png)

### GitLab Flow
![GitLab Flow](https://i.imgur.com/YiC4YbI.png)

***
## Useful links:
* [article#1](https://pradeeploganathan.com/git/git-branching-strategies/)
* [article#2](https://medium.com/@patrickporto/4-branching-workflows-for-git-30d0aaee7bf)
* [article#3](https://www.endoflineblog.com/gitflow-considered-harmful)
* [article#4](https://bool.dev/blog/detail/git-branching-strategies)


***


## My presentation:
[Presentation](https://smallpdf.com/shared#st=076ee94d-07ef-4b96-97c1-b695f8f57bd0&fn=Presentation+%284-3%29+1024x768+px.pdf&ct=1604335009409&tl=share-document&rf=link)