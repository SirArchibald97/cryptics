<script lang="ts">
	import { page } from '$app/state';
</script>

<svelte:head>
	<title>🎄 Cryptics — {page.status}</title>
</svelte:head>

<div class="mx-auto flex max-w-xl flex-col items-center gap-3 rounded-2xl border border-slate-200 bg-white p-10 text-center shadow-sm dark:border-slate-800 dark:bg-slate-900">
	<p class="font-display text-4xl font-semibold text-slate-900 dark:text-slate-50">{page.status}</p>
	<p class="text-slate-500 dark:text-slate-400">{page.error?.message ?? 'Something went wrong.'}</p>
	<a
		href="/"
		class="mt-2 rounded-full bg-green-700 px-5 py-2.5 text-sm font-semibold text-white transition hover:bg-green-800 dark:bg-green-600 dark:text-slate-950 dark:hover:bg-green-500"
	>
		Back to today's puzzle
	</a>
</div>
