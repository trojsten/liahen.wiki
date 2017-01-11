## Workflow - keď pracujeme na samostatnom tasku

1. aktualizuješ si lokálnu kópiu mastera (`git checkout master, git pull`)
2. vytvoríš si novú vetvu (`git checkout -b <nazov>`)
3. robíš na svojej vetve - add, commit, push
4. ak chceš integrovať kód do mastera, rebasuj na mastera a oprav konflikty (`git commit, git checkout master, git pull, git checkout <tvoja branch>, git rebase master, git push`)
5. na githube choď na [svoju vetvu](https://github.com/trojsten/liahen/branches) a otvor **pull request**
6. čakaj na review
7. ak nie sú ďalšie pripomienky (a nevznikli medzičasom nové konflikty), môžeš mergenúť pull request, inak doplň/uprav čo treba a znovu čakaj na review

## Čo nepchať do gitu:
- zakomentovaný kód
- nefunkcny kod (do vlastnej branche vprincipe mozte, ale je vhodne to mat v popise ze ten commit nie je funkcny)
