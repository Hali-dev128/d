<script>
	import Button from "$lib/shared/Button.svelte";
	import { menu } from "$lib/stores/DatingStore";
</script>

<nav>
    <div>
        <a href="/"><h2 class="text-xl font-bold">Grace Match</h2></a>

        <ul>
            <a href="/"><li>Home</li></a>
            <a href="/about"><li>About</li></a>
            <a href="/community"><li>Community</li></a>
            <a href="/blog"><li>Blog</li></a>
            <a href="/faq"><li>FAQ's</li></a>
            <a href="/contact"><li>Contact</li></a>
        </ul>

        <!-- svelte-ignore a11y_click_events_have_key_events -->
        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <span class="menu" on:click={() => menu.update(m => m = true)}>
            <svg data-v-15b35c9e="" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-icon customizable lucide-menu-icon lucide-menu lucide-icon customizable"><path d="M4 5h16"></path><path d="M4 12h16"></path><path d="M4 19h16"></path></svg>
        </span>
        <div>
            <a href="/signin"><Button>Signin</Button></a>
            <a href="/signup"><Button>Signup</Button></a>
        </div>
    </div>
</nav>

<style>
    .menu {
        display: none;
        cursor: pointer;
    }
    nav {
        background-color: #fff3;
        backdrop-filter: blur(10px);
        border-bottom: 2px solid #fff4;
        position: sticky;
        top: 0;
        z-index: 100;
    }

    nav > div {
        width: var(--width);
        margin: 0 auto;
        padding: 10px 0;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 20px;
    }

    nav ul {
        display: flex;
        align-items: center;
        gap: 15px;
    }

    @media (max-width: 810px) {
        .menu {
            display: inline-block;
        }
        nav ul, nav > div > div {
            display: none;
        }
    }
</style>