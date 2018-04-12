## Hierarchia branchy
* Dla każdej user-story tworzony jest branch na remote/origin, który mergowany jest do mastera po zamknięciu user-story (nie wcześniej). Np. dla user-story [KRIS-7] powinien powstać branch KRIS-7.

`$ git checkout -b KRIS-7`

`$ git push origin KRIS-7`
* Dla każdego zadania w ramach user-story również tworzony jest branch na remote/origin (od danego user-story), który po zakończeniu zadania mergowany jest do brancha odpowiedniej user-story. Np. dla zadania [KRIS-7.C.1] powinien powstać branch KRIS-7.C.1, który po zrealizowaniu zadania mergowany jest do KRIS-7 - **uwaga: nigdy bezpośrednio do mastera!**


