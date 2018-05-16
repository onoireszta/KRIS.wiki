## Hierarchia branchy
* Dla każdej user-story tworzony jest branch, np. dla user-story [KRIS-7] powinna powstać gałąź KRIS-7. Widoczna jest ona nie tylko lokalnie, ale należy ją również 'wypchnąć' do remote-origin.

`$ git checkout -b KRIS-7`

`$ git push origin KRIS-7`

* Każde zadanie w ramach user-story wykonywane jest w obrębie jego brancha (np. KRIS-7). Nie są tworzone osobne gałęzie dla zadań. Konflikty rozwiązywane są na poziomie tej gałęzi. 

* Po ukończeniu user-story tworzony jest pull request. Po rozwiązaniu ewentualnych problemów gałąź jest merge'owana do mastera, a zmiany pushowane.

[tworzenie pull request](https://help.github.com/articles/creating-a-pull-request/)

`$ git checkout master`

`$ git merge --no-ff KRIS-7`

`$ git push origin master`

