# TP sur les marathons


```python
import pandas as pd
```

## les données

On va étudier un jeu de données trouvés sur Internet  
des données des marathons dans différents pays

mettez le fichier `marathon.txt` dans votre répertoire data


```python
# regardons les 5 premières lignes des deux fichier de données
# notez l'utilisation de with/as

with open('data/marathon.txt') as f:
    for _ in range(10):
        print(f.readline(), end='') # on remplace le '\n' par rien
```

vous remarquez que le fichiers ont l'extension `.txt` mais qu'ils contiennent des valeurs séparées par quelque chose  
et peuvent donc être considérés comme des `csv`

## chargement des données

Chargez les deux fichiers avec `read_csv` de `pandas`  
naturellement vous n'allez pas pouvoir utiliser les valeurs par défaut de tous les paramètres...


```python
# les noms des colonnes sont:
names = ["city", "year", "duration", "seconds"]
```


```python
# votre code
df= pd.read_csv("data/marathon.txt", sep="\t", header=None, names=names, engine='python')
print(df.head())
```

## sauvegarde dans un fichier csv

dans l'autre sens, quand on a produit une dataframe et qu'on veut sauver le résultat dans un fichier texte  
sauvez le fichier des marathon dans différentes villes en `csv`


```python
# votre code
df.to_csv("data/marathon.csv", index=False)
```

vérifiez que le fichier a bien été créé et contient de bonnes valeurs


```python
# votre code
```

# des analyses des données des marathons dans différentes villes

### les éditions de 1971


```python
print(df.columns)
```


```python
# à vous de calculer les éditions de 1971
df_1971 = df[df["year"]==1971]
print(df_1971)
```


```python
# ceci doit retourner True
df_1971.shape == (3, 4) and df_1971.seconds.max() == 8574
```

### l'édition de 1981 à Londres


```python
# à vous
df_london_1981 = df[(df["city"]=="LONDON") & (df["year"] == 1981)]
print(df_london_1981)
```


```python
# ceci doit retourner True

df_london_1981.shape == (1, 4) and df_london_1981.iloc[0].seconds == 7908
```

### les villes

listez les villes qui apparaissent au moins une fois


```python
# votre code
villes_uniques = df["city"].unique()
print(villes_uniques)
```

construisez l'ensemble (un `set` `Python`) des villes


```python
# votre code
ensemble_villes = set(df["city"])
print(ensemble_villes)
```

### des extraits

attention ici dans les consignes, les numéros de ligne **commencent à 1**

donner les entrées correspondant aux lignes 10 à 12 inclusivement


```python
# à vous
df_10_to_12 = df.iloc[9:12]
```


```python
# ceci doit retourner True

df_10_to_12.shape == (3, 4) and df_10_to_12.iloc[0].year == 2002 and df_10_to_12.iloc[-1].year == 2000
```

donnez la Series correspondant aux événements à Paris après 2000 (inclus), 
dans laquelle on n'a gardé que l'année


```python
# à vous
s1_paris_2000 = df[(df["city"] == "PARIS") & (df["year"] >= 2000)]["year"]
print(s1_paris_2000)
```


```python
# ceci doit retourner True

isinstance(s1_paris_2000, pd.Series) and len(s1_paris_2000) == 12 and s1_paris_2000.iloc[-1] == 2000
```

donnez la DataFrame correspondant aux événements à Paris après 2000, 
dans laquelle on n'a gardé que les deux colonnes `year` et `seconds`


```python
# à vous
df_paris_2000_ys = df[(df["city"] == "PARIS") & (df["year"] >= 2000)][["year","seconds"]]
```


```python
# ceci doit retourner True

(isinstance(df_paris_2000_ys, pd.DataFrame)
 and df_paris_2000_ys.shape == (12, 2) 
 and df_paris_2000_ys.iloc[-2].seconds == 7780)
```

## aggrégats

calculez la moyenne de la colonne `seconds` ?


```python
# votre code
seconds_average = df["seconds"].mean()
```


```python
# pour vérifier

import math
math.isclose(seconds_average, 7933.660167130919)
```

### combien de marathons par an

si maintenant je veux produire une série qui compte par année combien il y a eu de marathons

il y a plein de façons de faire, si vous en voyez plusieurs n'hésitez pas...


```python
# à vous
count_by_year  = df.groupby("year").size()
print(count_by_year)
```


```python
# pour vérifier

(isinstance(count_by_year, pd.Series)
 and len(count_by_year) == 65
 and count_by_year.loc[1947] == 1
 and count_by_year.loc[2007] == 9
 and count_by_year.loc[2011] == 5)
```

### combien y-a-t-il eu de marathon par ville ?


```python
# votre code
count_by_city = df.groupby("city").size()
print(count_by_city)
```

quelles est la moyenne des durées des marathons par ville


