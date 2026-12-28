<header>
    <!-- <a href="/" class="logo">LVDB</a> -->
    <a href="/" class="logo">
    <svg width="70" height="40" viewBox="0 0 283 110" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M7.3 93V27H21.7V93H7.3ZM10.3 93V80.9H49.6V93H10.3ZM67.35 93L45.55 27H61.25L76.85 80.8H78.15L93.85 27H109.35L87.45 93H67.35ZM125.43 93V81.3H144.63C148.364 81.3 151.464 80.5 153.93 78.9C156.397 77.2333 158.264 74.8333 159.53 71.7C160.797 68.5667 161.43 64.7333 161.43 60.2C161.43 56.4667 161.03 53.2667 160.23 50.6C159.43 47.8667 158.23 45.6333 156.63 43.9C155.097 42.1667 153.13 40.8667 150.73 40C148.397 39.1333 145.63 38.7 142.43 38.7H125.43V27H141.93C149.93 27 156.464 28.3 161.53 30.9C166.597 33.5 170.33 37.2333 172.73 42.1C175.13 46.9 176.33 52.6667 176.33 59.4C176.33 64.4667 175.73 68.8667 174.53 72.6C173.33 76.3333 171.697 79.5 169.63 82.1C167.63 84.7 165.297 86.8 162.63 88.4C159.964 90 157.13 91.1667 154.13 91.9C151.13 92.6333 148.097 93 145.03 93H125.43ZM118.53 93V27H132.93V93H118.53ZM188.355 93V27H215.755C219.821 27 223.455 27.3667 226.655 28.1C229.855 28.7667 232.588 29.8 234.855 31.2C237.188 32.6 238.955 34.4333 240.155 36.7C241.421 38.9 242.055 41.5333 242.055 44.6C242.055 47.2 241.488 49.4667 240.355 51.4C239.288 53.3333 237.588 54.9 235.255 56.1C232.988 57.3 229.988 58.1333 226.255 58.6V60.1C232.588 60.5667 237.221 62.1667 240.155 64.9C243.155 67.5667 244.655 71.1667 244.655 75.7C244.655 79.5 243.655 82.7 241.655 85.3C239.721 87.8333 236.788 89.7667 232.855 91.1C228.921 92.3667 224.055 93 218.255 93H188.355ZM202.055 81.4H218.055C222.321 81.4 225.488 80.7667 227.555 79.5C229.621 78.1667 230.655 76.1333 230.655 73.4C230.655 70.2667 229.355 67.9333 226.755 66.4C224.155 64.8 220.221 64 214.955 64H202.055V81.4ZM202.055 55H212.855C218.055 55 221.855 54.3 224.255 52.9C226.721 51.4333 227.955 49.3 227.955 46.5C227.955 43.7 226.855 41.6667 224.655 40.4C222.455 39.0667 219.088 38.4 214.555 38.4H202.055V55Z" fill="#151515"/>
        <circle cx="270" cy="80" r="13" fill="#B56B91"/>
    </svg>
    </a>

    <nav>
        <a href="/">Home</a>
        <a href="#projecten">Projecten</a>
        <a href="mailto:linnbx@gmail.com" class="knop">Contact</a>
    </nav>
</header>


<style>
    header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        flex-wrap: wrap;
        gap: 1rem;
        padding: 1.75rem var(--ruimte);
        position: sticky;
        top: 0;
        z-index: 999;
        background-color: var(--primary-color);
    }


    .logo {
        font-weight: 800;
        margin-left: 0.70rem;    }

    nav {
        display: flex;
        align-items: center;
        gap: 2.25rem;
        font-weight: 500;
        text-transform: uppercase;

        a {
            color: var(--secondary-color);
            text-decoration: none;

            &:hover {
                text-decoration: underline;
                text-decoration-thickness: 1px;
                text-underline-offset: 6px;     
            }
        }
    }

    .knop {
        background:  #B56B91;
        color: var(--secondary-color);
        padding: 0.75rem 1.5rem;
        border-radius: 50px;
        border: 1.5px solid  #B56B91;
        font-weight: 700;

        &:hover {
            background: transparent;
            color: var(--secondary-color);
            text-decoration: none;
        }
    }
</style>