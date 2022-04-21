## Explicación de la api
Es una api que nos permite varias formas de hacer peticiones para obtener películas.
Nos permite también crear listas donde contener las películas que nos interesan.

**API KEY PARA TMDB:**  42f1941bec5c4006006323f020c28fa5

## Forma de proceder
Hemos creado una lista que contiene películas clásicas del cine español, de esta manera haciendo una petición a la lista podemos obtener las películas que necesitamos.
[Lista de películas de cinedebarrio](https://www.themoviedb.org/list/8199288?language=es)

## Como hacer una petición
**El id de nuestra lista es:** 8199288
```` Javascript
let url = 'https://api.themoviedb.org/3/list/8199288?api_key=42f1941bec5c4006006323f020c28fa5&language=es-ES';
async function getDataMovies(){
    const results = await fetch(`${url}`);
    let json = await results.json();
    console.log(json); 
}
getDataMovies();
````
## Obtener imágenes y videos
Enlace a TMDB para obtener mas datos para una sola pelicula.
Esto nos sirve para obtener imágenes y videos
En imágenes puede haber:
 - Frames de la pelicula
 - Poster de la pelicula
 - Logos de la pelicula

Los videos son mas extraños porque están deconstruidos:
**Importante**
 - Site -> YouTube/Vimeo.
 - Key -> Key del video que intentamos cargar.

_Hay que construir estas url con la información que nos dan._
```` Javascript
async getFilmData(){      
      let results = await fetch(`https://api.themoviedb.org/3/movie/${this.actualMovie.id}api_key=42f1941bec5c4006006323f020c28fa5&append_to_response=images,videos&language=es-ES`);
      let json = await results.json();
      this.actualMovie = json;
}
````
