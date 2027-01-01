<script>
    import ProjectKaart from '#lib/components/ProjectKaart.svelte';
    import curbs from '#lib/assets/images/coding-the-curbs-mockup.png';
    import bloemenveld from '#lib/assets/images/bloemenveld-mockup.png';
    import assistdigital from '#lib/assets/images/assit-digital-mockup.png';
    import adconnect from '#lib/assets/images/adconnect-mockup.png';

    const name = ["Lynn van", "den Bosch"];
    const letters = name.map(line => line.split(""));
</script>

<section class="hero">
    <h1>
        {#each letters as line, index}
            {#each line as letter, i}
                <span>{ letter === " " ? "\u00A0" : letter} </span>
            {/each}

            {#if index === 0}
                <br>
            {/if}
        {/each}
    </h1>
    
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

<style>
    .hero {
        position: relative;
        min-height: 78svh;
        display: flex;
        flex-direction: column;
        justify-content: flex-end;
        padding: 0 var(--ruimte) 2.5rem;
    }
    h1 {
        margin: 0;
        font-size: clamp(5rem, 16vw, 14rem);
        line-height: 0.9;
        letter-spacing: -0.04em;
        text-transform: uppercase;
    }
    h1 span {
        display: inline-block;
        font-variation-settings: "wght" 900, "wdth" 100;
        &:hover {
            font-variation-settings: "wght" 100, "wdth" 100;
        }
    }
    @media (prefers-reduced-motion: no-preference) {
        @supports (animation-delay: calc((sibling-index() - 1) * 0.06s)) {
            h1 span {
                    transition: font-variation-settings 0.4s ease-in-out;
                    animation: slide-in 1.1s cubic-bezier(0.2, 0.9, 0.2, 1) backwards;
                    animation-delay: calc((sibling-index() - 1) * 0.06s);
            }
        }
    }
    @keyframes slide-in {
        from {
            font-variation-settings: "wght" 200, "wdth" 100;
            transform: translateY(30%);
            opacity: 0;
        }
    }

    .hero-onderkant {
        display: flex;
        gap: 1rem 1.5rem;
        justify-content: space-between;
        align-items: center;
        margin-top: 2.5rem;
        padding-top: 1rem;
        border-top: 1.5px solid var(--secondary-color);
    }

    .zin {
        margin: 0;
        font-family: "Instrument Serif", Georgia, serif;
        font-style: italic;
        font-size: clamp(1.5rem, 2.6vw, 2.1rem);
    }

    .scroll-down {
        color: var(--accent-color);
        text-transform: uppercase;
        font-weight: 700;

        &::after {
            content: "⭣";
        }
    }   

    h2 {
        font-size: 5rem;
        padding-left: var(--ruimte);
    }

    #projecten {
        padding-top: var(--ruimte);
    }

    .projecten-overzicht {    
        display: flex;
        flex-direction: column;
        gap: 4rem;
        padding: 1.75rem var(--ruimte);
    }

    @media (prefers-reduced-motion: no-preference) {
        @supports (animation-timeline: view()) {
            .projecten-overzicht :global(img) {
                transform-origin: top center;
                animation: flap-open ease-out both;
                animation-timeline: view();
                animation-range: entry 0% cover 45%;
            }
        }
    }
    @keyframes flap-open {
        from {
            transform: perspective(1200px) rotateX(-90deg);
            filter: brightness(0.2);
        }
        60% {
            transform: perspective(1200px) rotateX(12deg);
        }
        to {
            transform: perspective(1200px) rotateX(0deg);
            filter: brightness(1);  
        }
    }
</style>