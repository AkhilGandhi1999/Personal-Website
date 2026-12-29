<script lang="ts">
	import { DESCRIPTIONS } from '$lib/seo';
	import { base } from '$app/paths';
	import Card from '$lib/components/Card/Card.svelte';
	import CommonPage from '$lib/components/CommonPage.svelte';
	import { getAssetURL } from '$lib/data/assets';
	import { PRACTICES, TOOLBOX, certsFor, evidenceForPractice } from '$lib/expertise';
	import { SKILLS } from '$lib/params';
	import MY_SKILLS from '$lib/skills.params';
	import { onMount } from 'svelte';

	const { title } = SKILLS;

	// Make the "What I do" cards the same height: measure the tallest closed card and give
	// every card that minimum. Re-measured on resize and once fonts load. An opened
	// "examples" list only grows its own card. Single column (phones): natural heights.
	let grid: HTMLElement;
	const equalize = () => {
		if (!grid) return;
		const cards = [...grid.children] as HTMLElement[];
		cards.forEach((c) => (c.style.minHeight = ''));
		const columns = getComputedStyle(grid).gridTemplateColumns.split(' ').length;
		if (columns < 2) return;
		const closed = cards.filter((c) => !c.querySelector('details[open]'));
		const tallest = Math.max(...closed.map((c) => c.getBoundingClientRect().height));
		cards.forEach((c) => (c.style.minHeight = `${Math.ceil(tallest)}px`));
	};
	onMount(() => {
		equalize();
		document.fonts?.ready.then(equalize);
		const observer = new ResizeObserver(() => equalize());
		observer.observe(grid);
		window.addEventListener('resize', equalize);
		return () => {
			observer.disconnect();
			window.removeEventListener('resize', equalize);
		};
	});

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

	const findSkill = (slug: string) => MY_SKILLS.find((s) => s.slug === slug);

	// Card glow colours, taken from each area's main tool logo.
	const PRACTICE_COLORS: Record<string, string> = {
		'k8s-platform': '#326CE5', // Kubernetes
		release: '#EF7B4D', // ArgoCD
		incident: '#E5484D', // alert red
		observability: '#632CA6', // Datadog
		'security-cost': '#FF9900', // AWS
		'ai-ops': '#8B5CF6' // AI tooling
	};
</script>

<CommonPage {title} description={DESCRIPTIONS.expertise}>
	<section class="practices" aria-labelledby="practices-title">
		<h2 id="practices-title" class="section-title">What I do</h2>
		<div class="practice-grid" bind:this={grid}>
			{#each PRACTICES as practice}
				{@const examples = evidenceForPractice(practice.id)}
				<Card id={practice.id} color={PRACTICE_COLORS[practice.id]} tiltDegree={3}>
					<div class="practice-card">
						<h3 class="practice-name">{practice.name}</h3>
						<p class="practice-summary">{practice.summary}</p>
						{#if practice.tools.length}
							<ul class="practice-tools" aria-label="Main tools">
								{#each practice.tools as tool}
									{@const skill = findSkill(tool)}
									<li>
										{#if skill}
											<a class="tool-chip" href={`${base}/skills/${skill.slug}`}>
												<img src={getAssetURL(skill.logo)} alt="" />
												{skill.name}
											</a>
										{:else}
											<span class="tool-chip tool-chip-plain">{tool}</span>
										{/if}
									</li>
								{/each}
							</ul>
						{/if}
						{#if examples.length}
							<details class="practice-examples">
								<summary
									>{examples.length} example{examples.length > 1 ? 's' : ''} from my work</summary
								>
								<ul>
									{#each examples as ex}
										<li>
											<a class="example-source" href={`${base}${ex.href}`}>{ex.source}</a>
											{ex.text}
										</li>
									{/each}
								</ul>
							</details>
						{/if}
					</div>
				</Card>
			{/each}
		</div>
	</section>

	<section class="toolbox" aria-labelledby="toolbox-title">
		<h2 id="toolbox-title" class="section-title">Toolbox</h2>
		<p class="section-lead">
			The tools from my résumé, grouped the same way. Click a tool for details.
		</p>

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
	</section>
</CommonPage>

<style lang="scss">
	.practices {
		margin-bottom: 30px;
	}

	.practice-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 20px;
		margin-top: 12px;

		@media (max-width: 1200px) {
			grid-template-columns: repeat(2, 1fr);
		}
		@media (max-width: 700px) {
			grid-template-columns: 1fr;
		}
	}

	.practice-card {
		display: flex;
		flex-direction: column;
		gap: 10px;
		flex: 1;
	}

	/* Keep the "N examples" toggle at the bottom so equal-height cards line up. */
	.practice-card > :global(.practice-examples) {
		margin-top: auto;
	}

	.practice-grid > :global(.card) {
		align-self: start;
	}

	.practice-name {
		font-size: 1.1em;
		font-weight: 600;
	}

	.practice-summary {
		color: var(--tertiary-text);
		font-weight: 300;
		line-height: 1.5;
	}

	.practice-tools {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-wrap: wrap;
		gap: 6px;
	}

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

	.tool-chip-plain {
		padding-left: 10px;

		&:hover {
			background-color: transparent;
		}
	}

	.practice-examples {
		font-size: 0.9em;

		& summary {
			cursor: pointer;
			color: var(--accent-blue);
			font-weight: 500;
		}

		& ul {
			margin: 10px 0 0;
			padding-left: 18px;
			display: flex;
			flex-direction: column;
			gap: 10px;
			color: var(--tertiary-text);
			font-weight: 300;
			line-height: 1.5;
		}
	}

	.example-source {
		display: inline-block;
		font-size: 0.8em;
		font-weight: 500;
		border: 1px solid var(--border);
		border-radius: 999px;
		padding: 0 8px;
		margin-right: 6px;
		color: var(--secondary-text);
		text-decoration: none;

		&:hover {
			background-color: var(--main-hover);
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
	.toolbox-panel {
		border: 1px solid var(--border);
		border-radius: 15px;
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
