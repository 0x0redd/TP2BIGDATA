# Rapport TP — Traitement distribué des données avec Hadoop

**Module :** Architectures Big Data  
**Niveau :** Master 2 (SDIA)  
**Année universitaire :** 2026/2027  
**Étudiant :** Othmane Ferrah  
**Projet :** TP2BIGDATA  
**Dépôt :** https://github.com/0x0redd/TP2BIGDATA  

---

## Partie 1 — WordCount (MapReduce local)

### 1. Objectif

Mettre en place un job MapReduce **WordCount** exécuté en mode local sous IntelliJ IDEA avec **JDK 1.8** et **Hadoop 3.3.6**. Le programme compte le nombre d’occurrences de chaque mot dans un fichier texte.

Principe du job :

- **Mapper (`TokenizerMapper`)** : découpe chaque ligne en mots et émet `(mot, 1)`.
- **Reducer / Combiner (`IntSumReducer`)** : somme les `1` pour chaque mot et produit `(mot, total)`.

---

### 2. Environnement

| Élément | Valeur |
|--------|--------|
| IDE | IntelliJ IDEA |
| JDK | 1.8.0_202 |
| Build | Maven |
| GroupId | `hadoop.mapreduce` |
| ArtifactId | `TP2BIGDATA` |
| Version | `1.0-SNAPSHOT` |
| Hadoop | 3.3.6 |
| `HADOOP_HOME` | `C:\winutils` |
| winutils | `C:\winutils\bin\winutils.exe` |

> **Note :** Hadoop est compilé pour Java 8. L’utilisation d’un autre JDK (ex. 11) provoque des erreurs `UnsupportedClassVersionError` si les classes ne sont pas recompilées pour la même version.

**Capture d’écran — configuration JDK / projet**

<!-- Déposer la capture ici, ex. : ![JDK 1.8](screenshot/01-jdk.png) -->

![Configuration JDK](screenshot/01-jdk.png)

---

### 3. Dépendances Maven (`pom.xml`)

Les dépendances suivantes ont été ajoutées :

- `hadoop-common` 3.3.6  
- `hadoop-mapreduce-client-core` 3.3.6  
- `hadoop-hdfs` 3.3.6  
- `hadoop-mapreduce-client-common` 3.3.6  
- `hadoop-mapreduce-client-jobclient` 3.3.6  

Compilation ciblée :

```xml
<maven.compiler.source>1.8</maven.compiler.source>
<maven.compiler.target>1.8</maven.compiler.target>
```

**Capture d’écran — `pom.xml` / dépendances Maven**

![pom.xml](screenshot/02-pom.png)

---

### 4. Structure du projet

```text
TP2BIGDATA/
├── pom.xml
├── src/main/java/hadoop/mapreduce/tp02/
│   ├── TokenizerMapper.java
│   ├── IntSumReducer.java
│   └── WordCount.java
├── src/main/resources/
│   ├── log4j.properties
│   ├── input/file.txt
│   └── output/          (généré à l’exécution)
└── screenshot/
```

**Capture d’écran — arborescence du projet**

![Structure projet](screenshot/03-structure.png)

---

### 5. Implémentation

#### 5.1 `TokenizerMapper`

Classe qui étend `Mapper<Object, Text, Text, IntWritable>`.  
Pour chaque ligne d’entrée, un `StringTokenizer` découpe le texte ; chaque mot est émis avec la valeur `1`.

#### 5.2 `IntSumReducer`

Classe qui étend `Reducer<Text, IntWritable, Text, IntWritable>`.  
Pour chaque clé (mot), elle additionne toutes les valeurs et écrit le total. Des traces `value:` / `--> Sum =` sont affichées dans la console pour suivre le reduce.

#### 5.3 `WordCount` (driver)

Configure le job MapReduce :

- Mapper : `TokenizerMapper`
- Combiner / Reducer : `IntSumReducer`
- Types de sortie : `Text`, `IntWritable`
- Chemins d’entrée / sortie : arguments `args[0]` et `args[1]`

