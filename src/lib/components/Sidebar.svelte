<script>
	import Button from "$lib/shared/Button.svelte";
	import { menu } from "$lib/stores/DatingStore";
</script>

<nav class:open={$menu}>
    <div>
        <!-- svelte-ignore a11y_click_events_have_key_events -->
        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <span class="close" on:click={() => menu.update(m => m = false)}>
            <svg data-v-15b35c9e="" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-icon customizable lucide-x-icon lucide-x lucide-icon customizable"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
        </span>

        <ul>
            <a href="/"><li>Home</li></a>
            <a href="/about"><li>About</li></a>
            <a href="/community"><li>Community</li></a>
            <a href="/blog"><li>Blog</li></a>
            <a href="/faq"><li>FAQ's</li></a>
            <a href="/contact"><li>Contact</li></a>
        </ul>

        <div>
            <a href="/signin" class="w-100"><Button full={true}>Signin</Button></a>
            <a href="/signup" class="w-100"><Button full={true}>Signup</Button></a>
        </div>
    </div>
</nav>

<style>
    .close {
        position: absolute;
        top: 10px;
        left: 10px;
        cursor: pointer;
    }

    nav {
        background-color: #fff3;
        backdrop-filter: blur(10px);
        border-left: 2px solid #fff4;
        position: fixed;
        height: 100%;
        width: minmax(350px, 100%);
        display: grid;
        place-items: center;
        top: 0;
        right: 0;
        z-index: 110;
        transform: translateX(100%);
        transition: 300ms ease-in-out;
    }
    nav.open {
        transform: translateX(0%);
    }

    nav > div {
        padding: 15px;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        align-items: center;
        gap: 20px;
    }

    nav ul, nav > div > div {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 15px;
    }

    @media (max-width: 810px) {
        nav {
			width: 100%;
		}
    }
</style>
