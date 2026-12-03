<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import Header from '$lib/components/Header.svelte';
	import Snowfall from '$lib/components/Snowfall.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Snowfall />

<div class="min-h-screen bg-slate-50 dark:bg-slate-950">
	<Header />
	<main class="mx-auto max-w-2xl px-4 py-8 sm:px-6 sm:py-12">
		{@render children()}
	</main>
</div>
