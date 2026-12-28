<script> 
    let { titel, tekst, technieken, link, afbeelding } = $props()
</script>

<section class="project-kaart">
    <div class="project-informatie">
        <h3>{ titel }</h3>
        <p>{ tekst }</p>
        <ul class="technieken">
            {#each technieken as techniek}
                <li>{techniek}</li>
            {/each}
        </ul>
        <a href={ link }>Bekijk { titel }</a>
    </div>
    <img src={ afbeelding } alt="mockup van { titel }" width="300" height="200">
</section>

<style>
    .project-kaart {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 3rem;
        border-top: 10px solid var(--secondary-color);

        img {
            flex: 1.1;
            width: 60%;
            height: auto;
            object-fit: cover;
            border-radius: 40px 0px 40px 0px;
            border-radius: 40px 40px 0px 0px;
            border-radius: 0px 0px 40px 40px;
        }
    }

    .project-kaart:nth-child(even) {
        flex-direction: row-reverse;
    }

    .project-informatie {
        flex: 0.7;
        
        a {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem; 
            text-decoration: none;

            &::after {
                content: "⭢";
                transition: transform 0.25s ease;
            }

            &:hover::after {
                transform: translateX(7px);
            }
        }
    }

    h3 {
        font-size: 3rem;
        color: var(--secondary-color);
    }

    .technieken {
        display: flex;
        gap: 0.5rem;
        background-color: transparent;
        font-weight: 600;
        margin-block: 1rem;
        font-size: 0.9rem;
        padding: 0;

        li {
            border: 2px solid var(--accent-color);
            border-radius: 30px;
            padding:  0.25rem 1rem;
            color: var(--accent-color);
            text-transform: uppercase;
            list-style: none;
        }
    }
</style>