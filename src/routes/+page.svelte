<script lang="ts">
	import CalendarGrid from '$lib/components/CalendarGrid.svelte';
	import ProgressBar from '$lib/components/ProgressBar.svelte';
</script>

<svelte:head>
	<title>🎄 Cryptics Christmas</title>
</svelte:head>

<h1 class="mb-1 text-center font-festive text-4xl font-bold text-red-700 dark:text-red-400">
	🎄 Cryptics 12 Days of Christmas 🎄
</h1>
<p class="my-4 text-center text-sm text-slate-500 dark:text-slate-400">
	A new clue unlocks every day, from December 14th until Christmas Day!
</p>

<ProgressBar />

<CalendarGrid />
