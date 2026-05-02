# TESTO > Automated HVAC Service Management Application
        
nu ga ik mij even op Johan richtten, mannelijke bedrijfsleider van jvc& co, we zijn aan de andere kant bezig om dus een interne slimme hvac applicatie op te richten. Wat Johan in de eerste plaats zou willen is iets met api van testo, nadat een ketel onderhoud heeft plaatsgevonden zouden er enkele zaken geautomatiseerd moeten worden. 
Ik wil dat je dezelfde 5 stappen aanpak, meehelpt deze structuur aan te houden op te zetten met het bouwproces, 
dan denk ik dat nadat hij een onderhoud verricht heeft dat er meteen bevestiging richting zijn agenda gaat en dan meteen ook naar de correcte label in de bedrijfsmail met meteen opvolging afhandeling factuur, 
mogelijke opties voor bevestiging zijn 
* spraak
* foto
* screenshot
* scan
* qr code
* andere 
dit lijkt mij 1 mogelijk probleem dat men wil oplossen automatiseren 
kan je met de blueprint van ben indachtig hier aan de slag 
Johan heeft via google studio ai reeds enkele gesprekken hieromtrent gehad, hij zal deze chats met me delen zodat we ook weer meer context kunnen hebben

Made with Floot.

# Instructions

For security reasons, the `env.json` file is not pre-populated — you will need to generate or retrieve the values yourself.  

For **JWT secrets**, generate a value with:  

```
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Then paste the generated value into the appropriate field.  

For the **Floot Database**, download your database content as a pg_dump from the cog icon in the database view (right pane -> data -> floot data base -> cog icon on the left of the name), upload it to your own PostgreSQL database, and then fill in the connection string value.  

**Note:** Floot OAuth will not work in self-hosted environments.  

For other external services, retrieve your API keys and fill in the corresponding values.  

Once everything is configured, you can build and start the service with:  

```
npm install -g pnpm
pnpm install
pnpm vite build
pnpm tsx server.ts
```
