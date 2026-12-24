---
title: "CVperJob — un CV réécrit pour chaque offre d'emploi"
summary: "Mon propre produit : on colle son CV et une offre, et on reçoit un CV réécrit pour cette offre, une lettre et un rapport d'adéquation, en PDF ou DOCX."
role: "Fondateur et seul développeur"
period: "Nov. 2026 – aujourd'hui"
named: true
liveUrl: "https://cvperjob.com"
order: 2
stack: ["Next.js", "TypeScript", "Tailwind CSS", "shadcn/ui", "Supabase", "PostgreSQL", "Claude API", "Playwright"]
facts:
  - value: "8"
    label: "modèles de documents, chacun téléchargeable en PDF et DOCX"
    source: "https://cvperjob.com/en/pricing"
  - value: "7"
    label: "langues dans lesquelles les documents peuvent être rédigés"
    source: "https://cvperjob.com/en/pricing"
  - value: "3 900+"
    label: "tests automatisés, des tests unitaires aux parcours complets dans le navigateur"
    source: "repo:cvperjob"
  - value: "370+"
    label: "commits, tous écrits par moi"
    source: "repo:cvperjob"
image: "../../../assets/work/cvperjob.png"
imageAlt: "Page d'accueil de CVperJob avec un CV adapté et son rapport d'adéquation"
---

## Le produit

CVperJob transforme un CV et une offre d'emploi en trois documents écrits pour cette offre : un CV adapté, une lettre de motivation et un rapport d'adéquation. Le rapport note la correspondance sur 100 et liste ce que l'offre demande, ce que le CV couvre et ce qui manque. Le visiteur modifie les documents sur la page et les télécharge en PDF ou en DOCX. La première candidature est gratuite ; ensuite, trois forfaits mensuels sont proposés. Le site est en anglais et en français.

## Mon rôle

C'est mon propre produit. J'ai rédigé les spécifications produit et design, construit toute la stack et je l'exploite sur mon propre serveur. Tous ses commits sont de moi.

## Ce que j'ai construit

- **Une IA qui n'invente rien.** Les documents sont réécrits uniquement à partir du CV de la personne. Les noms, dates, chiffres et autres faits du résultat sont vérifiés par rapport à l'original, les manques sont signalés au lieu d'être comblés, et une liste montre ce qui a changé et pourquoi.
- **N'importe quel CV, n'importe quelle offre.** Le CV peut être collé ou envoyé en PDF ou DOCX, et l'offre collée en texte ou sous forme de lien.
- **Huit modèles.** Classique, Moderne, Élégant, Exécutif, Colonne latérale, Chronologie, Compact et Créatif, avec un changement de modèle gratuit sur une candidature terminée et des documents dans sept langues.
- **Connexion sans mot de passe.** Un lien magique, Google ou LinkedIn, derrière une vérification anti-robot.
- **Forfaits mensuels.** Trois forfaits selon le nombre de candidatures par mois, payés via Whop, avec un registre qui compte chaque candidature.
- **Auto-hébergé.** L'application Next.js et un Supabase auto-hébergé (PostgreSQL avec sécurité au niveau des lignes, stockage privé pour les CV) tournent sur mon propre VPS, sous une politique de sécurité du contenu stricte.

## Problèmes difficiles

- **Une sortie honnête d'un modèle de langage.** Un modèle à qui l'on demande d'« améliorer » un CV a tendance à ajouter des compétences que la personne n'a pas. L'analyse et l'adaptation sont deux étapes séparées, et la vérification des faits et la liste des changements rendent chaque modification traçable.
- **Un document, deux formats.** Chacun des huit modèles produit le même contenu en PDF et en fichier Word modifiable, pour que ce que le visiteur modifie soit ce qu'il télécharge.
