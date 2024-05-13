# StArT OfF 🦨💣🧨🪓
[NEW BEGINNINGS] Deze sprint heb ik een nieuwe userstory erbij gepakt, waarom? Ik zag dit als een goede oefening om PE en enhancement en UX/UI toe te passen. 

De nieuwe user story gaat als volgt:Als gebruiker wil ik een playlist kunnen aanmaken.

Mijn vragen voor de user story:
- Wat is de core functionality? 
- Wat zou als PE en Enhancement gezien worden? 

## Analyse 
Dit is terug te lezen in de algemene fase van [analyse](https://github.com/MisahSaid/user-experience-enhanced-website/wiki/ANALYSEREN-%F0%9F%94%8E)

## Ontwerpen 🔬
### UML Diagram (site map)
![image](https://github.com/MisahSaid/user-experience-enhanced-website/assets/144008464/d345269d-51a2-429f-b6ee-c447fb3f7ad1)

### Wireflow 
> Teken de interactie voor de user story in een wireflow. Bedenk en schets verschillende states voor het client-side versturen van data, zoals een loading state, error state en succes state.

![WhatsApp Image 2024-04-15 at 12 48 00 (1)](https://github.com/MisahSaid/user-experience-enhanced-website/assets/144008464/ae919834-8ac9-48cd-8d6e-f5e6050f0e0f)

## Bouwen

Het doel is PE eerst.. Hoe begin je dus met PE eerst bouwen, in mijn ontwerp is het toevoegen van een playlist weergegeven in een pop up. Dit wilde ik gaan maken met een dialog. Ik heb eerst gekeken naar of dialog wel goed genoeg ondersteunt werd:
<img width="1552" alt="Screenshot 2024-05-13 at 09 15 06" src="https://github.com/MisahSaid/user-experience-enhanced-website/assets/144008464/73a00c17-4fae-4536-8ec4-6c33e9ef538d">

Opzich best maar toch kan het beter, daarom heb ik gekozen om een a (linkje) te gebruiken en als de browser dialog ondersteunt dialog te gebruiken.

```js
        function showPlaylistDialog() {
            var dialog = document.getElementById("playlist-dialog");
            var showDialogButton = document.getElementById("show-dialog-button");
            var fallbackLink = document.getElementById("fallback-link");
    
            // Check if dialog is supported
            if (typeof dialog.showModal === "function") {
                dialog.showModal();
            } else {
                // Fallback to regular link
                showDialogButton.style.display = "none";
                fallbackLink.style.display = "inline";
            }
        }
    
        function hidePlaylistDialog() {
            var dialog = document.getElementById("playlist-dialog");
            dialog.close();
        }
```


## Testen 

Performance test, mobile:
<img width="1062" alt="Screenshot 2024-05-13 at 12 30 49" src="https://github.com/MisahSaid/user-experience-enhanced-website/assets/144008464/daec4b57-4ec1-4307-8917-3e642dd882e7">
<img width="1062" alt="Screenshot 2024-05-13 at 12 30 45" src="https://github.com/MisahSaid/user-experience-enhanced-website/assets/144008464/f8e2974a-f12f-4263-9fa7-77e76ab03e16">
<img width="1062" alt="Screenshot 2024-05-13 at 12 30 42" src="https://github.com/MisahSaid/user-experience-enhanced-website/assets/144008464/13408396-4272-4af1-8a2e-c96be59e748a">

Uit de test kwam 100%, maar er zijn wel 3 punten waar ik aan wil gaan werken:

1.) Eliminate render-blocking resources;
2.) Enable text compression.
3.) Enable text remains visible during webfont load;