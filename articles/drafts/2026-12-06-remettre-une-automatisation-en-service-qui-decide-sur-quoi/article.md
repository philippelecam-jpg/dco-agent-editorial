# Remettre une automatisation en service : qui décide, sur quoi

*Un incident arrête une automatisation. La vraie question n'est pas technique : c'est celle de la décision de remise en service, et personne ne sait vraiment qui la prend.*

Un incident arrête une automatisation. La production ralentit, les équipes contournent, la pression monte. Et quelqu'un, quelque part, décide de relancer. Sur quelles bases ? Avec quelle autorité ? Ces questions restent trop souvent sans réponse formelle, ce qui transforme la remise en service en un acte de foi plutôt qu'en une décision gouvernée.

Un incident, plusieurs zones d'ombre

Quand une automatisation tombe, l'organisation révèle sa vraie maturité. Dans beaucoup de PME et d'ETI, le premier réflexe est de chercher une cause technique. Le développeur regarde les logs, l'intégrateur ouvre un ticket, le responsable IT pousse un correctif. L'automatisation repart. L'incident est « fermé ».

Mais fermé ne veut pas dire compris. Et compris ne veut pas dire que la décision de relancer était fondée. Ce qui manque presque systématiquement, c'est un processus décisionnel explicite : qui a l'autorité pour valider la remise en service, quelles preuves sont exigibles, et quelle traçabilité est conservée.

Trois rôles qui ne parlent pas le même langage

Dans les organisations qui ont commencé à structurer leur gouvernance IA, on distingue généralement trois profils impliqués dans ce type de décision.

Le responsable métier est celui qui connaît l'impact opérationnel. Il sait ce que l'automatisation produit, à quelle fréquence, pour quels clients ou processus internes. Il peut évaluer si un redémarrage prématuré expose l'organisation à un risque métier. Mais il n'a pas toujours la main sur la décision technique.

Le référent technique, qu'il soit interne ou prestataire, maîtrise le diagnostic. Il identifie la cause racine, propose un correctif, valide que l'environnement est stable. Mais il n'a pas toujours conscience des enjeux métier, réglementaires ou de responsabilité qui entourent l'acte de relancer.

Le responsable de la gouvernance IA, là où ce rôle existe, est celui qui pose les conditions. Il s'assure que la remise en service respecte les règles définies dans la charte IA, que les preuves sont documentées, que la décision est traçable. Dans les PME, ce rôle est souvent porté par le DG ou le DSI par défaut, sans qu'ils en aient formellement la charge.

Si ces trois profils ne parlent pas le même langage et ne partagent pas un cadre commun, la décision de relancer se prend dans le couloir, entre la machine à café et une réunion de production.

Quelles preuves avant de relancer

Une décision de remise en service sérieuse s'appuie sur quatre catégories de preuves, distinctes et non substituables.

Premièrement, le diagnostic de cause racine. Pas une hypothèse, pas un « on pense que ». Un énoncé précis de ce qui a provoqué l'incident, appuyé sur des données observables : logs, traces d'exécution, données d'entrée au moment de la défaillance. Sans ça, on relance en espérant que ça ne se reproduira pas.

Deuxièmement, la validation du correctif. Le correctif a-t-il été testé dans un environnement représentatif ? A-t-il été relu par quelqu'un d'autre que celui qui l'a produit ? Un correctif non validé sur un environnement de test n'est pas un correctif, c'est une tentative.

Troisièmement, l'évaluation des effets de bord. Une automatisation interagit rarement avec un seul système. La correction d'un point peut déplacer le problème ailleurs. Cette évaluation est souvent la plus négligée, parce qu'elle prend du temps et qu'elle exige une cartographie préalable des dépendances.

Quatrièmement, la conformité aux règles de gouvernance en vigueur. Si l'organisation dispose d'une charte IA, d'un registre des automatisations ou d'un cadre de gestion des risques, la remise en service doit être validée au regard de ces documents. Un incident peut révéler qu'une règle de gouvernance a été contournée, ce qui impose une décision plus large avant tout redémarrage.

Une mise en situation pour illustrer

Imaginez, à titre hypothétique, une ETI industrielle dont un outil d'ordonnancement automatisé tombe un vendredi soir. Le lundi matin, la pression de production est maximale. Un technicien IT a identifié une piste, appliqué un correctif en urgence, et l'outil repart avant l'arrivée du responsable de production. L'incident est déclaré résolu.

Six semaines plus tard, un audit interne révèle que le correctif avait créé une fuite de données entre deux lignes de production, non détectée parce que personne n'avait cartographié les dépendances. La cause racine réelle n'était pas celle identifiée. Et la décision de relancer avait été prise par une seule personne, sans mandat, sans preuves suffisantes, sans traçabilité.

Ce scénario est fréquent. Pas parce que les équipes sont négligentes. Parce que l'organisation n'avait pas défini, en amont, qui décide et sur quoi.

Structurer avant que l'incident arrive

La gouvernance d'une remise en service ne se construit pas au moment de l'incident. Elle se prépare avant, dans le calme, quand l'organisation a le temps de réfléchir aux rôles, aux seuils de décision et aux preuves exigibles selon la criticité de l'automatisation.

Une automatisation qui touche des données personnelles, des flux financiers ou des décisions client n'est pas traitée comme une automatisation interne de faible impact. Les niveaux de preuve requis, les acteurs impliqués dans la validation, les délais de remise en service acceptables : tout cela doit être écrit, partagé et connu avant que la machine s'arrête.

La question qui reste ouverte

Les organisations qui déploient des automatisations sans avoir répondu à ces questions ne sont pas irresponsables. Elles sont en avance sur leur propre maturité. L'outil est là, la gouvernance n'a pas suivi.

La vraie question à poser aujourd'hui, avant le prochain incident : dans votre organisation, si une automatisation critique tombait demain matin, qui aurait l'autorité de décider de la relancer, et pourrait-il la justifier par écrit ?

Décisions & Co

#GouvernanceIA #TransformationIA #Automatisation #ManagementDesRisques #PME
