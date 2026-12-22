<!--
	The backdrop everything refracts.

	This is not decoration — a displacement map is *invisible on a flat background*. Displace
	a uniform colour and you get the same uniform colour back. So the wallpaper deliberately
	carries high-frequency detail (fine grid, film grain) and slow motion, because that is
	what makes the rim read as glass rather than as a rendering bug.

	Keep it on z-index 0 with no filter/opacity/mask of its own: an ancestor with any of
	those would become a Backdrop Root and every glass surface would only see itself.
-->
<script lang="ts">
	// `d` is the drift duration in whole seconds: it doubles as the step count (see `drift`).
	const BLOBS = [
		{ x: '12%', y: '8%', size: '58vmax', c: 'var(--blob-1)', d: 46, dx: '7vw', dy: '5vh' },
		{ x: '82%', y: '14%', size: '46vmax', c: 'var(--blob-2)', d: 58, dx: '-9vw', dy: '7vh' },
		{ x: '68%', y: '78%', size: '52vmax', c: 'var(--blob-3)', d: 64, dx: '-6vw', dy: '-8vh' },
		{ x: '22%', y: '86%', size: '44vmax', c: 'var(--blob-4)', d: 52, dx: '8vw', dy: '-6vh' }
	] as const;
</script>

<div class="aurora" aria-hidden="true">
	<div class="aurora__blobs">
		{#each BLOBS as blob (blob.c)}
			<span
				style:--x={blob.x}
				style:--y={blob.y}
				style:--size={blob.size}
				style:--c={blob.c}
				style:--d={blob.d}
				style:--dx={blob.dx}
				style:--dy={blob.dy}
			></span>
		{/each}
	</div>
	<div class="aurora__grid"></div>
	<div class="aurora__grain"></div>
	<div class="aurora__vignette"></div>
</div>

<style>
	.aurora {
		position: fixed;
		inset: 0;
		z-index: 0;
		overflow: hidden;
		pointer-events: none;
		background: var(--aurora-base);
	}

	.aurora__blobs {
		position: absolute;
		inset: -10%;
		filter: saturate(1.15);
	}

	.aurora__blobs span {
		position: absolute;
		left: var(--x);
		top: var(--y);
		width: var(--size);
		height: var(--size);
		margin-left: calc(var(--size) / -2);
		margin-top: calc(var(--size) / -2);
		border-radius: 50%;
		background: radial-gradient(
			circle at 50% 50%,
			var(--c) 0%,
			color-mix(in oklab, var(--c) 55%, transparent) 34%,
			transparent 68%
		);
		filter: blur(60px);
		opacity: var(--blob-opacity);
		will-change: transform;
		/*
		 * Every backdrop change re-runs the filter chain of every visible surface, so the drift
		 * advances 10 times a second instead of on every display frame. At a few px/s over a
		 * 60px blur, one step is a sub-pixel move — it looks continuous at a fraction of the cost.
		 *
		 * The keyframes cut the drift into 10 segments of d/10 seconds; d steps in each makes
		 * every step exactly 100ms for every blob, so all four move on the same frame. Keep `d`
		 * an integer and the segments equal, or the blobs drift out of phase and the
		 * number of repaints goes back up.
		 */
		animation: drift calc(var(--d) * 1s) steps(var(--d)) infinite alternate;
	}

	/* ease-in-out, sampled every 10% — steps() takes the place of the easing function. */
	@keyframes drift {
		0% {
			transform: translate3d(calc(var(--dx) * 0), calc(var(--dy) * 0), 0) scale(1);
		}
		10% {
			transform: translate3d(calc(var(--dx) * 0.02), calc(var(--dy) * 0.02), 0) scale(1.004);
		}
		20% {
			transform: translate3d(calc(var(--dx) * 0.082), calc(var(--dy) * 0.082), 0) scale(1.015);
		}
		30% {
			transform: translate3d(calc(var(--dx) * 0.187), calc(var(--dy) * 0.187), 0) scale(1.034);
		}
		40% {
			transform: translate3d(calc(var(--dx) * 0.332), calc(var(--dy) * 0.332), 0) scale(1.06);
		}
		50% {
			transform: translate3d(calc(var(--dx) * 0.5), calc(var(--dy) * 0.5), 0) scale(1.09);
		}
		60% {
			transform: translate3d(calc(var(--dx) * 0.668), calc(var(--dy) * 0.668), 0) scale(1.12);
		}
		70% {
			transform: translate3d(calc(var(--dx) * 0.813), calc(var(--dy) * 0.813), 0) scale(1.146);
		}
		80% {
			transform: translate3d(calc(var(--dx) * 0.918), calc(var(--dy) * 0.918), 0) scale(1.165);
		}
		90% {
			transform: translate3d(calc(var(--dx) * 0.98), calc(var(--dy) * 0.98), 0) scale(1.176);
		}
		100% {
			transform: translate3d(calc(var(--dx) * 1), calc(var(--dy) * 1), 0) scale(1.18);
		}
	}

	/* Fine grid — the crisp edges are what the lens grabs. */
	.aurora__grid {
		position: absolute;
		inset: 0;
		background-image:
			repeating-linear-gradient(0deg, var(--grid-line) 0 1px, transparent 1px 56px),
			repeating-linear-gradient(90deg, var(--grid-line) 0 1px, transparent 1px 56px);
		mask-image: radial-gradient(120% 90% at 50% 25%, #000 25%, transparent 88%);
	}

	.aurora__grain {
		position: absolute;
		inset: 0;
		background-image: var(--gw-grain);
		background-size: 180px 180px;
		opacity: 0.22;
		mix-blend-mode: overlay;
	}

	.aurora__vignette {
		position: absolute;
		inset: 0;
		background: radial-gradient(130% 100% at 50% 0%, transparent 35%, var(--vignette) 100%);
	}

	/* Freeze the backdrop: the filter then only re-evaluates when something else changes. */
	:global([data-motion='off']) .aurora__blobs span {
		animation: none;
	}
	:global([data-motion='off']) .aurora__grain {
		opacity: 0.16;
	}
</style>