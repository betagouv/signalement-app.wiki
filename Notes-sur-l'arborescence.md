# Notes sur l'arborescence

### companyKind

> Permet de définir le type de saisie pour l'étape 3 (entreprise) en fonction du parcours.

* Valeurs possibles :
    * SIRET => identification obligatoire
    * WEBSITE => champs de saisie d'un site internet + identification facultative
* Se rajoute directement au niveau d'une catégorie ou d'une sous catégorie et se propage par défaut dans toute la suite du parcours.
* Si à la fin du parcours aucune valeur n'a été trouvée, une question supplémentaire `Est-ce que votre problème fait suite à un achat sur internet ?` est ajoutée automatiquement

```
Exemple d'utilisation

- title: categorie 1
  companyKind: 'SIRET'
  subcategories: 
      - title: sous-catégorie 1
      - title: sous-catégorie 2
        companyKind: 'WEBSITE'
- title: categorie 2
      - title: sous-catégorie 1
      - ...
    

aura les impacts suivants :
 - catégorie 1 - sous catégorie 1 => Identification de l'entreprise obligatoire  à l'étape 3
 - catégorie 1 - sous catégorie 2 => Saisie site + identification de l'entreprise facultative à l'étape 3
 - catégorie 2 - sous catégorie 1 => ajout d'une question "Est-ce que votre problème fait suite à un achat sur internet ?" à l'étape 1
                                  => en fonction de la réponse, à l'étape 3 : saisie site et identification facultative ou identification obligatoire 
```


### tags

> Permet de définir une liste de tags associés au signalement en fonction du parcours.

* Contient une liste de mot :
* Se rajoute au niveau d'une sous catégorie et se propage dans toute la suite du parcours.
* L'ensemble des tags associés aux sous catégories d'un parcours se cumulent

```
Exemple d'utilisation

- title: categorie 1
  companyKind: 'SIRET'
  tags:
    - tag1
    - tag2
  subcategories: 
      - title: sous-catégorie 1
        tags:
           - tag11
      - title: sous-catégorie 2
    

aura les impacts suivants :
 - catégorie 1 - sous catégorie 1 => tag1 + tag2 + tag11
 - catégorie 1 - sous catégorie 2 => tag1 + tag2
```