## Mise à jour applicative spécifiques

* [[Version 0.9.19|Mise-à-jour-0.9.19]]
* [[Version 0.9.18|Mise-à-jour-0.9.18]]
* [[Version 0.9.17|Mise-à-jour-0.9.17]]
* [[Version 0.9.16|Mise-à-jour-0.9.16]]

***

## Mise à jour applicative

Depuis un Linux (dans les autres cas de figure, réaliser l'équivalent), utiliser le script [packaging/update-servers/upd.sh](https://github.com/atolcd/sdis-remocra/blob/master/packaging/update-servers/upd.sh). Exemple :
```
~/projets/sdis-remocra/packaging/update-servers/upd.sh remocra.sdisxx.fr 22 /chemin/vers/remocra.war
```

## Mise à jour de la base

Après avoir déposé le fichier /home/postgres/remocra_db/patches/065/065.sql dans l'exemple :
```
ssh root@remocra.sdisxx.fr
su postgres -c "cd /home/postgres/remocra_db/patches && rm patch*.log && psql remocra -f 065/065.sql >> patch.log 2>> patch.log"
```

## Mise à jour du référentiel PDI

Après avoir déposé le fichier `/home/postgres/pdi_db/000_remocra_pdi_all.sql` :
```
ssh root@remocra.sdisxx.fr
su postgres -c "/home/postgres/pdi_db/reset_pdi_db.sh"
```

## Création des couches dans GeoServer

Exécuter le script geoserver_data.sh (rejouable) :
```
ssh root@remocra.sdisxx.fr
/home/postgres/geoserver_data.sh
```

