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

