<script>
	import Button from "$lib/shared/Button.svelte";
</script>

<article>
    <header>
        <section>
            <h1 class="text-3xl font-bold">Find Love Rooted in Faith.</h1>
            <p class="text-xl">A dating community where Christians connect with like-minded believers open to all who value meaningful relationships.</p>
            <div>
                <a href="/signup"><Button>Join Now</Button></a>
                <a href="#learn"><Button>Learn More</Button></a>
            </div>
        </section>
    </header>

    <section class="how">
        <h2 class="text-xl font-bold">How It Works</h2>
        <ul>
            <li class="card">
                <svg data-v-15b35c9e="" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-icon customizable lucide-user-plus-icon lucide-user-plus lucide-icon customizable"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><line x1="19" x2="19" y1="8" y2="14"></line><line x1="22" x2="16" y1="11" y2="11"></line></svg>
                <h3 class="font-bold">Create your profile</h3>
                <p>share your faith, values, and interests.</p>
            </li>
            <li class="card">
                <svg data-v-15b35c9e="" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-icon customizable lucide-telescope-icon lucide-telescope lucide-icon customizable"><path d="m10.065 12.493-6.18 1.318a.934.934 0 0 1-1.108-.702l-.537-2.15a1.07 1.07 0 0 1 .691-1.265l13.504-4.44"></path><path d="m13.56 11.747 4.332-.924"></path><path d="m16 21-3.105-6.21"></path><path d="M16.485 5.94a2 2 0 0 1 1.455-2.425l1.09-.272a1 1 0 0 1 1.212.727l1.515 6.06a1 1 0 0 1-.727 1.213l-1.09.272a2 2 0 0 1-2.425-1.455z"></path><path d="m6.158 8.633 1.114 4.456"></path><path d="m8 21 3.105-6.21"></path><circle cx="12" cy="13" r="2"></circle></svg>
                <h3 class="font-bold">Discover matches</h3>
                <p>faith-based compatibility and smart suggestions.</p>
            </li>
            <li class="card">
                <svg data-v-15b35c9e="" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-icon customizable lucide-unplug-icon lucide-unplug lucide-icon customizable"><path d="m19 5 3-3"></path><path d="m2 22 3-3"></path><path d="M6.3 20.3a2.4 2.4 0 0 0 3.4 0L12 18l-6-6-2.3 2.3a2.4 2.4 0 0 0 0 3.4Z"></path><path d="M7.5 13.5 10 11"></path><path d="M10.5 16.5 13 14"></path><path d="m12 6 6 6 2.3-2.3a2.4 2.4 0 0 0 0-3.4l-2.6-2.6a2.4 2.4 0 0 0-3.4 0Z"></path></svg>
                <h3 class="font-bold">Connect authentically</h3>
                <p>through chat, prayer groups, and events.</p>
            </li>
        </ul>
    </section>

    <section class="cta card">
        <h2 class="text-xl mb-2.5 font-bold">“Your faith-led love story begins here.”</h2>
        <a href="/signup"><Button>Sign Up Here</Button></a>
    </section>
</article>

<style>
    header > section, .how, .cta {
        width: var(--width);
        margin: 0 auto;
    }

    article {
        display: grid;
        grid-gap: var(--gap);
    }

    header {
        background: url(./fd565139fe5ec40f3eaddc4cf0b2a46e.jpg);
        background-position: center;
        background-repeat: no-repeat;
        background-attachment: fixed;
        background-size: cover;
        min-height: 65vh;
        position: relative;
    }
    header::before {
        content: '';
        position: absolute;
        width: 100%;
        height: 100%;
        z-index: 9;
        background-color: #0009;
    }

    header > section {
        position: relative;
        height: 100%;
        z-index: 10;
        display: flex;
        flex-direction: column;
        justify-content: center;
        gap: 10px;
    }
    header > section > p {
        max-width: 55ch;
    }

    .how ul, .how li {
        display: flex;
        flex-wrap: wrap;
        gap: 10px;
        justify-content: space-between;
        margin-top: 10px;
    }
    .how li {
        flex-direction: column;
        margin: 0;
        gap: 3px;
        padding: 20px;
        width: 100%;
    }

    .cta {
        padding: 20px;
        text-align: center;
    }
</style>