***
# Introducción
***

A continuación se procederá a explicar los algoritmos utilizados en este proyecto, primero considerar que los principales objetivos de este mismo, es hacer un reproductor de música, con las funcionalidades básicas de adelantar ,atrasar una canción, ponerle pausa y pararla, segundo se busca ser capaz de procesar de manera de eficiente miles de resultados por medio de un modo de paginación, además de poder visualizar información de un archivo .csv (metadata)


***
### Manejo de archivos y clasificación por artista 
***
Para manejar los archivos primero deben de encontrarse, para esto existe la clase LocalFileGetter que tiene distintas funcionalidades relacionadas al estudio de directorios de ubicaciones, en primera instancia identifica y crea una lista de directorios relacionados a una ubicación

```
DoubleList<std::string> *LocalfileGetter::getRoutesList(bool ISDIRECTORY)
{
    std::string temp;
    DoubleList<std::string> * ReturnList=new DoubleList<std::string>;

    for(auto& p: fs::directory_iterator(Source_Route->toStdString())){
      if(p.is_directory()==ISDIRECTORY){
          temp=p.path();
          ReturnList->add(temp);
      }

    }
    return ReturnList;
}

```
además de identificar los directorios internos de una ubicación también puede retornar un directorio específico de una canción en específico por medio del siguiente método, donde crea una instancia de la clase "Song" , le asigna una dirección encontrada por medio de un string , el cual luego la clase MusicPlayer utilizará para reproducir la canción

```
Song LocalfileGetter::getSong(QString id)
{
    std::string route=getRoute(Source_Route->toStdString(),id.toStdString());
    Song song;
    song.setDirectory(QString::fromStdString(route));
    return song;
}

void MusicPlayer::addToPlayList(Song song){
    if(song.getLocalState())
    {
        playlist->removeMedia(0); //vacia la playlist, para que la cancion agregada sea la mas nueva
 
        playlist->addMedia(QUrl::fromLocalFile(song.getDirectory()));
    }


    else
    {
        playlist->addMedia(QUrl(song.getDirectory()));
    }
}


```




***
### Visualizado de resultados
***

***
### Ordenamiento de los resultados
***

***
### Reproducción de música y funcionalidades básicas
***

