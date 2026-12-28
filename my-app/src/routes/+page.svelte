
<script>
    import ProjectKaart from '#lib/components/ProjectKaart.svelte';
    import curbs from '#lib/assets/images/coding-the-curbs-mockup.png';
    import bloemenveld from '#lib/assets/images/bloemenveld-mockup.png';
    import assistdigital from '#lib/assets/images/assit-digital-mockup.png';
    import adconnect from '#lib/assets/images/adconnect-mockup.png';
</script>

<section class="hero">

    <h1>Lynn van <br> den Bosch</h1>
    
    <div class="hero-onderkant">
        <p class="zin">Frontend designer & developer die uw ideeën tot leven brengt.</p>
        <p class="scroll-down">Scroll down</p>
    </div>
</section>

<section id="projecten">
    <h2>Projecten</h2>

    <div class="projecten-overzicht">
        <ProjectKaart
            titel="Coding The Curbs"
            tekst="Het doel van de opdracht was om het uitvoeren van een quickscan voor Coding the Curbs eenvoudiger te maken door middel van een formulier dat op een mobiele telefoon ingevuld kan worden. De ingevulde gegevens worden vervolgens overzichtelijk weergegeven."
            technieken={['liquid', 'express', 'node.js']}
            link="https://proof-of-concept-zqs1.onrender.com/"
            afbeelding={curbs}
        />

        <ProjectKaart
            titel="Bloemenveld Frankendael"
            tekst="et doel van de opdracht was om samen met een team een webapp te ontwikkelen met een interactieve veldverkenner. Hiermee kunnen bezoekers verschillende zones van de bloementuin ontdekken en door middel van opdrachten meer leren over de aanwezige planten en bloemen.."
            technieken={['liquid', 'express', 'node.js']}
            link="https://proof-of-concept-zqs1.onrender.com/"
            afbeelding={bloemenveld}
        />

        <ProjectKaart
            titel="Assist Digital"
            tekst="Het doel van de opdracht was om een website voor 270 Degrees te ontwerpen en te bouwen, die als inspiratie dient voor toekomstige mobiele ontwerpen"
            technieken={['Hhtml', 'css', 'javascript']}
            link="https://lynnvdbo.github.io/the-startup-responsive-interactive-website/"
            afbeelding={assistdigital}
        />

        <ProjectKaart
            titel="Ad Connect"
            tekst="Het doel van de opdracht was om de website van Ad Connect overzichtelijker en toegankelijker te maken, omdat de grote hoeveelheid informatie ervoor zorgde dat bezoekers moeilijk hun weg konden vinden.."
            technieken={['html', 'css', 'javascript']}
            link="https://lynnvdbo.github.io/fix-the-flow-interactive-website/index.html"
            afbeelding={adconnect}
        />
    </div>
</section>