```python
# votre code
moyennes_par_ville = df.groupby("city")["seconds"].mean()
print(moyennes_par_ville)
```

affichez la moyenne des durées des marathons par ville triée en ordre croissant


```python
# votre code
moyennes_par_ville_sorted = moyennes_par_ville.sort_values()
print(moyennes_par_ville_sorted)
```

## les durées

dans cette partie, notre but est de vérifier que la colonne `seconds` contient bien le nombre de secondes correspondant à la colonne `duration`

pour cela on va commencer par convertir la colonne `duration` en quelque chose d'un peu plus utilisable

`numpy` expose deux types particulièrement bien adaptés à la gestion du temps

* `datetime64` pour modéliser un instant particulier
* `timedelta64` pour modéliser une durée entre deux instants

voir plus de détails si nécessaire ici: <https://numpy.org/doc/stable/reference/arrays.datetime.html>

pour convertir la colonne en `datetime64` on va utiliser `pd.to_timedelta()`

voyez la documentation de cette fonction, et modifiez la dataframe `df` pour que la colonne `duration` soit maintenant du type `timedelta64`


```python
# à vous
df['duration'] = pd.to_timedelta(df['duration'])
```


```python
# pour vérifier - doit retourner True

df.duration.dtype == 'timedelta64[ns]'
```

### duration == seconds ?

à présent qu'on a converti `duration` dans le bon type, on peut utiliser toutes les fonctions disponibles sur ce type.  
en pratique ça se fait en deux temps

* sur l'objet `Series` on applique l'attribut `dt` pour, en quelque sorte, se projeter dans l'espace des 'date-time'  
  c'est exactement comme on l'a vu déjà avec le `.str` lorsqu'on a eu besoin d'appliquer des méthodes comme `.lower()` ou `replace()` sur les chaines et non pas sur la série  
  plus de détails ici <https://pandas.pydata.org/docs/reference/api/pandas.Series.dt.html>

* de là on peut appeler toutes les méthodes disponibles sur les objets `timedelta` - on pourra en particulier s'intéresser à `total_seconds`

- notez aussi l'existance de `df['duration'].dt.components`

vérifiez que la colonne `seconds` correspond bien à `duration`


```python
# votre code
correspondance = (df['seconds'] == df['duration'].dt.total_seconds()).all()
print(correspondance)
```

### colonnes `hour` `minute` et `second`

rajoutez les colonnes `hour` `minute` et `second` de type entier à votre dataframe

deux approches:
- "à la main": on fait les calculs nous-mêmes à partir de la colonne `'seconds'`
- on utilise l'accesseur `dt` de la colonne `'duration'`


```python
# des indices
import numpy as np

# une durée de 1h, 1m, 1s
one_hour = np.timedelta64(1, 'h')
one_minute = np.timedelta64(1, 'm')
one_second = np.timedelta64(1, 's')

# une durée de 2 hours 25 minutes 30 seconds
random_duration = 2*one_hour + 25*one_minute + 30*one_second

print(random_duration)

quotient, reste = random_duration // one_hour, random_duration % one_hour

quotient, reste
```

maintenant qu'on sait faire tout ça, on peut calculer les colonnes `hour`, `minute` et `second`


```python
# à vous
df['hour'] = (df['duration'] // one_hour).astype(int)
df['minute'] = ((df['duration'] % one_hour) // one_minute).astype(int)
df['second'] = ((df['duration'] % one_minute) // one_second).astype(int)

df[['duration', 'hour', 'minute', 'second']].head()
```


```python
# pour vérifier, vous décommentez tout ceci et ça doit afficher True
(    np.all(df.loc[0, ['hour', 'minute', 'second']] == [2, 6, 29])
 and df.hour.dtype == int
 and df.minute.dtype == int 
 and df.second.dtype == int)
```

supprimer les colonnes 'hour', 'minute', 'second' que vous avez ajoutées:


```python
print(df.columns)
```


```python
# votre code
df.drop(columns=['hour', 'minute', 'second'], inplace=True)
print(df)
```

#### version paresseuse avec `dt.components`

il se trouve qu'on peut faire le même travail sans s'embêter autant, une fois qu'on découvre que [l'accesseur `.dt` possède un attribut qui donne accès à ce genre de détails ](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.components.html)


```python
# calculez les colonnes en utilisant .dt.components
composants = df['duration'].dt.components

df['hour'] = composants['hours']
df['minute'] = composants['minutes']
df['second'] = composants['seconds']

df[['duration', 'hour', 'minute', 'second']].head()
```


```python
# pour vérifier: même consigne
(    np.all(df.loc[0, ['hour', 'minute', 'second']] == [2, 6, 29])
 and df.hour.dtype == int
 and df.minute.dtype == int 
 and df.second.dtype == int)
```
