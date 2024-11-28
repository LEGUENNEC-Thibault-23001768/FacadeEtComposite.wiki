### Welcome to the FacadeEtComposite wiki!

<code style="color : aqua">text</code>
## <span style="color: #26B260"> Façade </span>
Le pattern Façade offre une interface simplifiée vers un ensemble complexe de sous-systèmes. Il permet de réduire la complexité en masquant les détails d'implémentation

### Avantages et inconvénients

:heavy_check_mark: Vous pouvez isoler votre code de la complexité du sous-système
 
:-1: Une façade peut devenir un "_God Object_"(https://fr.wikipedia.org/wiki/God_object) associée à toutes les classes de l'application.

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