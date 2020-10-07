I nostri file sono leggermente corretti rispetto al sistema di riferimento usato negli OpenData del Comune di Venezia.
La proiezione avrebbe i seguenti parametri:

`+proj=tmerc +lat_0=0 +lon_0=15 +k=0.9996 +x_0=2520000 +y_0=0 +ellps=intl +towgs84=-130.5633,-29.2694,-6.12,-1.05572,-2.6951,-2.28808,-16.9352 +units=m +no_defs`

Oppure formattati in wkt:

`PROJCS["unnamed",GEOGCS["International 1909 (Hayford)",DATUM["unknown",SPHEROID["intl",6378388,297],TOWGS84[-130.5633,-29.2694,-6.12,-1.05572,-2.6951,-2.28808,-16.9352]],PRIMEM["Greenwich",0],UNIT["degree",0.0174532925199433]],PROJECTION["Transverse_Mercator"],PARAMETER["latitude_of_origin",0],PARAMETER["central_meridian",15],PARAMETER["scale_factor",0.9996],PARAMETER["false_easting",2520000],PARAMETER["false_northing",0],UNIT["Meter",1]]`

Per ora trasformiamo il sistema da QGIS (non da codice) per essere sicuri. 

Da QGIS vai su `Setting --> Custom CRS `

<img src="https://github.com/freerafiki/Venessia4Working/blob/master/imgwiki/custom_crs.png" alt="custom_crs" width="30%" margin: auto/>

Una volta definito il tuo custom crs, lo scegli dalle proprieta' del progetto

<img src="https://github.com/freerafiki/Venessia4Working/blob/master/imgwiki/proj_prop.png" alt="proj_prop" width="30%" margin: auto/>

Una volta finito, esportare/salvare il layer (non il progetto), cliccando con il tasto destro sul layer e scegliendo `Save As` o `Export-->Save Features As` e scegliendo dentro `ESRI Shapefile`

**!IMPORTANT:** l'export a volte non mette automaticamente il CRS, quindi bisogna manualmente settare il CRS appena creato (Altrimenti lo esporta nell'altro e impazzisci)

<img src="https://github.com/freerafiki/Venessia4Working/blob/master/imgwiki/save_as.png" alt="export" width="30%" margin: auto/>

Finito!
