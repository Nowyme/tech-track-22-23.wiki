## Eerste optie
mijn eerste manier van fetchen van gewoon de data uithalen van een externe server. Alleen omdat het niet je beperkt request kan vragen heb ik dit op een andere manier gedaan. 

Hieronder zie je de keys en hoe je data kan halen uit een externe bron. Voordeel van dit is dat het altijd update. 
```
const options = {
	method: 'GET',
	headers: {
		'X-RapidAPI-Key': '4a7a27e753mshe8c1eed5f04fb1dp1b9763jsna989b692',
		'X-RapidAPI-Host': 'api-formula-1.p.rapidapi.com'
	}
};

fetch('https://api-formula-1.p.rapidapi.com/seasons', options)
	.then(response => response.json())
	.then(response => console.log(response))
	.catch(err => console.error(err));

```

## Mijn manier
Mijn tweede manier was om de data uit die fetch op te slaan in een lokale json bestand. Hierdoor heb je geen problemen met de request beperkingen. 

```
fetch('../data/f1rankings.json')
  .then((response) => response.json())
  .then((data) => {
    const rakingArray = data.response;
    console.log(rakingArray);

    //forEach ranking
    rakingArray.forEach((element) => {
      const driverPostition = element.position;
      const driverName = element.driver.name;
      const driverImg = element.driver.image;
      const driverPoints = element.points;

      //HTML markup
      const markup = `<li>
      <h2>${driverPostition}</h2>
    	<img src="${driverImg}" alt="${driverName}">
      <h3>${driverName}</h3>
    	<p>${driverPoints}</p>
      </li>`;

      document.querySelector('.listD').insertAdjacentHTML('beforeend', markup);
    });
```