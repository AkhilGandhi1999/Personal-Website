<script lang="ts">
	import { base } from '$app/paths';
	import Card from '$lib/components/Card/Card.svelte';
	import { getAssetURL } from '$lib/data/assets';
	import { TOOLBOX, certsFor } from '$lib/expertise';
	import MY_SKILLS from '$lib/skills.params';
	import { onMount } from 'svelte';

	// One glow colour for the whole panel: the site's blue accent.
	const GLOW = '#388BFD';

	// Each Toolbox row slides in the first time it scrolls into view; rows that arrive
	// together are staggered. The page starts in 'loading', where the CSS shows the rows by
	// itself after 3s, so they can never stay hidden if this script does not run.
	let panel: HTMLElement;
	let reveal: 'loading' | 'ready' = 'loading';
	let rowDelays: Array<number | undefined> = TOOLBOX.map(() => undefined);
	onMount(() => {
		const rows = [...panel.children];
		const observer = new IntersectionObserver(
			(entries) => {
				entries
					.filter((e) => e.isIntersecting)
					.forEach((e, order) => {
						rowDelays[rows.indexOf(e.target)] = order * 80;
						observer.unobserve(e.target);
					});
			},
			{ rootMargin: '0px 0px -60px 0px' }
		);
		rows.forEach((row) => observer.observe(row));
		reveal = 'ready';
		return () => observer.disconnect();
	});

	const logoFor = (slug?: string) => {
		const skill = slug ? MY_SKILLS.find((s) => s.slug === slug) : undefined;
		return skill ? getAssetURL(skill.logo) : undefined;
	};
</script>

<section class="toolbox" aria-labelledby="toolbox-title">
	<h2 id="toolbox-title" class="section-title">Toolbox</h2>
	<p class="section-lead">
		The tools from my résumé, grouped the same way. Click a tool for details.
	</p>

	<div class="toolbox-card">
		<Card color={GLOW} tiltDegree={0.6}>
			<div class="toolbox-panel" class:reveal-loading={reveal === 'loading'} bind:this={panel}>
				{#each TOOLBOX as group, i}
					{@const notes = group.items.filter((i) => i.note)}
					<div
						class="toolbox-row"
						class:row-in={rowDelays[i] !== undefined}
						style={`--delay:${rowDelays[i] ?? 0}ms`}
					>
						<h3 class="toolbox-group-name">{group.name}</h3>
						<div>
							<ul class="toolbox-tools">
								{#each group.items as item}
									{@const logo = item.logo ? `${base}/images/${item.logo}` : logoFor(item.skill)}
									{@const certs = item.skill ? certsFor(item.skill) : []}
									<li>
										{#if item.skill}
											<a class="tool-chip toolbox-chip" href={`${base}/skills/${item.skill}`}>
												{#if logo}<img src={logo} alt="" />{/if}
												{item.label}
											</a>
										{:else}
											<span class="tool-chip toolbox-chip toolbox-chip-static">
												{#if logo}<img src={logo} alt="" />{/if}
												{item.label}
											</span>
										{/if}
										{#each certs as cert}
											<a
												class="cert-badge"
												href={cert.url}
												target="_blank"
												rel="noreferrer"
												title={`${cert.name}, ${cert.issued} (verify on Credly)`}>✓ {cert.short}</a
											>
										{/each}
									</li>
								{/each}
							</ul>
							{#if notes.length}
								<p class="toolbox-notes">
									{#each notes as item}
										<span><strong>{item.label}:</strong> {item.note}</span>
									{/each}
								</p>
							{/if}
						</div>
					</div>
				{/each}
			</div>
		</Card>
	</div>
</section>

<style lang="scss">
	.tool-chip {
		display: inline-flex;
		align-items: center;
		gap: 6px;
		border: 1px solid var(--border);
		border-radius: 999px;
		padding: 2px 10px 2px 6px;
		font-size: 0.85em;
		color: var(--secondary-text);
		text-decoration: none;

		& img {
			width: 16px;
			height: 16px;
			object-fit: contain;
		}

		&:hover {
			background-color: var(--main-hover);
			border-color: var(--accent-blue);
		}
	}

	.section-title {
		color: var(--accent-green);
		font-size: 1.5em;
		font-weight: 600;
	}

	.section-lead {
		color: var(--tertiary-text);
		font-weight: 300;
		margin-bottom: 20px;
		max-width: 70ch;
	}

	/* One panel, one row per group: name on the left, tools on the right. */
	.toolbox-card {
		display: flex;

		& > :global(.card) {
			flex: 1;
			min-width: 0;
		}

		& > :global(.card > .card-bg-img) {
			padding: 0;
		}
	}

	.toolbox-row {
		display: grid;
		grid-template-columns: 230px minmax(0, 1fr);
		gap: 10px 20px;
		padding: 18px 24px;

		& + & {
			border-top: 1px solid var(--border);
		}

		@media (max-width: 850px) {
			grid-template-columns: minmax(0, 1fr);
			padding: 16px 18px;
		}
	}

	@media screen and (prefers-reduced-motion: no-preference) {
		.toolbox-row {
			opacity: 0;
		}

		.reveal-loading .toolbox-row {
			animation: toolbox-row-in 0.45s ease-out 3s forwards;
		}

		.toolbox-row.row-in {
			animation: toolbox-row-in 0.45s ease-out var(--delay) forwards;
		}
	}

	@keyframes toolbox-row-in {
		from {
			opacity: 0;
			transform: translateY(20px);
		}
		to {
			opacity: 1;
			transform: none;
		}
	}

	.toolbox-group-name {
		font-weight: 600;
		line-height: 1.4;
		margin: 0;
		padding-top: 5px; /* centres it on the first line of tools */
		color: var(--main-text);
	}

	.toolbox-tools {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-wrap: wrap;
		gap: 8px 10px;

		& li {
			display: inline-flex;
			align-items: center;
			gap: 5px;
		}
	}

	.toolbox-chip {
		min-height: 32px;
		padding: 3px 13px 3px 9px;
		gap: 8px;
		font-size: 0.9em;
		color: var(--main-text);

		& img {
			width: 18px;
			height: 18px;
		}
	}

	.toolbox-chip-static:hover {
		background-color: transparent;
		border-color: var(--border);
	}

	.toolbox-notes {
		display: flex;
		flex-wrap: wrap;
		gap: 2px 18px;
		margin-top: 9px;
		font-size: 0.85em;
		font-weight: 300;
		line-height: 1.5;
		color: var(--tertiary-text);

		& strong {
			font-weight: 500;
		}
	}

	.cert-badge {
		font-size: 0.75em;
		font-weight: 600;
		padding: 2px 9px;
		border-radius: 999px;
		background: var(--gh-badge);
		color: #ffffff;
		text-decoration: none;
		letter-spacing: 0.5px;

		&:hover {
			background: var(--gh-badge-hover);
		}
	}
</style>
