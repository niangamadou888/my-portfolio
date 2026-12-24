---
title: "SunuVideo — des pubs vidéo à partir d'une photo produit"
summary: "Réalisé pour un client : le vendeur envoie une photo de son produit et reçoit une pub vidéo verticale de 15 secondes avec voix off, musique et sous-titres."
role: "Seul développeur (pour un client)"
period: "Nov. 2026 – aujourd'hui"
named: true
liveUrl: "https://sunuvideo.com"
order: 3
stack: ["Python", "FastAPI", "Next.js", "TypeScript", "PostgreSQL", "FFmpeg", "Docker", "Claude API"]
facts:
  - value: "15 s"
    label: "pubs verticales 9:16 avec voix off, musique et sous-titres incrustés"
    source: "https://sunuvideo.com"
  - value: "~10 min"
    label: "d'une photo produit à une vidéo prête à publier"
    source: "https://sunuvideo.com"
  - value: "900+"
    label: "tests automatisés : API, worker et application web"
    source: "repo:sunuvideo"
  - value: "115"
    label: "commits, tous écrits par moi"
    source: "repo:sunuvideo"
image: "../../../assets/work/sunuvideo.png"
imageAlt: "Page d'accueil de SunuVideo avec une photo produit transformée en script vidéo de quatre plans"
---

## Le produit

SunuVideo est un studio de pubs vidéo pour les petits vendeurs du Sénégal et d'Afrique de l'Ouest qui vendent sur WhatsApp, TikTok, Instagram et Facebook. Le vendeur envoie une photo de son produit et ajoute son nom, son prix et l'appel à l'action. Environ dix minutes plus tard, il télécharge une pub verticale de 15 secondes avec voix off en français, musique et sous-titres incrustés. L'application est en français et pensée pour les téléphones Android de milieu de gamme en données mobiles.

## Mon rôle

Je l'ai construit de bout en bout pour un client, du pipeline de génération au serveur de production. Les 115 commits sont de moi.

## Ce que j'ai construit

- **Un pipeline de génération.** Claude écrit un storyboard de quatre plans et le texte de la voix off. Chaque plan est généré en vidéo à partir de la photo du vendeur via Magnific, la voix off est lue par une voix ElevenLabs, et FFmpeg monte le tout avec la musique et les sous-titres.
- **Une file de tâches que le vendeur peut suivre.** Un worker Python prend les tâches dans une file PostgreSQL, et le vendeur suit chaque étape (script, vidéo, voix off, montage) jusqu'à ce que le MP4 soit prêt.
- **Des comptes avec des garde-fous.** Inscription ouverte par e-mail et mot de passe, limites sur les connexions et les inscriptions, et plafond quotidien par compte. La première vidéo est offerte, avec un filigrane.
- **Crédits et paiements.** Des packs de crédits payés via PayTech, avec un espace d'administration qui affiche les paiements et les soldes.
- **Production.** Docker Compose sur un VPS derrière nginx, avec un stockage compatible S3 pour les photos et les vidéos.

## Problèmes difficiles

- **Garder le produit reconnaissable.** Chaque plan est généré avec la photo du vendeur comme référence, pour que le produit reste reconnaissable du plan en studio à la scène du marché.
- **Des promesses honnêtes sur un pipeline coûteux.** Chaque pub consomme de vrais crédits de génération : l'application a donc des plafonds quotidiens, affiche l'avancement de chaque tâche et promet une dizaine de minutes, jamais quelques secondes. La voix off en wolof reste « bientôt » tant que des locuteurs natifs ne l'ont pas validée.
