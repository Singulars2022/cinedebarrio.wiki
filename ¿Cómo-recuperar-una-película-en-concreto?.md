1. Todas las películas vienen de una aPI de [TMDB](https://github.com/Singulars2022/cinedebarrio/wiki/TMDB-Origen-de-los-datos)
2. Tenemos una cuenta en TMDB, con credenciales _secretas_ de Juan Pablo (esto tiene que cambiar)
3. Poner un console.log de la petición de a la API. Guardar esa petición cuando una película funcione mal y así poder reportar el bug
4. Si queremos recuperar una película en concreto para debugarla, cambiar 

```
  const selectedMovie = Math.floor(Math.random() * json.items.length - 1);
  const selectedMovie = INDICE_ARRAY_PELI;

```