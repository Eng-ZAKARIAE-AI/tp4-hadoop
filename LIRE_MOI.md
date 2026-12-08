# Ressources du TP4 — MapReduce et YARN

Ce pack accompagne **TP4_MapReduce_YARN_Revision.docx**, version du 1er décembre 2026. Il reprend exactement les trois sources Java, les jeux de validation et les configurations du document. Le TP4 se déroule après le TP3 et réutilise le cluster Docker/HDFS installé au TP2.

## 1. Contenu

| Emplacement dans l'archive | Utilisation |
| --- | --- |
| compose.tp4-yarn.yaml | Complément à compose.yaml du TP2/TP3 ; ne constitue pas un cluster autonome. |
| tp4/config/ | yarn-site.xml et mapred-site.xml de l'annexe A. |
| tp4/src/ | WordCountTP4.java, VentesMagasins.java, TransactionsFinancieres.java. |
| tp4/jars/ | Trois JAR de référence compilés pour Java 17, API Hadoop 3.5.0. |
| tp4/donnees/ | texte.txt, variantes.txt, ventes.csv et transactions.csv du TP. |
| tp4/donnees/volume/ | Jeux synthétiques volumineux, quatre fichiers par activité, résultats attendus et compteurs. |
| tp4/attendus/validation/ | Sorties exactes des petits jeux, triées par clé. |
| tp4/scripts/ | Compilation, exécution des quatre jobs et génération de données. |
| tp4/documentation/ | Dictionnaire des données et compte rendu de vérification. |
| SHA256SUMS.txt | Empreintes de tous les fichiers du pack. |

**Les ventes et transactions sont fictives, y compris dans les fichiers volumineux. Ce pack ne contient pas de données bancaires réelles.** Les programmes et leurs noms de champs correspondent au Word. Les bibliothèques Apache Hadoop et son JAR d'exemples sont à utiliser depuis l'installation Hadoop, sans nouvelle copie dans ce pack.

## 2. Installer les fichiers au bon endroit

Dans la VM Ubuntu, extraire l'archive dans un dossier temporaire avec le gestionnaire d'archives. Ouvrir un terminal **dans le dossier TP4_Ressources extrait**, contenant ce fichier, compose.tp4-yarn.yaml et tp4/.

Vérifier l'intégrité avant la copie :

```bash
sha256sum -c SHA256SUMS.txt
```

Le dossier cible ci-dessous doit être celui du projet Compose du TP2/TP3. Adapter uniquement sa valeur s'il se trouve ailleurs.

```bash
PROJET_TP4="$HOME/bigdata/tp2-hadoop"
test -f "$PROJET_TP4/compose.yaml"
test -f "$PROJET_TP4/config/core-site.xml"
test -f "$PROJET_TP4/config/hdfs-site.xml"
```

Si une vérification échoue, retrouver le vrai dossier du projet avant de poursuivre. Sauvegarder les fichiers existants si une précédente version du TP4 est déjà présente. Les commandes suivantes mettent à jour les ressources de même nom :

```bash
cp -a tp4 "$PROJET_TP4/"
cp compose.tp4-yarn.yaml "$PROJET_TP4/"
cd "$PROJET_TP4"
ls tp4/src tp4/donnees tp4/config
```

Les chemins relatifs utilisés ensuite partent de cette racine. **tp4/donnees est un dossier Ubuntu, pas HDFS.** /tmp/tp4 est dans le conteneur client. /tp4/entrees et /tp4/sorties sont dans HDFS.

## 3. Réaliser les cinq activités du Word

1. Suivre les § 2.1–2.4 pour les dossiers, les droits, la configuration et le démarrage HDFS/YARN. Les fichiers de l'annexe A sont déjà fournis ; leur saisie manuelle peut être remplacée par leur lecture et leur vérification.
2. Suivre l'activité 1 : exécuter le WordCount livré avec Hadoop. Le fichier tp4/donnees/texte.txt est prêt à charger.
3. Suivre l'activité 2 : étudier, compiler puis exécuter WordCountTP4.java ; comparer au programme Hadoop.
4. Suivre l'activité 3 avec ventes.csv, puis l'activité 4 avec transactions.csv.
5. Comparer les sorties triées avec tp4/attendus/validation/ et les compteurs du Word.
6. Réaliser l’activité 5 : générer le jeu du § 7.3, comparer les quatre configurations combiner/reducers avec trois répétitions, puis interpréter les compteurs et les durées.

Les blocs de création des données du Word peuvent être conservés : ils réécrivent les mêmes petits jeux. Les JAR fournis servent de référence pour l'enseignant ou de dépannage. Pour l'activité de développement, les étudiants doivent compiler leurs propres sources.

Aucun dossier /tp4/cas/input n'est requis. Les entrées du parcours manuel sont explicitement créées au § 2.4 du Word.

## 4. Scripts facultatifs de vérification

Ces scripts facilitent une nouvelle exécution après la réalisation manuelle. Ils ne démarrent pas le cluster et ne modifient pas ses métadonnées. Bash, Docker et les prérequis du Word sont nécessaires. L'image JDK peut être téléchargée automatiquement lors de la compilation si javac n'est pas dans le client Hadoop.

```bash
bash tp4/scripts/compiler.sh
bash tp4/scripts/executer.sh validation
```

compiler.sh compile les trois sources et copie les JAR dans le client. executer.sh charge les données, lance les quatre programmes, collecte les sorties, vérifie _SUCCESS et compare aux résultats attendus. Il s'arrête à la première erreur. Les commandes ne suppriment aucun répertoire HDFS.

