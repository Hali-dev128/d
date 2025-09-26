<script>
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import { onMount } from 'svelte';
	import { browser } from '$app/environment';
	import Navbar from '$lib/components/Navbar.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import Sidebar from '$lib/components/Sidebar.svelte';

	onMount(() => {
		if (browser) {
			document.addEventListener('mousemove', e => {
				const {innerWidth, innerHeight} = window;
				const x = Math.round((e.clientX / innerWidth) * 100);
				const y = Math.round((e.clientY / innerHeight) * 100);

				document.body.style.background = `linear-gradient(${x}deg, var(--pri), var(--sec), var(--ter))`;
				document.body.style.backgroundSize = `400% 400%`;
				document.body.style.backgroundPosition = `${x}% ${y}%`;
			})
		}
	})
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Grace Match</title>
</svelte:head>

<div>
	<Navbar/>
	<Sidebar/>

	<main>
		<slot></slot>
	</main>

	<Footer/>
</div>