**Capture d’écran — classes Java**

![Classes WordCount](screenshot/04-classes.png)

---

### 6. Configuration obligatoire (étape 7)

1. Fichier `src/main/resources/log4j.properties` (niveau `ERROR` pour limiter le bruit console).
2. Installation de `winutils.exe` (Hadoop 3.3.6) dans `C:\winutils\bin\`.
3. Variable d’environnement `HADOOP_HOME=C:\winutils`.
4. Copie de `hadoop.dll` vers `C:\Windows\System32`.

**Capture d’écran — variables d’environnement / winutils**

![HADOOP_HOME](screenshot/05-hadoop-home.png)

---

### 7. Données d’entrée

Fichier : `src/main/resources/input/file.txt`

```text
Hello wordcount
Hello word
```

---

### 8. Exécution locale

**Configuration IntelliJ (Application) :**

| Paramètre | Valeur |
|-----------|--------|
| Main class | `hadoop.mapreduce.tp02.WordCount` |
| Program arguments | `src/main/resources/input/file.txt src/main/resources/output` |
| JRE | 1.8 |

**Capture d’écran — Run Configuration**

![Run Configuration](screenshot/06-run-config.png)

**Capture d’écran — sortie console (exécution réussie)**

![Console](screenshot/07-console.png)

Extrait observé lors de l’exécution :

```text
value: 1
value: 1
--> Sum = 2
value: 1
--> Sum = 1
...
Process finished with exit code 0
```

> Remarque : les messages SLF4J « multiple bindings » sont des avertissements non bloquants (plusieurs bindings de logging sur le classpath Hadoop).

---

### 9. Résultats

Le job crée le dossier `src/main/resources/output/` contenant notamment :

- `_SUCCESS`
- `part-r-00000` — fichier de sortie du reducer

**Résultat attendu / obtenu dans `part-r-00000` :**

```text
Hello      2
word       1
wordcount  1
```

Interprétation :

| Mot | Occurrences |
|-----|-------------|
| Hello | 2 |
| word | 1 |
| wordcount | 1 |

**Capture d’écran — contenu de `part-r-00000`**

![Résultat part-r-00000](screenshot/08-output.png)

---

### 10. Difficultés rencontrées et solutions

| Problème | Cause | Solution |
|----------|-------|----------|
| `UnsupportedClassVersionError` (class 55.0 vs 52.0) | Compilation en Java 11, exécution en Java 8 | Aligner `pom.xml` et le JRE IntelliJ sur **1.8**, puis rebuild |
| `FileAlreadyExistsException` sur `output` | Hadoop refuse d’écraser un dossier de sortie existant | Supprimer `output/` avant chaque relance |
| Configuration winutils | Nécessaire sous Windows pour le FS local Hadoop | `HADOOP_HOME=C:\winutils` + `hadoop.dll` dans System32 |

---

### 11. Conclusion (Partie 1)

Le job WordCount a été développé et exécuté avec succès en **mode local**. Le cycle Mapper → Shuffle → Reducer produit correctement le comptage des mots. Cette base valide la chaîne Maven / JDK 8 / Hadoop avant le passage au **cluster Docker** (Tâche N°2).

---

## Annexes — emplacement des captures

Déposer les images dans le dossier `screenshot/` avec les noms suivants (ou adapter les liens ci-dessus) :

| Fichier | Contenu |
|---------|---------|
| `01-jdk.png` | SDK / JDK 1.8 dans IntelliJ |
| `02-pom.png` | Dépendances Maven |
| `03-structure.png` | Arborescence du projet |
| `04-classes.png` | Code Mapper / Reducer / WordCount |
| `05-hadoop-home.png` | `HADOOP_HOME` / winutils |
| `06-run-config.png` | Configuration d’exécution |
| `07-console.png` | Console (exit code 0) |
| `08-output.png` | Fichier `part-r-00000` |

Tu as déjà une capture de console : `screenshot/image.png` — tu peux la renommer en `07-console.png` ou mettre à jour le lien dans la section 8.
