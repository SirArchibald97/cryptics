<script lang="ts">
	import { puzzles } from '$lib/data/puzzles';
	import { isUnlocked, getTodaysPuzzle } from '$lib/utils/date';
	import { getPuzzleNumber } from '$lib/utils/puzzleNumber';
	import { getRecord, stats } from '$lib/stores/progress.svelte';
	import PrizeReveal from './PrizeReveal.svelte';

	const sorted = puzzles.slice().sort((a, b) => (a.id < b.id ? -1 : 1));
	const todaysPuzzle = getTodaysPuzzle(puzzles);

	const cellBase =
		'relative flex aspect-square flex-col items-center justify-center gap-1 rounded-xl border-2 font-display text-lg font-bold transition';

	const statusStyle = {
		solved:
			'border-emerald-300 bg-emerald-50 text-emerald-700 dark:border-emerald-700 dark:bg-emerald-950/40 dark:text-emerald-300',
		revealed:
			'border-slate-300 bg-slate-100 text-slate-500 dark:border-slate-600 dark:bg-slate-800 dark:text-slate-400',
		unplayed:
			'border-slate-200 bg-white text-slate-700 hover:border-red-500 hover:shadow-sm dark:border-slate-700 dark:bg-slate-900 dark:text-slate-200'
	};
</script>

{#if stats.complete}
	<PrizeReveal />
{/if}

<div class="grid grid-cols-5 gap-2.5 sm:gap-3 md:grid-cols-6">
	{#each sorted as puzzle (puzzle.id)}
		{@const locked = !isUnlocked(puzzle)}
		{@const record = getRecord(puzzle.id)}
		{@const isToday = puzzle.id === todaysPuzzle?.id}
		{@const number = getPuzzleNumber(puzzles, puzzle.id)}

		{#if locked}
			<div
				class="{cellBase} border-dashed border-slate-200 bg-slate-50 text-slate-300 dark:border-slate-800 dark:bg-slate-900/40 dark:text-slate-700"
			>
				<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
					<rect x="4" y="10" width="16" height="10" rx="1.5" />
					<rect x="4" y="7" width="16" height="4" rx="1" />
					<line x1="12" y1="7" x2="12" y2="20" />
					<path d="M12 7c-1.5-3-5-3-5-1s2.5 1 5 1" />
					<path d="M12 7c1.5-3 5-3 5-1s-2.5 1-5 1" />
				</svg>
				<span class="text-xs">{number}</span>
			</div>
		{:else}
			<a
				href="/puzzle/{puzzle.id}"
				class="{cellBase} {statusStyle[record?.status ?? 'unplayed']} {isToday
					? 'ring-2 ring-red-500 ring-offset-2 ring-offset-slate-50 dark:ring-offset-slate-950'
					: ''}"
			>
				{#if isToday}
					<span
						class="absolute -top-2 rounded-full bg-red-600 px-1.5 py-0.5 text-[9px] font-bold tracking-wide text-white uppercase dark:bg-red-500 dark:text-slate-950"
					>
						Today
					</span>
				{/if}
				{#if record?.status === 'solved'}
					<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
						<path d="M4 12.5l5 5 11-11" />
					</svg>
				{:else if record?.status === 'revealed'}
					<svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
						<path d="M2 12s3.5-6.5 10-6.5S22 12 22 12s-3.5 6.5-10 6.5S2 12 2 12z" />
						<circle cx="12" cy="12" r="2.5" />
					</svg>
				{/if}
				<span>{number}</span>
			</a>
		{/if}
	{/each}
</div>
