# Bouwen

## Socket Chat
Tijdens het bouwen van de chat lukte het eerst niet goed om de chat werkend te krijgen. Na het lezen van voorbeelden uit de socket.io documentatie en het puzzelen met code lukte het onze chat werkend te krijgen via socket.io

## Chat & UI States

Wij hebben een chat functie gemaakt waarmee je kunt communiceren met andere mensen van vervoerregio die aan dezelfde pagina werken zoals jij. De chatroom hebben wij kunnen maken door de informatie en code van de lezing van Justus. 

``` HTML
div class="chat-popup" id="myForm">
    <section class="form-container">
        <div class="logo-container">
            <img src="./assets/vervoerregio-logo.svg" class="logo-chat" alt="Vervoerregio Amsterdam logo">
            <img class="close-icon" src="./assets/close.svg" onclick="closeForm()" alt="Sluit icoon">
        </div>      

      <section class="realtime">

        <!-- State messages -->
        <span class="loading">Berichten aan het inladen...</span>
        <span class="empty">Er zijn nog geen berichten hier, typ iets om te kijken of er iemand reageert.</span>
        <span class="offline">Er gaat iets mis met de verbinding, we proberen de connectie te herstellen...</span>

        <ul></ul>      
        <form class="chat">
          <input class="berichten" type="text" autocomplete="off" />
          <button><span>Send</span></button>
        </form>
      </section>
  </section>
  </div>
```
De HTML die wij hebben gebruikt is redelijk simpel, wat hierin vooral te zien is zijn de UI States die wij hebben gemaakt. Wij hebben een error, ideal, loading & empty state gemaakt.


Hieronder staat de javascript code die wij hebben gebruikt om de berichten te tonen. Hierin word als eerst een tijd vastgesteld van wanneer het bericht is verstuurd. Vervolgens word het bericht getoond. De tijd bij de chatberichten hebben wij kunnen maken door de tips die wij hebben gekregen tijdens de eerste sprint retrospect van de deeltaak. Toen de tijd erbij stond hebben wij dit ook weer verteld aan het groepje van Roelie, Amber en Zenit, zodat zij dit ook konden implementeren.

``` Javascript
function addMessage(message) {
  const currentTime = new Date().toLocaleTimeString('nl-NL', { hour: 'numeric', minute: 'numeric' });

  const timeElement = document.createElement('span');

  timeElement.classList.add('own-message')

  messages.appendChild(Object.assign(document.createElement('li'), { textContent: message }))
  messages.appendChild(Object.assign(timeElement, { textContent: currentTime }));
  messages.scrollTop = messages.scrollHeight
}
``` 

Hieronder staat de javascript code die is gebruikt voor de error state van de chat. Deze error state is alleen te zien als bijvoorbeeld je internet weg valt maar je bezig was in de chat.

``` Javascript
ioServer.io.on('error', (error) => {
  loadingState.style.display = 'none'
  emptyState.style.display = 'none'
  errorState.style.display = 'inline'
})
```

## Progressie Diagram

Deze code regelt een progressbar op basis van het aantal voltooide succescriteria uit de WCAG ten opzichte van het totaal aantal succescriteria uit de lijst van de WCAG richtlijnen. De variabele "totalItems" is 75 en de variabele "progressItems" worden uit de Rest API opgehaald https://api.vervoerregio-amsterdam.fdnd.nl/docs De code past de progressbar aan door in de css een element aan te passen.

```html
                        <div class="progress-circle">
                            <svg class="progress-svg">
                                <circle class="progress-path" cx="50%" cy="50%" r="40"></circle>
                                <circle class="progress-fill" cx="50%" cy="50%" r="40"></circle>
                            </svg>
                            <div class="progress-text">
                                <span id="progressNumber" class="progress-value">
                                    <%= progress %>
                                </span><span class="progress-total">/75</span>
                            </div>
                            <img class="completion-image" src="https://i.imgur.com/kTG7L06.png" alt="Checkmark">
                        </div>
```

```js
const totalItems = 75; 
const progressItems = document.getElementById("progressNumber").textContent; 
const progressBar = document.querySelector('.progress-fill');
const circumference = 251.2; 
const offset = circumference - (progressItems / totalItems) * circumference;
progressBar.style.strokeDashoffset = offset;
```

Als de "progressItems" oplopen zal de kleur aanpassen als "progressItems" een vast gezet aantal paseert. De kleur begint bij rood, vervolgens oranje, daarna geel en als laatste groen. 
```js
if (progressItems >= 0 && progressItems <= 20) {
  progressBar.style.stroke = '#FF0000';
} else if (progressItems >= 21 && progressItems <= 40) {
  progressBar.style.stroke = '#FF8000';
} else if (progressItems >= 41 && progressItems <= 60) {
  progressBar.style.stroke = '#FFFF00';
} else if (progressItems >= 61 && progressItems <= 75) {
  progressBar.style.stroke = '#00FF00';
}
```

Als de progressbar volledigt complete is zal de waarde ontzichtbaar gemaakt worden en wordt er een afbeelding van een checkmark laten zien.
```js
if (progressItems === totalItems) {
  const completionImage = document.querySelector('.completion-image');
  completionImage.style.display = 'block'; // Show the completion image

  const progressValue = document.querySelector('.progress-value');
  progressValue.style.display = 'none'; // Hide the progress value

  const progressTotal = document.querySelector('.progress-total');
  progressTotal.style.display = 'none'; // Hide the progress total
}
```