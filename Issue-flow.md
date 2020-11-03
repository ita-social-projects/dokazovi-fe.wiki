## Start
1. Взять в работу issue, добавив себя в Assignees
2. Создать новую ветку, в название включить номер таски и краткое описание, например

 ```git checkout -b 'issue_4_routing_setup'```
## Commits
## Pull request
1. Заголовок должен содержать номер таски и краткое описание, например:

   **#4 routing base implementation**

2. В описании указываем сделанные изменения (можно повторить тексты комитов или описать более подробно), 

    если указать номер issue через **#**, ссылка на него добавится к пулл реквесту например:

    **issue [#4](https://github.com/ita-social-projects/dokazovi-fe/issues/4)**

      - install react-router-dom
      - create component Main with basic markup
      - add routing logic

 
    По необходимости указываем:

   - _связанные таски, например:_

     [dokazovi-fe#2](https://github.com/ita-social-projects/dokazovi-be/issues/2)

   - _зависимость от других PR, например:_

      зависит от PR #3

   - _предпосылки (почему выбрали именно эту библиотеку, какой источник стоит прочесть для лучшего понимания изменений):_

       здесь использовался новый подход к роутингу, почитать о нем можно здесь [article](https://google.com/)

   - _проблемы, с которыми столкнулись_


## Useful links
 [Linking a pull request to an issue](https://docs.github.com/en/free-pro-team@latest/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue)

[Autolinked references and URLs](https://docs.github.com/en/free-pro-team@latest/github/writing-on-github/autolinked-references-and-urls#issues-and-pull-requests)


