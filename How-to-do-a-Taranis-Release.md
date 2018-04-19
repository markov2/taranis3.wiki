# Een Taranis release doen

Een kort stappenplan hoe we een release doen. Use at your own risk.

## Een volledige nieuwe release

### Stap 0: merge de huidige release branch in develop.

Haal de laatste hotfixes van de nieuwse release candidates in develop, en geeft expliciet aan dat de branches op dat punt in de tijd gelijk zijn.
```
cd taranis/
git checkout develop
git merge --no-ff release-x.y.z
```
### Stap 1: release branch maken

In zowel de repo een nieuwe release branch maken.
```
git checkout develop
git checkout -b release-x.y.z
```
### Stap 2: bump version nummer

In de repo een commit doen op spiksplinter nieuwe release branche waarin de het versie nummer wordt gebumpt in:
```
./collector.pl
./templates/about.tt
```
### Stap 3: tag maken
```
git tag -a v3.x.y-rc1
```
De commit in de comment kun je krijgen met:
```
git describe HEAD
```
### Stap 4: tarball maken

In een werkende Taranis omgeving:
```
taranis git release -v 3.x.y
```

## Een nieuwe release candidate

Cherrypick de relevante commits uit develop:
```
git cherry-pick -x <commit>
``` 
Vervolgens, zie stappen 2, 3 en 4.