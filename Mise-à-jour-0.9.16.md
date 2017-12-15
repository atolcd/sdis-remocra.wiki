**1. Mise à jour de la base**

Appliquer les patches _65 à 67_ en suivant la procédure générale : [[Mise à jour de la base|Mises-à-jour#mise-à-jour-de-la-base]].

***

**2. Encodage UTF8 des paramètres GET**

Commit concerné : [[6486efe|https://github.com/atolcd/sdis-remocra/commit/6486efe52cad3497abe5d1e291be056fca7e3902]].
```
ssh root@remocra.sdisxx.fr
if ( cat /etc/tomcat6/server.xml | grep "<Connector" | grep "URIEncoding" > /dev/null 2> /dev/null ); then
  echo "Rien à faire"
else
  cp /etc/tomcat6/server.xml /etc/tomcat6/server.xml_save
  sed -i "s/<Connector/<Connector URIEncoding=\"utf-8\"/" /etc/tomcat6/server.xml
fi
```

***

**3. Mise à jour applicative**

Suivre la procédure générale : [[Mise à jour applicative|Mises-à-jour#mise-à-jour-applicative]].

***

**4. Mise à jour Plugin PDI OdtToPdfConverter**
```
ssh root@remocra.sdisxx.fr
rm -rf /home/postgres/pdi/plugins/steps/OpenDocumentTextToPdf
```

Déposer les fichiers :
```
/home/postgres/pdi/plugins/steps/OpenDocumentTextToPdf/lib/odfdom-java-0.8.7.jar
/home/postgres/pdi/plugins/steps/OpenDocumentTextToPdf/lib/xdocreport-2.0.1.jar
/home/postgres/pdi/plugins/steps/OpenDocumentTextToPdf/OdtToPdfConverter.jar
/home/postgres/pdi/plugins/steps/OpenDocumentTextToPdf/OdtToPdfConverter.png
/home/postgres/pdi/plugins/steps/OpenDocumentTextToPdf/plugin.xml
```
```
ssh root@remocra.sdisxx.fr
/home/postgres/pdi_permissions.sh
```