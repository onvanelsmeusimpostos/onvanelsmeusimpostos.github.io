# On van els meus impostos?

Calculadora web que estima quina part dels impostos que una persona paga a Catalunya se'n va a l'Estat i no torna, a partir de la balança fiscal de Catalunya.

La persona hi introdueix el sou brut, l'habitatge i les despeses principals. La calculadora estima els impostos d'un any (IRPF, Seguretat Social, IVA, impostos de l'energia i el combustible, assegurances, IBI i taxes), els reparteix entre Estat, Generalitat i ajuntament segons qui n'és el titular per llei, i aplica a la part de l'Estat el dèficit fiscal calculat per la Generalitat.

## Metodologia

- **Dèficit fiscal:** balança fiscal de Catalunya amb el sector públic central, any 2022, mètode del flux monetari (Departament d'Economia i Finances). Catalunya va aportar 77.742 M€ i en va rebre 56.650 M€: un dèficit de 21.092 M€, el 27,1% del que aporta. Amb el mètode de càrrega-benefici seria un 19,3%.
- **IRPF:** escales estatal i catalana del 2026, reducció per rendiments del treball i mínim personal i familiar. No inclou deduccions.
- **Seguretat Social:** cotitzacions del treballador i de l'empresa del 2026, amb la base màxima.
- **Consum:** IVA estimat amb una cistella de consum estàndard.
- **Equivalències:** costos de construcció o compra (no de manteniment) de projectes reals a Catalunya. Les fonts són a la mateixa pàgina, a "Com ho calculem".

És una estimació orientativa, no una declaració de la renda.

## Com funciona

És una sola pàgina HTML (`index.html`), sense dependències ni servidor. Es publica amb GitHub Pages.
