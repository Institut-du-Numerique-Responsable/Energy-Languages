<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-couleur.svg" alt="Institut du Numérique Responsable" width="300">
  </picture>
</p>

🇬🇧 [English version](README.md)

# Energy Languages — édition INR

[![Tests de régression](https://github.com/Institut-du-Numerique-Responsable/Energy-Languages/actions/workflows/runner-tests.yml/badge.svg?branch=main)](https://github.com/Institut-du-Numerique-Responsable/Energy-Languages/actions/workflows/runner-tests.yml)
[![Licence : MIT](https://img.shields.io/badge/Licence-MIT-blue.svg)](LICENSE)
[![Site web](https://img.shields.io/badge/Site%20web-GitHub%20Pages-176b87)](https://institut-du-numerique-responsable.github.io/Energy-Languages/)
[![Édition : INR](https://img.shields.io/badge/%C3%89dition-INR-173d63)](https://github.com/Institut-du-Numerique-Responsable)
[![Données : historiques](https://img.shields.io/badge/Donn%C3%A9es-historiques-8a6200)](docs/BENCHMARK_RESULTS.md)

**Une version dérivée et améliorée d'[Energy-Languages, de Green Software Lab](https://github.com/greensoftwarelab/Energy-Languages), maintenue par l'Institut du Numérique Responsable (INR).**

Cette édition apporte au programme de mesure de l'énergie des corrections ciblées de fiabilité et de sécurité, un orchestrateur commun en Python 3, une génération fiable des entrées, des tests de régression et une documentation plus claire. Les travaux de recherche et les implémentations de benchmarks d'origine restent crédités à leurs auteurs. Il s'agit d'une version dérivée indépendante, et non d'une version officielle du projet amont.

**In English:** this improved version is maintained by the Institut du Numérique Responsable. It fixes three priority defects in the measurement program and adds tests. It builds on the work of Green Software Lab; it does not constitute a new scientific validation of the ranking of languages.

[**Explorer le site public**](https://institut-du-numerique-responsable.github.io/Energy-Languages/) · [Résultats](https://institut-du-numerique-responsable.github.io/Energy-Languages/resultats.html) · [Méthode](https://institut-du-numerique-responsable.github.io/Energy-Languages/methode.html)

<!-- BEGIN GENERATED FINDINGS -->
## Principaux constats tirés des observations historiques

**Lire l'énergie avec le temps d'exécution et la puissance.**

- **L'énergie et le temps d'exécution sont fortement associés :** au sein de chaque benchmark, les corrélations de Spearman vont de 0,938 à 0,996 dans les séries exploratoires retenues.
- **Des écarts de puissance modestes peuvent accompagner de grands écarts d'énergie :** l'exemple n-body ci-dessous illustre le rôle de la durée.
- **Les éléments de preuve sont vérifiables :** les 253 séries, les lignes sources, les signalements de qualité et les calculs sont tous publiés, y compris les séries écartées des comparaisons exploratoires.

| Observation n-body | Rapport Python / C |
|---|---:|
| Énergie médiane du package | 157,5× |
| Temps d'exécution médian | 133,5× |
| Puissance médiane du package | 1,18× |

Ces rapports décrivent l'échantillon hérité, **et non des caractéristiques universelles des langages**. Les métadonnées sur le matériel et l'exécution sont incomplètes ; une corrélation n'établit pas une causalité. [Lire les résultats, les filtres et les limites](docs/BENCHMARK_RESULTS.md).
<!-- END GENERATED FINDINGS -->

## Ce que l'INR a amélioré

- L'échec d'une commande de benchmark arrête désormais la campagne de mesure avec un code de sortie non nul ; les échantillons en échec ne sont pas ajoutés au CSV. Les échantillons déjà terminés sont conservés.
- Les arguments de ligne de commande et les erreurs de fichier de sortie sont contrôlés. Les copies d'arguments sans limite de taille ont été supprimées ; les erreurs d'initialisation arrêtent l'exécution. Chaque échantillon passe par un fichier temporaire, afin qu'une défaillance de capteur ne laisse pas de lignes de résultats partielles.
- L'exécutable RAPL est compilé avec les permissions `755`, qui remplacent l'ancien mode `777`, accessible en écriture à tous.
- Un orchestrateur commun en Python 3 signale les cibles en échec et les cibles manquantes pour les cinq opérations. Les quatre anciens points d'entrée lui délèguent le travail.
- La génération des entrées fonctionne depuis n'importe quel répertoire, réutilise le jeu de données nucléotidique identique et préserve les entrées existantes en cas d'échec de la génération.
- Des tests de régression automatisés vérifient le programme de mesure avec des relevés matériels simulés, l'orchestration avec de vrais Makefiles et la génération des entrées avec de petits jeux de données FASTA.
- Ce README, le [journal des modifications](CHANGELOG.md) et les [limites connues](docs/KNOWN_LIMITATIONS.md) distinguent les améliorations réalisées du travail restant.

Ces changements n'établissent **pas** qu'un langage est plus économe en énergie qu'un autre. Les fichiers CSV existants sont des résultats hérités, et non des mesures produites ou revalidées par l'INR. Aucune nouvelle mesure d'énergie sur matériel n'accompagne cette édition.

## Résultats historiques des benchmarks

Lisez les [résultats et analyses croisées](docs/BENCHMARK_RESULTS.md) (en français), avec des [tableaux détaillés pour chaque benchmark](docs/results/TABLES.md), des graphiques de couverture et d'énergie en fonction du temps, et des exports CSV téléchargeables.

L'analyse sépare les fichiers alternatifs, signale les relevés anormaux et documente chaque filtre. Elle compare de façon descriptive l'énergie, la durée, la puissance dérivée du package, la variabilité et le produit énergie-délai. Elle propose aussi des analyses complémentaires contrôlées sur la mémoire, la taille des entrées, le parallélisme et la mise en régime de l'environnement d'exécution. Il s'agit d'observations héritées aux métadonnées expérimentales incomplètes, et non d'un nouveau classement INR des langages de programmation.

Reproduisez le rapport numérique avec `python3 scripts/analyze_results.py` ; ajoutez `--plots` si Matplotlib est installé pour régénérer les figures.

## Benchmarks COBOL (langage des grands systèmes)

Le répertoire [`COBOL`](COBOL/README.md) ajoute sept benchmarks écrits en COBOL par l'INR et compilés avec GnuCOBOL : n-body, spectral-norm, mandelbrot, fannkuch-redux, fasta, reverse-complement et binary-trees. `tests/test_cobol.py` valide chacun d'eux par rapport à une implémentation indépendante. Aucune mesure d'énergie ne les accompagne pour l'instant.

GnuCOBOL s'exécute sur x86 ou ARM : des relevés de ces programmes ne décriraient pas COBOL sur un mainframe IBM Z. Son arithmétique à virgule flottante est en outre implémentée en logiciel, ce qui rend n-body, spectral-norm et mandelbrot beaucoup plus lents que dans d'autres langages. Voir les [limites de COBOL](COBOL/README.md#limits).

**In English:** seven benchmarks in COBOL, the mainframe language, have been added and validated. They have not been measured yet and do not represent the consumption of an IBM Z mainframe.

## Origine et attribution

Projet amont : [greensoftwarelab/Energy-Languages](https://github.com/greensoftwarelab/Energy-Languages).

Auteurs d'origine : Rui Pereira, Marco Couto, Francisco Ribeiro, Rui Rua, Jácome Cunha, João Paulo Fernandes et João Saraiva.

Recherche : *Energy Efficiency across Programming Languages: How does Energy, Time and Memory Relate?*, SLE 2017. Voir les [liens vers le projet et la recherche d'origine](https://github.com/greensoftwarelab/Energy-Languages#further-reading).

La suite contient des implémentations issues du Computer Language Benchmark Game, regroupées par langage. Conservez les mentions d'attribution de chaque fichier source lorsque vous les redistribuez. La [licence MIT](LICENSE) d'origine et la mention de copyright sont conservées.

Ce dépôt a été initialisé à partir d'un instantané local des sources, sans historique Git. Son commit amont exact n'est pas établi. Le [README fourni avec cet instantané](docs/README-imported.md) est conservé pour référence ; certaines de ses instructions sont obsolètes ou incomplètes.

## Essayer un petit benchmark

Python 3 suffit pour cet exemple ; il ne nécessite ni périphérique RAPL ni accès administrateur :

```sh
python3 Python/n-body/nbody.python3 1000
```

## Lancer les tests de régression

Nécessite Python 3 et un compilateur C (`cc`, ou définissez `CC`) :

```sh
python3 -m unittest discover -s tests -v
```

Ces tests valident le comportement du programme de mesure avec des fonctions RAPL simulées, l'orchestration et la génération des entrées. Ils ne valident ni les relevés d'énergie physiques ni tous les algorithmes de benchmark. Ils nécessitent aussi `make` et Bash.

## Vérifier la sortie des benchmarks avant de mesurer

Un code de sortie nul ne suffit pas. Utilisez une sortie attendue, relue de façon indépendante, avec la même taille d'entrée et la même configuration :

```sh
python3 scripts/verify_output.py --expected reference.txt --report validation.json --atol 1e-9 -- python3 Python/n-body/nbody.python3 1000
```

La commande doit être de confiance. L'outil compare les éléments séparés par des espaces, contrôle les tolérances numériques, rejette les nombres non finis et les commandes en échec, et enregistre les empreintes de hachage des sorties et le contexte d'exécution. Choisissez des tolérances adaptées à l'algorithme et à la précision affichée ; celle de l'exemple n'est pas universelle. Les anciennes cibles `measure` n'imposent pas cette vérification préalable. Voir les [conseils de validation](docs/VALIDATION.md).

## Mesurer l'énergie sur du matériel compatible

Le backend hérité nécessite **Linux et un processeur Intel compatible avec des périphériques MSR accessibles**. Il ne prend pas en charge la mesure native sous macOS/Apple Silicon. Sa détection du processeur et des domaines est ancienne ; consultez les [limites](docs/KNOWN_LIMITATIONS.md) avant d'interpréter les relevés.

```sh
make -B -C RAPL
```

Compilez un benchmark à l'aide de son `Makefile`, en adaptant les chemins des compilateurs et les dépendances à votre environnement. Depuis le répertoire de ce benchmark, l'interface du programme de mesure est la suivante :

```text
../../RAPL/main "command" Language benchmark-name
```

Un shell interprète la commande, ce qui permet aux recettes existantes de redirection d'entrée de fonctionner. Elle doit être de confiance. Les cibles `measure` existantes utilisent `sudo`, ce qui exécute aussi la commande de benchmark avec des privilèges élevés. N'exécutez que des commandes relues, depuis une copie de travail de confiance dont le propriétaire est approprié.

Dix répétitions réussies ajoutent dix lignes à `../Language.csv`. Le format de ligne hérité mélange un point-virgule après le nom du benchmark et des virgules entre les champs d'énergie ; le temps est en millisecondes. Ce n'est pas un tableau à séparateur uniforme. Les erreurs arrêtent l'exécution ; les lignes déjà terminées sont conservées.

## Exécuter ou inspecter les cibles des benchmarks

L'orchestrateur à la racine nécessite Python 3 et `make`. Il parcourt le répertoire courant de façon récursive ; utilisez `--root` pour sélectionner un langage ou un benchmark :

```sh
# Vérifie seulement la disponibilité des cibles ; aucune commande de benchmark n'est exécutée.
python3 compile_all.py measure --check
python3 compile_all.py compile --root C --check

# Exécute une cible après adaptation de ses chemins de compilateur et de ses dépendances.
python3 compile_all.py compile --root C/n-body
```

Actions prises en charge : `compile` (par défaut), `run`, `measure`, `mem`, `clean`.
Les points d'entrée `compile_all.py` propres à certains langages utilisent le même programme et parcourent le répertoire de travail courant, ce qui préserve leur périmètre antérieur.

Une commande en échec ou une cible manquante produit un statut final non nul. Les autres benchmarks disponibles se poursuivent, et un récapitulatif final compte les réussites, les échecs et les cibles manquantes. La sortie est transmise en continu ; redirigez-la lorsque vous lancez des benchmarks qui produisent des sorties volumineuses. Pour `measure`, le programme attend cinq secondes entre les commandes de benchmark exécutées ; ajustez ce délai avec `--delay SECONDS`.

L'inventaire reconnaît les cibles littérales des Makefiles autonomes de la suite. Il ne résout ni les règles générées, ni les Makefiles inclus, ni les noms de cibles issus de l'expansion de variables. La disponibilité signifie seulement qu'une règle existe, et non que son compilateur, ses fichiers d'entrée ou son implémentation sont utilisables. Les dépendances, les répertoires de compilation, les répertoires cachés et l'outil RAPL sont exclus de la découverte. Compilez RAPL séparément, comme indiqué plus haut.

## Générer les jeux de données d'entrée

Depuis une copie de travail neuve, aucune compilation préalable n'est nécessaire :

```sh
bash gen-input.sh
```

Cette commande génère à la racine du dépôt les entrées nucléotide/reverse-complement par défaut avec `n=25000000` et l'entrée regex-redux avec `n=5000000`. Le chemin des sources et le répertoire de sortie ne dépendent pas du répertoire de travail courant. Définissez `PYTHON` pour choisir un exécutable Python 3.

Pour une vérification rapide sur de petites tailles :

```sh
bash gen-input.sh 10 5
```

Les tailles personnalisées apparaissent dans les noms de fichiers (`knucleotide-input10.txt`, `revcomp-input10.txt`, `regexredux-input5.txt`) ; les recettes de benchmark par défaut attendent toujours les tailles par défaut.

Tous les jeux de données sont générés dans un répertoire temporaire avant de remplacer les sorties. Un échec du générateur préserve les fichiers existants. Chaque remplacement final est atomique sur un même système de fichiers, mais le remplacement des trois fichiers ne forme pas une transaction unique face à une interruption ou à des erreurs de disque.

Les jeux de données par défaut sont volumineux. Les versions des compilateurs, les options, les tailles d'entrée, le nombre de threads et la configuration de la machine influent sur les résultats. Certaines cibles et certaines sources sont manquantes ; voir les [limites connues](docs/KNOWN_LIMITATIONS.md).

## Contribuer

Signalez les problèmes reproductibles en indiquant la commande, la version de l'environnement d'exécution ou du compilateur, le système d'exploitation et les caractéristiques du matériel. Pour les changements qui touchent à la mesure, incluez des tests de régression et distinguez les vérifications simulées de la validation sur matériel. Conservez l'attribution au projet amont et documentez les changements de l'INR dans `CHANGELOG.md`.
