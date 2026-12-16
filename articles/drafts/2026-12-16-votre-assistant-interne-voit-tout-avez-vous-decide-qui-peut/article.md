# Votre assistant interne voit tout. Avez-vous décidé qui peut recevoir quoi

*Un assistant connecté à votre base documentaire ne fait pas de distinction selon l'interlocuteur. Il restitue ce qu'il trouve. C'est un problème de gouvernance, pas de technique.*

Un commercial junior tape une question sur un client stratégique. L'assistant interne lui restitue des extraits du contrat cadre négocié par la direction commerciale, avec les remises accordées, les clauses de résiliation, les engagements de volume. Personne n'a trichi. L'outil a simplement fait son travail.

Ce scénario est hypothétique. Mais la situation qu'il décrit est réelle dans de nombreuses PME et ETI qui ont déployé un assistant interne connecté à une base documentaire. Les règles de visibilité n'ont pas été définies. Ou elles l'ont été une fois, au moment du déploiement, puis figées et oubliées.

Le vrai problème : qui décide

La question technique est souvent résolue en quelques jours par un prestataire ou un développeur interne. On indexe les documents, on branche l'assistant, on ouvre les accès. Ce qui n'est presque jamais posé avant le déploiement, c'est la question organisationnelle : pour chaque catégorie de document ingéré, qui dans l'entreprise est légitime pour décider quels profils utilisateurs peuvent en recevoir une restitution ?

Cette question n'est pas la même que celle des droits d'accès aux bases d'alimentation. On peut très bien avoir sécurisé l'accès à un répertoire de fichiers et n'avoir défini aucune règle sur ce que l'assistant peut restituer à partir de ce répertoire. Les deux niveaux sont distincts. L'assistant est un intermédiaire. Et cet intermédiaire, sans règle de visibilité différenciée, traite tous les interlocuteurs de la même façon.

Ce que contient vraiment votre base

Une base documentaire d'ETI n'est pas homogène. Elle contient des procédures opérationnelles accessibles à tous, des contrats cadres clients réservés à la direction commerciale, des grilles tarifaires fournisseurs connues du seul service achats, des notes RH confidentielles, des comptes rendus de CODIR, des présentations stratégiques. Tout cela peut avoir été ingéré dans la même base, parfois sans inventaire préalable, parfois parce que quelqu'un a simplement connecté un répertoire entier.

L'assistant, lui, ne lit pas les en-têtes de confidentialité. Il ne reconnaît pas la mention "usage interne direction" inscrite en bas de page d'un PDF. Il indexe. Il restitue. La distinction entre ce qui est visible et ce qui ne l'est pas doit être définie en amont, par des humains, et codifiée dans le paramétrage.

Éliciter les règles avant de les coder

C'est là que le travail d'élicitation devient indispensable. Avant de configurer quoi que ce soit, il faut faire sortir de l'organisation les règles implicites de visibilité qui existent déjà dans les pratiques. Qui envoie quoi à qui par mail ? Quels documents ne circulent que dans certaines réunions ? Quelles informations le management communique en cascade et lesquelles restent à un seul niveau ?

Ces règles existent. Elles ne sont pas écrites. Elles vivent dans les habitudes, dans les hiérarchies informelles, dans les réflexes de discrétion que les collaborateurs ont intégrés au fil du temps. L'assistant interne n'a accès à aucune de ces règles implicites. Il faut les rendre explicites pour pouvoir les codifier.

L'élicitation porte donc sur deux questions concrètes. Première question : quelles sont les catégories de documents présents dans la base, et pour chacune, quel niveau de sensibilité lui attribue-t-on ? Deuxième question : pour chaque catégorie, quels profils utilisateurs sont autorisés à recevoir une restitution, et qui dans l'organisation valide cette décision ?

La réponse à la seconde question varie selon les entreprises. Dans certaines ETI, c'est la direction générale qui pose ces règles pour les documents stratégiques. Dans d'autres, chaque direction métier est souveraine sur ses propres documents. Les deux approches peuvent fonctionner. Ce qui ne fonctionne pas, c'est l'absence de décision.

Codifier n'est pas une fin en soi

Une fois les règles élicitées et validées, elles doivent être traduites en paramétrage. Selon l'architecture choisie, cela peut prendre plusieurs formes : filtres par profil utilisateur appliqués à l'indexation, séparation des bases par niveau de confidentialité, règles de récupération conditionnelle selon l'identifiant de la session. La forme importe moins que la stabilité du dispositif.

Mais codifier n'est pas clore. Les documents changent. Les postes évoluent. Un commercial junior devient responsable de compte. Un prestataire externe accède temporairement à l'assistant. Un document confidentiel est déclassifié. Les règles de visibilité doivent être révisées régulièrement, selon un rythme décidé et tenu.

C'est précisément ce point que les organisations négligent le plus souvent. Le paramétrage initial est fait avec soin. Puis l'assistant tourne. Les documents s'accumulent. Et les règles ne suivent plus ce que la base contient réellement.

La question que chaque dirigeant devrait poser

Aujourd'hui, si vous demandez à votre assistant interne de restituer les conditions tarifaires de votre meilleur fournisseur, que reçoit un collaborateur qui n'est pas habilité à les connaître ? La réponse à cette question est un indicateur direct de la maturité de votre gouvernance documentaire.

Définir qui voit quoi n'est pas une contrainte de conformité. C'est une décision de management. Et comme toute décision de management, elle doit être posée, validée, tracée, et revisitée. L'outil ne le fera pas à votre place.

Décisions & Co

#GouvernanceIA #TransformationIA #KnowledgeManagement #BasesDeConnaissance #PME
