De techstack die gebruikt wordt bij de applicatie is een mix van een zelfbedachte stack met een vleugje level30wizards.

De stack bestaat uit:
- [Next.js 12](https://nextjs.org/) - Frontend 
- [Hygraph CMS](https://hygraph.com/) - Backend / CMS
- [Chakra UI](https://chakra-ui.com/) - Component library
- [Zustand](https://github.com/pmndrs/zustand) - State management

## NextJS
We hebben gekozen voor NextJS omdat je met dit framework makkelijk en snel doormiddel van React een applicatie kan bouwen. NextJS komt met veel ingebouwde handige functions zoals
- File based routing
- SSR, CSS, SSG functionaliteit
- Typescript support
- API Routes
en nog veel andere handige functies (die wij ondanks de handigheid, niet nodig zullen hebben voor dit project)

Aangezien React een grote community heeft met veel packages en veel resources, is het ook makkelijk voor ons om oplossingen te vinden voor onze problemen. Dit is vergelijking met Svelte(kit) veel handiger.

## Hypgraph CMS
Omdat wij doormiddel van components de presentaties willen opbouwen hebben we gekozen voor Hypgraph CMS. Niet alleen is het interface van Hypgraph heel clean maar ze geven ook de mogelijkheid om te werken met zogehete "components". Deze components kunnen hergebruikt worden in Schema's om een lijst op te bouwen met content. Zo hebben wij doormiddel van een goeie data structuur een mooie maar simpele manier gevonden om presentaties op te bouwen via Hypgraph CMS.

![image](https://user-images.githubusercontent.com/30351629/199018970-21c8a2e0-1dd0-42b0-a974-5ee2c75b6447.png)

## Chakra UI
Een nadeel aan React (naar mijn mening) is dat je niet op een fijne manier met CSS kan werken. Daarom maakt dit project gebruik van ChakraUI. Dit is een component library die doormiddel van props de CSS toevoegt aan de componenten. Er is al een grote library met een veel handige componenten die je kan hergebruiken. Hierdoor kan je gemakkelijk en snel een applicatie in elkaar zitten die er ook nog eens tof uit ziet.

Daarnaast kan je met chakra zelf thema variabelen aanmaken waardoor je snel styles en kleuren kunt hergebruiken in componenten

## Zustand

Omdat de applicatie ook een goeie state manager nodig heeft hebben we gebruik gemaakt van Zustand. Dit is in tegenstelling to redux een veel simpelere oplossing doordat de syntax makkelijk is. Daarnaast is Zustand ook een stuk kleiner in bundle size.


