# Inleiding

Dit document beschrijft het onderzoek dat is gedaan om het project tot een geschikt einde te brengen.

# Onderzoeksvraag

De primaire onderzoeksvraag is als volgt: hoe kan VR toegankelijk worden gemaakt voor mensen met een visuele beperking?

## Deelvragen
### Hoe kunnen mensen met een visuele beperking veilig door VR lopen?

Door 'borders' te plaaan de rand van het speelveld, kunnen we de controller laten trillen als de speler het speelveld dreigt te verlaten.

### Hoe kunnen mensen met een visuele beperking het beste met objecten interacteren?

Geluid is het belangrijkste component om informatie met de speler te communiceren. Dit in combinatie met het vibreren van de controller biedt de fijnste ervaring voor de speler. 

# Guardian boundary

Een belangrijk onderdeel van de applicatie is het hebben van een grens van de VR-ruimte die de slechtziende gebruiker waarschuwt als deze deze grens bereikt.

Allereerst hebben wij gekeken naar het geschikt maken van de Guardian boundary voor slechtzienden. Er zijn meerdere manieren geprobeerd om de Guardian boundary uit te lezen, maar dit is niet gelukt.

De volgende manieren zijn geprobeerd:

##  `sceneEl.systems.webxr.sessionReferenceSpaceType`

Volgens de [documentatie](https://aframe.io/docs/1.3.0/components/webxr.html#properties2_bounded_floor) zou de guardian boundary uitgelezen moeten kunnen worden met de property `sceneEl.systems.webxr.sessionReferenceSpaceType`. Echter, bij het maken van een experiment om dit te testen kregen wij `undefined` als waarde terug. Ook `sceneEl.systems['tracked-controls-webxr'].referenceSpace` gaf een lege waarde terug.

Concluderend kunnen wij derhalve stellen dat het op dit moment niet mogelijk is om de guardian boundaries via deze methode te bemachtigen.

## WebVR

Volgens de documentatie kan je ook direct WebVR uitlezen. Wij hebben dit geprobeerd met de volgende code:

```javascript
const sceneEl = document.querySelector("a-scene");
sceneEl.addEventListener("enter-vr", async () => {
  if (!sceneEl.is("vr-mode")) {
    return;
  }

  const xrSession = sceneEl.xr.getSession();
  if (!xrSession) {
    console.error("Failed to get XR session");
    return;
  }

  try {
    const referenceSpace = await xrSession.requestReferenceSpace("bounded-floor");
    const geometry = referenceSpace.boundsGeometry;

    if (geometry) {
      console.log("Guardian boundary points:", geometry);
      // Process the boundary points as needed
    } else {
      console.error("Failed to get guardian boundaries");
    }
  } catch (err) {
    console.error("Error requesting reference space:", err);
  }
});
```

Deze code werkte echter niet; de VR-bril liep helemaal vast en de applicatie moest afgesloten worden. Ook is nog geprobeerd om niet op het event `enter-vr` te wachten, maar dit gaf hetzelfde resultaat: de bril liep helemaal vast en de applicatie moest afgesloten worden. Blijkbaar is het niet mogelijk om de geometry uit te lezen via WebVR op de Oculus Quest 2.

Aangezien de guardian boundary niet kon worden uitgelezen, hebben wij besloten om een eigen grens te implementeren. Deze zal geluid en trilling afgeven als deze bijna geraakt wordt. Hiermee is het doel bereikt om de slechtziende gebruiker te waarschuwen als zij de grens naderen.

## Virtuele ruimte

De virtuele ruimte kan worden bijgesteld door de meta knop ingedrukt te houden. De VR-ruimte wordt dan op de standaard camarapositie ingesteld, relatief gezien ten opzichte van waar je op dat moment naar kijkt en waar je staat. Een voorbeeld: stel je staat in het midden van een kamer en je drukt de metaknop in, dan zal de VR-ruimte starten in het midden van de ruimte. De richting waarnaar gekeken wordt, bepaald de rotatie van de VR-ruimte.