***
# Introducción
***

A continuación se procederá a explicar los algoritmos utilizados en este proyecto, primero considerar que los principales objetivos de este mismo, es hacer un reproductor de música, con las funcionalidades básicas de adelantar ,atrasar una canción, ponerle pausa y pararla, segundo se busca ser capaz de procesar de manera de eficiente miles de resultados por medio de un modo de paginación, además de poder visualizar información de un archivo .csv (metadata)


***
### Manejo de archivos y clasificación por artista 
***
Para manejar los archivos primero deben de encontrarse, para esto existe la clase LocalFileGetter que tiene distintas funcionalidades relacionadas al estudio de directorios de ubicaciones, en primera instancia identifica y crea una lista de directorios relacionados a una ubicación, dependiendo del boleano introducido va a buscar por archivos que contengan la extensión .mp3 o únicamente por carpetas.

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
además de identificar los directorios internos de una ubicación también puede retornar un directorio específico de una canción en específico por medio del siguiente método, donde crea una instancia de la clase "Song"* , le asigna una dirección encontrada por medio de un string , el cual luego la clase MusicPlayer utilizará para reproducir la canción  (* la clase Song sirve simplemente para almacenar información)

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

Para organizar las música por artista se decidió utilizar directamente un copiado de archivos y creación de carpetas, esto con el fin de facilitar mucho más la tarea de generación de los directorios. Como el  código de re ordenamiento es extenso se procederá a explicar de manera simplificada su comportamiento:

Primero se explora linea por linea y se ordena el .csv, con respecto al artista, cuando está de esta manera, crea una carpeta con el nombre, busca de manera continua las canciones que son del mismo artista, procede a  agregarle los ceros restantes (cada archivo es de 6 digitos), llama a la función del filegetter "getSong" y obtiene la canción para posteriormente agregarla.



***
### Visualizado de resultados y  Ordenamiento 
***
Ya explicado anteriormente la manera en la que se obtienen los directorios dentro de una carpeta y también sus archivos .mp3 toca entender cómo es que estos resultados se agregan al viewlist de la interfaz,  para esto, primero se llama al método sort que se explicará más adelante, con el objetivo que la lista de resultados que se va a visualizar se presente de manera ordenada, posteriormente se recorre la lista introducida (que consiste en un conjunto directorios de archivos o carpetas) separando cada una de sus partes, para almacenar la dirección que representa, el nombre real, el cual se le eliminan los ceros a la izquierda y se elimina el .mp3 para representarlo visualmente, además se almacena cual era su nombre antes de la transformación para que el programa no tenga dificultades con referenciar el nombre.
Luego se lee el csv por medio del método "getNextLineWithIn" que retorna la linea correspondiente a la canción del csv que contiene toda la información necesaria, se extrae el campo que contiene la información correspondiente al artista y el género, por último se agregan estos al componente de texto visible.


```
void Widget::insertListToListView( DoubleList<std::string> lista,QString listView){

    sort(&listilla);
    this->csv->startReading();
    for (int i=0; i< lista.getLen();i++ ){

        QString dir_info= QString::fromStdString(lista.get(i)->data());
        QString dir_nombre= calculateRealName(dir_info);
        QString dir_rName= dir_nombre;

        //Quita los ceros del nombre de la cancion
        if(listView==SongsID){
             while(dir_nombre.left(1)=="0"){
                dir_nombre=dir_nombre.right(dir_nombre.length()-1);
             }
             DoubleList<std::string>*informacion =this->csv->getNextLineWithIn(dir_nombre.toStdString(),0);

             if(informacion->getLen()>25){
                 s::string *artista= informacion->get(25);
                 s::string *genero= informacion->get(40);
                 QString resultado = dir_nombre .append(QString::fromStdString(*artista));
                 resultado.append(QString::fromStdString(*genero));
                 dir_nombre=resultado;
             }
       }
        addThingTo(listView,dir_info,dir_nombre,dir_rName);
    }
}

```

El método "sort" utilizado corresponde al algoritmo de insertion sort, consiste en comparar en primera instancia dos componentes y reordenarlos en caso de que uno sea mayor que otro para luego volver a realizar esta comparación con todos los elementos restantes hasta el inicio de la disposición.

```
void swap(DoubleList<T> *List,int position1, int position2){
    if(List ==NULL || position1<0 || position1>=List->getLen()  || position2<0 || position2>= List->getLen())return;
    T  temp=*List->get(position1);
    List->set(position1,*List->get(position2));
    List->set(position2,temp);
}

void sort(DoubleList<T> *List){
    if(List==NULL)return;
    if(List->getLen()<=1)return;
    int j;
    for(int i=1;i<List->getLen();i++){
        j=i;
        while(j>0 && *List->get(j)<* List->get(j-1)){
            swap(List,j,j-1);
            j--;
        }
    }

}

```



***
### Reproducción de música y funcionalidades básicas
***

Para la reproducción de música se utilizó QMediaPlayer, ya que era una de las más sencillas  de utilizar, además de que era una librería propia de QT, antes se observó que para tocar una canción se debe de agregar al playlist, un método asociado captura la pulsación del botón play, este a su vez por medio de un  análisis sencillo decide si llamar o no a "updateScenario" que se encarga, de calcular el uso de memoria, de mover la barra de tiempo y de asociarla a una posición temporal de la canción