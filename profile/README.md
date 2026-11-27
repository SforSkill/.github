<p align="center"><img src="assets/projet-s.gif" alt="Project S — FPS tactique compétitif en Rust, serveur autoritaire, tir déterministe" width="100%"></p>

## Project S

Un FPS tactique compétitif écrit en Rust. Le serveur est autoritaire et tourne à 128 Hz ; le tir est déterministe, sans dispersion aléatoire à l'arrêt ; le réseau est chiffré, et chaque joueur ne reçoit que ce qu'il peut voir (anti-wallhack par gestion d'intérêt). Les personnages, en peinture liquide, restent purement cosmétiques : la hitbox ne dépend jamais du rendu.

**État : alpha.** Jouable en local contre des bots et en réseau sur un serveur dédié.

| | |
|---|---|
| Télécharger | [Dernière version (Windows, Linux)](https://github.com/SforSkill/Projet-S/releases) |
| Jouer | [Démarrage rapide](https://github.com/SforSkill/Projet-S/blob/main/QUICKSTART.md) |
| Héberger un serveur | [Déploiement](https://github.com/SforSkill/Projet-S/blob/main/docs/deployment.md) |
| Comprendre le code | [Architecture](https://github.com/SforSkill/Projet-S/blob/main/docs/architecture.md) · [Carte du code](https://github.com/SforSkill/Projet-S/blob/main/docs/codemap.md) |
| Contribuer | [Guide](https://github.com/SforSkill/Projet-S/blob/main/CONTRIBUTING.md) · [Signaler une faille](https://github.com/SforSkill/Projet-S/security/advisories/new) |

**Stack** : Rust · Bevy · egui · UDP chiffré · Docker / Kubernetes (Agones) pour les serveurs.
