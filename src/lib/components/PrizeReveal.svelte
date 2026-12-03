<script lang="ts">
	import { prize } from '$lib/data/prize';

	const sparkles = ['❄️', '🎁', '⭐', '🔔', '❄️'];
</script>

<div
	class="relative mb-8 overflow-hidden rounded-2xl border-2 border-red-300 bg-gradient-to-br from-red-50 to-green-50 p-6 text-center shadow-sm dark:border-red-700 dark:from-red-950/40 dark:to-green-950/30"
>
	<div class="pointer-events-none absolute inset-0 text-lg opacity-70" aria-hidden="true">
		<span class="absolute top-3 left-4">{sparkles[0]}</span>
		<span class="absolute top-2 right-6">{sparkles[1]}</span>
		<span class="absolute bottom-3 left-8">{sparkles[2]}</span>
		<span class="absolute right-4 bottom-2">{sparkles[3]}</span>
		<span class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">{sparkles[4]}</span>
	</div>
	<div class="relative">
		<p class="text-4xl">🎁</p>
		<h2 class="mt-2 font-festive text-2xl font-bold text-red-700 dark:text-red-400">{prize.title}</h2>
		<p class="mx-auto mt-1 max-w-sm text-sm text-slate-600 dark:text-slate-300">{prize.message}</p>
	</div>
</div>
