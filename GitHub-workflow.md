## Branches  

- la branche dev est configurée pour ne pas permettre les commits directs
- la PR d'une branche de feature vers dev en `Squash and merge` pour les features
- pour une mep, pas de tag, juste une PR en `Rebase and merge` (ou rebase direct) de dev vers main
- pour un bugfix critique en prod, branch depuis main puis PR squash sur main et cherry pick du commit de PR sur dev
