## Map
Ik heb als map gekozen leaflet omdat het makkelijk te gebruiken is. Ik wil op dit map alle landen laten zien waar de race wordt gehouden en wie daar gewonnen. 

Met de coords longlat heb ik alle markers kunnen toevoegen aan de map. Daarnaast ook een popup met de naam en winnaar van de race per circuit.

```
const coords = [
  {
    name: 'Bahrain International Circuit',
    longlat: [33.763489, -118.193649],
    winner: 'Charles Leclerc',
  },
  {
    name: 'Jeddah Corniche Circuit',
    longlat: [21.61264, 39.10806],
    winner: 'Max Verstappen',
  },
  {
    name: 'Albert Park Street Circuit',
    longlat: [-37.84452, 144.94651],
    winner: 'Charles Leclerc',
  },
  {
    name: 'Autodromo Enzo e Dino Ferrari',
    longlat: [44.34425020604998, 11.719518298678329],
    winner: 'Max Verstappen',
  },

```

Met de volgende code heb ik dit toegevoegd aan de main.js
```
var map = L.map('map').setView([51.505, -0.09], 3);

L.tileLayer(
  'https://api.mapbox.com/styles/v1/maarwaarom/clb2etvk200d115oktiskpzer/tiles/256/{z}/{x}/{y}@2x?access_token=pk.eyJ1IjoibWFhcndhYXJvbSIsImEiOiJjbGF0aWw2aHMwMWJwM3FsNGcyZDJ1NnY0In0.yVsF9VnckgXKerO30_gogA',
  {
    maxZoom: 19,
    attribution:
      '&copy; <a href="http://www.openstreetmap.org/copyright">Mapbox</a>',
  }
).addTo(map);

//ICON
var myIcon = L.icon({
  iconUrl: '../images/flag2.png',
  iconSize: [40, 40],
  iconAnchor: [5, 40],
  popupAnchor: [15, -33],
});

//WINNAAR GP
co.coords.forEach(({ name, longlat, winner }) => {
  L.marker(longlat, { icon: myIcon })
    .addTo(map)
    .bindPopup(`<h2>${name}</h2> <p>Winner of the GP: <b>${winner}</b></p>`);
});
```

![leaflet](https://github.com/Nowyme/tech-track-22-23/blob/main/images/wiki%20img/leaflet.png)

## Mapbox
Voor basemap heb ik voor mapbox gekozen. Mapbox is gratis en je kan veel dingen veranderen zo heb ik de kleuren van de landen veranderd naar lichtrood en markers toegevoegd voor circuits waar alle races worden gehouden. 

![mapbox](https://github.com/Nowyme/tech-track-22-23/blob/main/images/wiki%20img/mapbox.png)