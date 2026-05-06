# Definition of Ready & Definition of Done — HabitPulse

## Definition of Ready (DoR)
Un ticket est prêt à être pris en sprint si :
- [ ] Le titre suit le format User Story : "En tant que [persona], je veux [action] afin de [bénéfice]"
- [ ] Les critères d'acceptation sont écrits en Gherkin (Given / When / Then)
- [ ] Le ticket est estimé en story points
- [ ] Les dépendances sont identifiées et résolues
- [ ] Les maquettes ou specs techniques sont attachées si nécessaire

## Definition of Done (DoD)
Un ticket est Done si :
- [ ] Le code est mergé sur `develop` via PR reviewée
- [ ] Les tests unitaires couvrent les nouveaux comportements
- [ ] Le lint et les tests CI passent au vert
- [ ] La fonctionnalité est déployée sur l'environnement staging
- [ ] Les critères d'acceptation Gherkin sont vérifiés
- [ ] Pas de `TODO` ni `console.log` laissés dans le code
