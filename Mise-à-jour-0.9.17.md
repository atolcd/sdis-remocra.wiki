**1. Mise à jour de la base**

Appliquer les patches _68 à 79_ en suivant la procédure générale : [[Mise à jour de la base|Mises-à-jour#mise-à-jour-de-la-base]].

***

**2. Mise à jour applicative**

Suivre la procédure générale : [[Mise à jour applicative|Mises-à-jour#mise-à-jour-applicative]].

***

**3. Mise à jour Plugins PDI GisFileShpInput et GisFileShpOutput**
```
ssh root@remocra.sdisxx.fr
rm -rf /home/postgres/pdi/plugins/steps/GisFileShpInput
rm -rf /home/postgres/pdi/plugins/steps/GisFileShpOutput
```

Déposer les fichiers :
```
/home/postgres/pdi/plugins/steps/GisFileShpInput/GisFileShpInput.jar
/home/postgres/pdi/plugins/steps/GisFileShpInput/GisFileShpInput.png
/home/postgres/pdi/plugins/steps/GisFileShpInput/lib/jts-1.13.jar
/home/postgres/pdi/plugins/steps/GisFileShpInput/plugin.xml
/home/postgres/pdi/plugins/steps/GisFileShpOutput/GisFileShpOutput.jar
/home/postgres/pdi/plugins/steps/GisFileShpOutput/GisFileShpOutput.png
/home/postgres/pdi/plugins/steps/GisFileShpOutput/lib/jts-1.13.jar
/home/postgres/pdi/plugins/steps/GisFileShpOutput/plugin.xml
```
```
ssh root@remocra.sdisxx.fr
/home/postgres/pdi_permissions.sh
```

