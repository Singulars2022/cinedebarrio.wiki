# TMDB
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
