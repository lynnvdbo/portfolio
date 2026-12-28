<script>
	import Header from '#lib/components/Header.svelte';
	import '#lib/styles/stylesheet.css'

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Header />

{@render children()}