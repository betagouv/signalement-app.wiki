Ce document synthétise la gestion des accès dans SignalConso.

## Comptes utilisateurs

Les accès authentifiés à la plateforme se font via un compte utilisateur, consistant en un identifiant et un mot de passe.
L'identifiant est l'adresse email rattachée au compte.

## Utilisateurs concernés

Les types d'utilisateurs concernés par la gestion des accès sont :
* Agents de la DGCCRF
* Administrateurs de SignalConso
* Professionnels

Les consommateurs n'ont, à ce jour, pas de compte utilisateurs sur SignalConso.

## Interfaces de gestion des accès

### Accès membres DGCCRF

Les agents DGCCRF peuvent être invités à rejoindre SignalConso par les administrateurs de SignalConso.
Les administrateurs disposent pour cela d'un lien _Inviter un utilisateur DGCCRF_ qui leur permet de saisir une adresse email.
Un email est alors envoyé au destinataire, avec un lien sécurisé permettant de finaliser la création d'un compte agent DGCCRF sur SignalConso.

### Accès administrateurs

Créé manuellement par l'équipe SignalConso.

### Accès professionnel

#### Création initiale du compte

Les professionnels qui souhaitent consulter un signalement doivent avoir un compte sur SignalConso.
Pour créer ce compte, ils reçoivent un courrier avec un code d'activation.
Ce code d'activation, associé au SIRET de leur entreprise, leur permet ensuite de demander un lien d'activation sur SignalConso en saisissant leur email.
Ce lien sécurisé permet ensuite de finaliser la création d'un compte utilisateur "pro" rattaché à l'entreprise

#### Invitation d'autres utilisateurs

Le lien _Gérer les accès_ permet ensuite d'inviter d'autres utilisateurs, qui recevront à leur tour un lien sécurisé.

#### Accéder à plusieurs entreprises

La section _Mes entreprises_ permet de rattacher une nouvelle entreprise à un compte utilisateur déjà existant, permettant donc d'accéder à plusieurs établissements simultanément.

### Aspects techniques

#### Jetons d'accès

La table `auth_tokens` contient des codes, dont le type est précisé dans le champ `kind` :
* `kind=COMPANY_INIT` pour les codes d'activation initiaux, qui sont communiqués dans le courrier (sur 6 chiffres) et ne sont pas rattachés à une adresse email en particulier.
* `kind=COMPANY_JOIN` pour les liens sécurisés qui permettent de rejoindre une entreprise (soit par utilisation d'un token `COMPANY_INIT` soit sur invitation), ces tokens sont envoyés à une adresse email spécifique (champ `emailed_to`) qui sera forcément celle du compte créé (elle est donc considérée comme validée).
Ces deux premiers types de jetons ont un `company_id` qui indique l'entreprise pour laquelle l'accès doit être donné ainsi qu'un `level` pour indiquer le niveau d'accès à l'entreprise.
* `kind=DGCCRF_ACCOUNT` pour les tokens qui permettent de créer un compte agent DGCCRF via un lien sécurisé, dont le fonctionnement est similaire aux `COMPANY_JOIN`.

Les autres champs permettent de gérer l'expiration et la validité (après utilisation, les jetons sont invalidés) des jetons.

#### Table des accès

La table `company_accesses` permet de préciser les niveaux d'accès aux entreprises (c'est une table de jointure entre les utilisateurs et les entreprises).

Lorsqu'un token `COMPANY_JOIN` est utilisé, un accès est créé dans cette table et le token est invalidé.
Les tokens de type `COMPANY_INIT` pour la même entreprise sont également invalidés.
Toutes ces opérations se font dans une même transaction SQL, pour éviter les incohérences.