
***
## Conceitos a reter
### GIT
* Necessidade de repositórios código e gestão de versões
* CVS, Source Safe, Subversion, GIT
* Variações GIT: Github, Gitlab, BitBucket, ...
* Generalidades da arquitetura GIT
* Gestão de conflitos

![](https://github.com/isel-leic-ls/FSTN/blob/main/images/git.jpeg)

### Comandos comuns GIT
> **Creates a new Git repository**

```shell
git init
```

> **Displays the state of the working directory and the staging area**

```shell
git status
```
> **Point to an existing repo and make a clone or copy of that repo at in a new directory**

```shell
git clone <repo url>
git clone https://github.com/isel-leic-ipw/2526i-IPW-LEIC31N.git
```



> **adds a change in the working directory to the staging area**

```shell
git add filename
```
```shell
git add *
```

> **Save your changes to the local repository**

```shell
git commit -m <message>
```

> **stages and commits all the modified files in one command**

```shell
git commit -am <message>
```

> **Upload local repository content to a remote repository**

```shell
git push
```

