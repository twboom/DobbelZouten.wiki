Ion-Strings zijn de manier om zelf Ion-objecten te bouwen op de website.
Ze bieden de mogelijkheid om in één regel een ion te definiëren.

Voorbeeld van een Ion-String: `c;o3:2-` (voor CO<sub>3</sub><sup>2-</sup>).

## Opbouw van een Ion-String
De Ion-String is uit twee delen opgebouwd, het elementen gedeelte en het deel met de ladingen.
Het begint altijd met het elementen gedeelte. Het geheel is niet hoofdlettergevoelig.

### Elementen gedeelte
Dit is het gedeelte waar de losse elementen gedefinieerd worden. Er zit geen bovenlimiet aan de hoeveelheid hiervan.
Eerst dienen de letters getypt te worden (bijv. `o`) gevolgd door hoeveelheid van dit element (bijv. `o3`).
De elementen worden gescheiden van elkaar door een puntkomma (`;`).
Hierdoor kunnen dus meerdere elementen toegevoegd worden (bijv. `c;o3`, voor CO<sub>3</sub>)

Het is hierdoor mogelijk om meerdere elementen met een hoeveelheid te hebben, met het voorbeeld `c2;o3` voor C<sub>2</sub>O<sub>3</sub>.

Het is mogelijk om een `1` te schrijven bij een enkel element, deze wordt genegeerd.
Daardoor blijft `c1;o3` weergegeven (en opgeslagen) worden als CO<sub>3</sub>.
### Ladings gedeelte
Na het elementen gedeelte moet de lading gedefinieerd worden.
Dit gebeurt achter de dubbele punt (`:`), waarachter de gehele lading getypt kan worden, bijvoorbeeld `2-`.
Een voorbeeld van een gehele Ion-String: `c;o3:2-` (voor CO<sub>3</sub><sup>2-</sup>).