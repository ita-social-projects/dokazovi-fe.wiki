## Start
1. Взять в работу issue, добавив себя в Assignees
2. Создать новую ветку, в название включить номер таски и краткое описание, например

 ```git checkout -b 'issue_4_routing_setup'```

## Format of the commit message

```
<type>(<optional-scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

A commit message consists of a header, a body and a footer, separated by a blank line.

## Message header

The message header is a single line that contains succinct description of the change containing a type, an optional scope and a subject.

### `<type>`

This describes the kind of change that this commit is providing.

- feat (feature)
- fix (bug fix)
- docs (documentation)
- merge
- style (formatting, missing semi colons, …)
- refactor
- release
- test (when adding missing tests)
- chore (maintain)

### `<scope>` (optional)

Scope must be a noun specifying section of the codebase of the commit change surrounded by parenthesis, e.g., `fix(parser)`.

### `<subject>`

This is a very short description of the change.

- Subject line should be no longer than **50 characters**
- Use imperative, present tense: “change” not “changed” nor “changes”
- Don't capitalize first letter
- No dot (.) at the end

### **Examples**

```
feat(lang): add polish language
refactor: subsystem X for readability
docs: update getting started documentation
merge: pull request #123 from user/branch
refactor: remove deprecated methods
release: version 1.0.0
```

## Message body

Use the body to explain motivation for the change and contrasts with previous behavior.

- Focus on making clear the reasons why you made the change.
- In most cases, you can leave out details about how a change has been made.
- Just as in `<subject>` use imperative, present tense: “change” not “changed” nor “changes”.
- Wrap the body at **72 characters** to allow for indentation in command line tools.

## Message footer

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


