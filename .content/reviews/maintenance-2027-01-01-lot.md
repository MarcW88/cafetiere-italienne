# Audit maintenance — 2027-01-01

Checkout propre de `main` `6c41c4ce280b1d3e9b41213f4b1bff9e68e38148`. Les PR ouvertes #42 et #43 ont été examinées ; leurs lots ont été exclus. Le lot suivant de la rotation a été audité selon les workflows existants, sans nouvelle méthode.

| URL | Mode | Décision | Valeur / limites |
|---|---|---|---|
| /comparatifs/meilleure-cafetiere-italienne/ | AUDIT | KEEP | Aide au choix sans podium fondé sur une donnée non vérifiée. |
| /guides/cafetiere-italienne-vs-espresso/ | AUDIT | KEEP | Différence de méthode explicitée ; pas de test physique revendiqué. |
| /modeles/bialetti-moka-induction/ | PAGE_AUDIT | KEEP | Fiche modèle inchangée ; toute correction nécessite workflow v2 et décision humaine. |
| /comparatifs/petite-cafetiere-italienne/ | AUDIT | KEEP | Critères de petite capacité conservés sans conversion arbitraire. |
| /guides/changer-joint-cafetiere-italienne/ | AUDIT | KEEP | Procédure d’entretien ; limites et compatibilités de joint à vérifier par référence. |
| /modeles/bialetti-venus/ | PAGE_AUDIT | KEEP | Aucun alignement de nom ou de review fabriqué ; baseline du validateur signalée. |
| /guides/comment-choisir-cafetiere-italienne/ | AUDIT | KEEP | Guide d’arbitrage, sans classement automatique. |
| /guides/comment-utiliser-cafetiere-italienne/ | AUDIT | KEEP | Procédure générale, sans promesse de résultat gustatif garanti. |
| /guides/detartrer-cafetiere-italienne/ | AUDIT | KEEP | Entretien ; produits et matériaux restent dépendants des instructions fabricant. |
| /guides/dosage-cafe-cafetiere-italienne/ | AUDIT | KEEP | Dosage présenté comme repère, sans conversion tasses/ml/personnes inventée. |

## Preuves et inconnues

Les pages et leurs registres ont été relus ; prix, disponibilité, ASIN, compatibilité induction et tests physiques ne sont pas ajoutés. Les informations dépendant d’une variante, d’un matériau, d’un joint ou d’une génération restent à confirmer par documentation fabricant actuelle. Aucun contenu, URL, canonical, robots ou asset n’a été modifié.

Les deux pages modèles restent en `PAGE_AUDIT` uniquement. Le validateur modèle doit être réévalué sur la baseline actuelle ; aucun PASS, nouvelle date de review ou correction de registry n’est fabriqué dans ce lot.