Pour éviter de mélanger les essais, ce script utilise des entrées HDFS propres à l'exécution sous /tp4/entrees/pack-IDENTIFIANT et des sorties sous /tp4/sorties/IDENTIFIANT. Il crée ces dossiers avant utilisation. Les journaux et résultats locaux sont placés respectivement dans tp4/journaux et tp4/resultats/IDENTIFIANT. Le dernier message donne le chemin exact. Le test de ponctuation du § 4.6 reste une manipulation séparée.

## 5. Jeux volumineux prêts à utiliser

| Jeu | Lignes | Fichiers | Résultat attendu |
| --- | ---: | ---: | --- |
| WordCount | 300 000 | 4 | docker=200000, hadoop=300000, mapreduce=100000, yarn=200000 |
| Ventes | 1 100 000 | 4 | 900000 lignes retenues ; 100000 annulées ; 100000 invalides |
| Transactions | 1 200 000 | 4 | 1000000 retenues ; 100000 rejetées ; 100000 invalides |

Les jeux répliquent 100000 fois les situations du TP. Chaque vente et transaction reçoit un identifiant distinct. Les clés d'agrégation et les dates sont conservées. Les sommes et décomptes attendus sont donc multipliés par 100000. Les quatre fichiers séparés permettent plusieurs splits même si chacun est inférieur à la taille d'un bloc HDFS.

```bash
bash tp4/scripts/executer.sh volume
```

Consulter tp4/donnees/volume/description.json pour les tailles exactes et les compteurs. Les sorties de référence sont dans tp4/donnees/volume/attendus/. Pour comparer validation et volume, relever durée, nombre de mappers, octets de shuffle et effets du combiner. La distribution entre NodeManagers dépend de YARN ; quatre fichiers ne garantissent pas quatre machines distinctes.

Ces données très répétitives conviennent à la vérification fonctionnelle et à une première observation de la montée en volume. Elles ne représentent pas la diversité, la saisonnalité ou le déséquilibre d'un vrai réseau commercial ou bancaire. Elles ne constituent pas un benchmark de production.

## 6. Générer un autre volume

Python 3 est requis uniquement pour cette option. Aucun paquet Python supplémentaire n'est nécessaire.

```bash
python3 tp4/scripts/generer_volume.py --cycles 1000000 --parties 8 \
  --sortie tp4/donnees/volume_1million
```

Ce réglage produit 11 millions de ventes, 12 millions de transactions et 3 millions de lignes de texte. Prévoir environ 1,4 Go sur le disque Ubuntu, puis l'espace HDFS supplémentaire lié à la réplication. Le générateur refuse d'écrire dans un dossier déjà existant.

Pour exploiter ce nouveau volume, charger chacun de ses trois sous-dossiers dans un nouveau répertoire HDFS, puis reprendre les commandes hadoop jar du Word en adaptant les chemins d'entrée et de sortie. Ne mélanger ni description.json ni attendus/ avec les fichiers d'entrée. Le script executer.sh volume reste volontairement associé au jeu fourni dans tp4/donnees/volume.

## 7. Vérifications et limites

Les trois sources sont celles incluses dans le Word. La version précédente avait été testée sur les petits jeux et les jeux volumineux. La présente révision modifie le Driver des ventes pour accepter les options -D. Les quatre combinaisons (1/2 reducers, combiner true/false) ont été réexécutées sur le petit jeu avec Hadoop 3.5.0 en mode local ; les sorties sont identiques aux résultats attendus. Compilation source/cible 17 avec le compilateur Java 21, exécution locale Java 21 ; le démarrage avec l’image Java 17 reste à vérifier sur la VM. Voir tp4/documentation/VERIFICATIONS.txt.

Les scripts Bash ont été contrôlés syntaxiquement. Le cluster Docker/YARN de votre VM n'a pas été exécuté depuis cet environnement ; sa validation suit les contrôles du Word (trois DataNodes vivants et deux NodeManagers RUNNING). Les configurations supposent les noms de services, le réseau et les volumes persistants du TP2/TP3.

## 8. Changements de cette révision

- Conserver obligatoirement les trois DataNodes. Le complément ne remplace pas compose.yaml du TP2.
- Depuis la racine du projet, valider puis démarrer avec les commandes suivantes :

```bash
docker compose -f compose.yaml -f compose.tp4-yarn.yaml --profile extension config --quiet
docker compose -f compose.yaml -f compose.tp4-yarn.yaml --profile extension up -d
```

- L’extension facultative JobHistory Server utilise le profil history. Créer d’abord /mr-history/tmp et /mr-history/done dans HDFS conformément au § 2.4, puis appliquer l’annexe C :

```bash
docker compose -f compose.yaml -f compose.tp4-yarn.yaml --profile extension --profile history config --quiet
docker compose -f compose.yaml -f compose.tp4-yarn.yaml --profile extension --profile history up -d
```

L’interface est http://localhost:19888 dans le navigateur de la VM. Les fichiers XML doivent être ceux du pack actuel. Après modification d’un XML d’un service déjà actif, le redémarrer.

- Le Driver VentesMagasins accepte -Dmapreduce.job.reduces=1 ou 2 et -Dtp4.combiner=true ou false, avant les deux chemins. Recompiler les sources actualisées ou utiliser le nouveau ventes.jar.
- Le script executer.sh lance les quatre programmes avec leur configuration par défaut. Le protocole de comparaison de l’activité 5 est donné intégralement dans le Word.
- Les données de tp4/donnees/volume/ventes ont le même contrat et les mêmes résultats agrégés que le jeu généré au § 7.3. Leurs noms de fichiers diffèrent ; suivre le Word pour créer le dossier performance attendu.
- DataNodes et NodeManagers ont des identités distinctes. Tous les conteneurs partagent une seule VM : les mesures concernent une distribution logique et ne prouvent pas une localité physique ni une accélération multi-machine.
