# Menu flatchr.io v2

- `maquette-menu-v2.html` : maquette interactive FR/EN (retours appliqués, points à valider, traduction).
- `icones-hubspot/` : icônes à importer dans HubSpot (Tabler, couleurs Flatchr) : truck, building-factory-2, crane, home-heart (nouveaux secteurs), heart-handshake (Clients).
- `icones/` : icônes Tabler d'origine (licence MIT) utilisées par la maquette.
- `pour-qui-3-colonnes.css` : règle CSS pour passer « Pour qui ? » sur 3 colonnes (ordinateur ≥ 992 px, 1 colonne sur mobile). Testée sur le site en ligne à 1440 et 1024 px.

## Mise en œuvre HubSpot (module global « header »)

1. **Badges IA** : colonnes Fonctionnalités, vider le champ tag de Matching de CV, Agenda partagé et Fonctionnalités IA. Garder « Agent IA » sur OCTO.
2. **Pour qui ?** : ajouter 4 éléments (icône, titre, accroche, lien) :
   - Transport et logistique · « Recrutez chauffeurs et préparateurs toute l'année » · `/ats-recrutement-transport-logistique` · `truck.svg`
   - Industrie · « Attirez les profils de production » · `/ats-recrutement-secteur-industrie` · `building-factory-2.svg`
   - BTP · « Recrutez pour vos chantiers, même en tension » · `/ats-recrutement-secteur-btp` · `crane.svg`
   - Services à la personne · « Trouvez vite des intervenants fiables » · `/ats-recrutement-secteur-services-a-la-personne` · `home-heart.svg`
   Puis coller `pour-qui-3-colonnes.css` à la fin du CSS du module header (ou du child.css).
3. **Clients** : remplacer l'image `diversity_1-2.png` par `heart-handshake.svg`.
4. **EN** : reprendre les libellés et liens du tableau « Traduction FR → EN » de la maquette dans le header des pages EN.
