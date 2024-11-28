### Welcome to the FacadeEtComposite wiki!


## Façade `#4287f5`
Le pattern Façade offre une interface simplifiée vers un ensemble complexe de sous-systèmes. Il permet de réduire la complexité en masquant les détails d'implémentation

Schéma pour illustrer le pattern Facade:

```mermaid
graph TD;
    Client-->Facade;
    Facade-->ClasseDuSousSystème;
    ClasseDuSousSystème-->ClasseDuSousSystème1;
    ClasseDuSousSystème-->ClasseDuSousSystème2;
    ClasseDuSousSystème2-->ClasseDuSousSystème3;
```


## Composite
Le pattern Composite permet de manipuler des objets individuels et des compositions d'objets de manière uniforme. Idéal pour représenter des hiérarchies d'éléments