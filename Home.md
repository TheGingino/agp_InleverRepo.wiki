Dit Actor Component is er om de player en enemy HP te geven zodat het een leven en dood gevoel geeft aan het spel waardoor je enemies kan verslaan of zelf dood kan gaan door de enemy. 

Als je hem oproept in een BP dan moet je voor de TakeDamage event een Damage waarde invullen om toe te wijzen aan de AC waar je dan daarna de Destroy Actor kan neerzetten

## Functioneel Ontwerp
![](https://github.com/XR-lab/VRShooter_2024_Documentation/blob/main/DocumentationVisuals/SetHp.png)

Dit is simpel waar het hp wordt neergezet voor de speler. je kan het in de Details aanpassen naar wat het specifieke hp moet zijn.

![](https://github.com/XR-lab/VRShooter_2024_Documentation/blob/main/DocumentationVisuals/CustomEvents.png)

dit is waar de 2 Custom Events staan die je kan gaan aanroepen voor als je gaat Healen of als er damage wordt gedaan aan de enemy of de speler

![](https://github.com/XR-lab/VRShooter_2024_Documentation/blob/main/DocumentationVisuals/Defaults.png)

Hier  staan de variables die je met gemak kan aanpassen naar hoe je het exact wilt gaan hebben

