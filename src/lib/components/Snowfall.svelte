<script lang="ts">
	// Computed once per session (this layout doesn't remount between navigations) —
	// purely decorative, so there's no need to re-roll on every page change.
	const flakes = Array.from({ length: 16 }, () => ({
		left: Math.random() * 100,
		size: 10 + Math.random() * 14,
		duration: 10 + Math.random() * 12,
		delay: Math.random() * -20,
		drift: Math.random() * 60 - 30,
		opacity: 0.25 + Math.random() * 0.35
	}));
</script>

<div class="snowfall-layer pointer-events-none fixed inset-0 z-40 overflow-hidden" aria-hidden="true">
	{#each flakes as flake, i (i)}
		<span
			class="snowflake text-sky-500 select-none dark:text-sky-100"
			style="left: {flake.left}%; font-size: {flake.size}px; animation-duration: {flake.duration}s; animation-delay: {flake.delay}s; --flake-opacity: {flake.opacity}; --drift: {flake.drift}px;"
		>
			❄
		</span>
	{/each}
</div>
