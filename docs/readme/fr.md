![Bannière de n8n](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/readme-banner.jpg)

<div align="center" dir="ltr">

[English](../../README.md) · [فارسی](fa.md) · [Deutsch](de.md) · [العربية](ar.md) · [Español](es.md) · **Français** · [日本語](ja.md) · [Português (Brasil)](pt-BR.md) · [Русский](ru.md) · [Türkçe](tr.md) · [简体中文](zh-CN.md)

</div>

# n8n – La plateforme de création d’agents IA et d’automatisation des flux de travail

n8n est une plateforme fair-code qui permet de créer et de déployer des agents IA et des flux de travail. Associez un éditeur visuel à votre propre code, hébergez n8n sur votre infrastructure ou dans le [cloud](https://app.n8n.cloud/login) et profitez de plus de 1 500 intégrations. Du prototype à la mise en production, vous pouvez compter sur l’IA pour automatiser vos tâches quotidiennes.

![Capture d’écran de n8n.io](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

## Principales fonctionnalités

- **Automatisation conçue pour l’IA** — Créez et mettez en service des flux de travail intégrant l’IA et des agents capables d’enchaîner plusieurs étapes à l’aide de vos propres données, modèles et outils
- **Libre choix des modèles** — Utilisez les modèles d’OpenAI, d’Anthropic ou de Google, ou des modèles open source, et changez de fournisseur sans modifier votre architecture
- **Du prototype à la production** — Concevez des flux de travail IA en plusieurs étapes qui intègrent des règles logiques, des appels d’outils et des validations humaines, avec une visibilité complète sur l’exécution
- **Du code à la demande** — Associez la conception visuelle à JavaScript, à Python et aux paquets npm pour créer des flux de travail IA avancés
- **IA adaptée aux entreprises** — Hébergez n8n sur votre infrastructure ou déployez-le en toute sécurité avec un contrôle d’accès par rôle, des journaux d’audit et des fonctions de gestion des données sensibles
- **Tirez parti de l’existant** — Reliez l’IA à vos systèmes grâce à plus de 1 500 intégrations et plus de 9 000 [modèles de flux de travail](https://n8n.io/workflows)

## Démarrage rapide

Essayez n8n dès maintenant avec notre script d’installation. Vous aurez besoin de [Docker](https://www.docker.com/).

```sh
curl -fsSL https://get.n8n.io | sh
```

Vous pouvez aussi déployer n8n manuellement avec [Docker](https://docs.n8n.io/hosting/installation/docker/).

```
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Accédez à l’éditeur à l’adresse http://localhost:5678

## Ressources

- 📚 [Documentation](https://docs.n8n.io)
- 🔧 [Plus de 1 500 intégrations](https://n8n.io/integrations)
- 💡 [Exemples de flux de travail](https://n8n.io/workflows)
- 🤖 [Guide de l’IA et de LangChain](https://docs.n8n.io/advanced-ai/)
- 👥 [Forum de la communauté](https://community.n8n.io)
- 📖 [Tutoriels de la communauté](https://community.n8n.io/c/tutorials/28)

## Assistance

Besoin d’aide ? Rendez-vous sur le forum de la communauté pour obtenir de l’aide et échanger avec d’autres utilisateurs.
[community.n8n.io](https://community.n8n.io)

## Licence

n8n suit le modèle [fair-code](https://faircode.io) et est distribué sous les licences [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) et [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md).

- **Code source disponible** — Vous pouvez consulter le code source à tout moment
- **Auto-hébergement** — Déployez n8n où vous le souhaitez
- **Extensibilité** — Ajoutez vos propres nœuds et fonctionnalités

Les [licences Enterprise](mailto:license@n8n.io) donnent accès à des fonctionnalités supplémentaires et à un accompagnement renforcé.

Pour en savoir plus sur le modèle de licence, consultez la [documentation](https://docs.n8n.io/n8n-community-license/).

## Contribuer

Vous avez trouvé un bug 🐛 ou vous avez une idée de fonctionnalité ✨ ? Consultez notre [guide de contribution](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md) pour configurer votre environnement de développement et découvrir les bonnes pratiques du projet.

### Proposer une modification à ce fork

1. [Créez un fork de ce dépôt](https://github.com/mohamadkheiry/n8n/fork) ou utilisez votre fork existant.
2. Créez une branche à partir de la branche `master` de `mohamadkheiry/n8n`. Apportez vos modifications et testez-les, puis poussez la branche vers votre fork.
3. [Ouvrez la page de comparaison](https://github.com/mohamadkheiry/n8n/compare/master...master?expand=1) et sélectionnez **compare across forks** si nécessaire. Choisissez `mohamadkheiry/n8n` dans **base repository**, `master` dans **base**, votre fork dans **head repository** et votre branche dans **compare**.
4. Cliquez sur **Create pull request**, décrivez la modification et les tests effectués, puis envoyez la demande.

[Voir les pull requests de ce fork](https://github.com/mohamadkheiry/n8n/pulls)

## Rejoignez l’équipe

Vous souhaitez façonner l’avenir de l’automatisation ? Consultez nos [offres d’emploi](https://n8n.io/careers) et rejoignez notre équipe !

## Que signifie n8n ?

**Réponse courte.** C’est l’abréviation de « nodemation » et cela se prononce « n-eight-n » en anglais.

**Réponse longue.** « On me pose assez souvent la question (plus souvent que je ne l’aurais cru), alors je me suis dit que le mieux était sans doute d’y répondre ici. Je cherchais un bon nom pour le projet, avec un nom de domaine encore libre, et je me suis très vite rendu compte que tous les bons noms qui me venaient à l’esprit étaient déjà pris. J’ai donc fini par choisir “nodemation”. Le début, “node-”, vient du fait que le projet utilise une vue en nœuds ainsi que Node.js. La fin, “-mation”, vient du mot anglais “automation”, qui signifie “automatisation”, précisément ce que le projet est censé faciliter. Seulement, je trouvais ce nom trop long et je ne m’imaginais pas taper un nom aussi long à chaque fois en ligne de commande. C’est comme ça que j’en suis arrivé à “n8n”. » — **Jan Oberhauser, fondateur et directeur général de n8n.io** (traduit de l’anglais)
