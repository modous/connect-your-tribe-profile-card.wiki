# Analyseren

In deze sprint moesten wij als team een server-side project maken van sprint 1, met behulp van het nieuwe semester op Data-driven-web. De eerste dag werd voornamelijk besteed aan software-installatie, te beginnen met Node, waarmee JavaScript aan de serverzijde kan worden uitgevoerd. Na het installeren van Node en het forken van de repository, opende ik de pakketbron in VS Code en gebruikte de terminal om opdrachtregels uit te voeren. Ik volgde de instructies van het college en voerde "npm install & npm start" uit, wat een lokale URL opleverde: localhost:8000. Hiermee kon je de website bekijken.

# Ontwerpen

Voor het ontwerpen koos ik voor een voorpagina met een grote image van jezelf en een tab waarmee je naar de about pagina kon gaan.
De schetsen zien er zo uit:

<img width="545" alt="image" src="https://user-images.githubusercontent.com/34092733/219030455-4acbc233-7d1f-4f31-b525-c0b969b49765.png">


# Bouwen

Ik heb bij het bouwen niet veel moeite gehad met de nieuwe omgeving. De ik heb de javascript file in mijn foot partial gezet:


<img width="507" alt="image" src="https://user-images.githubusercontent.com/34092733/219030758-28f0b62e-e942-4a0d-9595-9aae4d9281e9.png">


En in de head partial hoefde ik ook niet veel aan te passen.

In de index.ejs file heb ik van de API gegevens opgehaald:

<img width="654" alt="image" src="https://user-images.githubusercontent.com/34092733/219034770-2becc6a5-bf6a-45a9-aca2-bec1e805d194.png">

en in de index.js heb ik een route gemaakt naar mijn about pagina:


<img width="303" alt="image" src="https://user-images.githubusercontent.com/34092733/219031570-f5a6449c-71d1-4236-a730-89433b580ca2.png">

Ik heb voor deze opdracht niet veel gebruik gemaakt van custom properties. Wel maak ik gebruik van de vh en svh waarmee je op verschillende devices alle content in het midden van je scherm ziet:
<img width="381" alt="image" src="https://user-images.githubusercontent.com/34092733/219032277-387f1e5d-a5dc-40b2-95ff-03d39da3f872.png">

# Integreren

Ik heb cyclic gebruikt om mijn pagina online te zetten.
Dit is de link naar mijn website: https://kind-gold-bream-cape.cyclic.app/

# Testen

Ik heb mijn website door de Lighthouse check gehaald en dit kwam uit de test:
<img width="404" alt="image" src="https://user-images.githubusercontent.com/34092733/219033010-19f2329a-5637-4f40-b0ef-06c3eb6ef5b0.png">

Zoals je ziet heb ik 100% accessibility en zijn er geen problemen ondervonden.

Verder heb ik 2 issues gekregen waarvan 1 ging over spaties in mijn code, Dit heb ik bewust gedaan om duidelijkheid te hebben in structuur. De andere issue die ik had was over dat mijn navigatie beter in mijn head partial kon. 
Dit heb ik kunnen regelen:

<img width="414" alt="image" src="https://user-images.githubusercontent.com/34092733/220053747-33ec7f34-3247-40a7-8f95-1ef9f1dc1663.png">


<img width="1026" alt="image" src="https://user-images.githubusercontent.com/34092733/219037378-37621bc8-8713-4909-a0cc-fb912a788b7e.png">

