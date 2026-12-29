<script lang="ts">
	import { afterNavigate } from '$app/navigation';
	import { base } from '$app/paths';
	import Card from '$lib/components/Card/Card.svelte';
	import { getAssetURL } from '$lib/data/assets';
	import { PRACTICES, evidenceForPractice } from '$lib/expertise';
	import MY_SKILLS from '$lib/skills.params';
	import PracticeExamples from './PracticeExamples.svelte';

	// Glow and accent colours, taken from each area's main tool logo.
	const COLORS: Record<string, string> = {
		'k8s-platform': '#326CE5', // Kubernetes
		release: '#EF7B4D', // ArgoCD
		incident: '#E5484D', // alert red
		observability: '#632CA6', // Datadog
		'security-cost': '#FF9900', // AWS
		'ai-ops': '#8B5CF6' // AI tooling
	};

	const areas = PRACTICES.map((p) => ({
		...p,
		color: COLORS[p.id],
		count: evidenceForPractice(p.id).length,
		skills: p.tools.flatMap((t) => MY_SKILLS.find((s) => s.slug === t) ?? [])
	}));

	let active = 0;
	let tabs: Array<HTMLButtonElement> = [];

	// Links such as /skills#release (used on the tool pages) open that area.
	const openFromHash = () => {
		const i = areas.findIndex((a) => `#${a.id}` === location.hash);
		if (i !== -1) active = i;
	};
	afterNavigate(openFromHash);

	const onKey = (e: KeyboardEvent) => {
		const last = areas.length - 1;
		const next: Record<string, number> = {
			ArrowDown: active === last ? 0 : active + 1,
			ArrowRight: active === last ? 0 : active + 1,
			ArrowUp: active === 0 ? last : active - 1,
			ArrowLeft: active === 0 ? last : active - 1,
			Home: 0,
			End: last
		};
		if (!(e.key in next)) return;
		e.preventDefault();
		active = next[e.key];
		tabs[active].focus();
	};
</script>

<svelte:window on:hashchange={openFromHash} />

<section class="practices" aria-labelledby="practices-title">
	<h2 id="practices-title" class="section-title">What I do</h2>
	<div class="split">
		<div class="list" role="tablist" aria-labelledby="practices-title">
			{#each areas as area, i}
				<button
					id={area.id}
					role="tab"
					aria-selected={active === i}
					aria-controls={`${area.id}-panel`}
					tabindex={active === i ? 0 : -1}
					class:on={active === i}
					style={`--c:${area.color}`}
					bind:this={tabs[i]}
					on:click={() => (active = i)}
					on:keydown={onKey}
				>
					{area.name}
					<small aria-label={`${area.count} examples`}>{area.count}</small>
				</button>
			{/each}
		</div>

		<!-- Every area is in the page (good for search engines); only the active one is shown. -->
		{#each areas as area, i}
			<div
				id={`${area.id}-panel`}
				class="panel"
				role="tabpanel"
				aria-labelledby={area.id}
				hidden={active !== i}
				style={`--c:${area.color}`}
			>
				<Card color={area.color} tiltDegree={1}>
					<div class="inner">
						<h3>{area.name}</h3>
						<p class="summary">{area.summary}</p>
						<ul class="tools" aria-label="Main tools">
							{#each area.skills as skill}
								<li>
									<a href={`${base}/skills/${skill.slug}`}>
										<img src={getAssetURL(skill.logo)} alt="" />
										{skill.name}
									</a>
								</li>
							{/each}
						</ul>
						<PracticeExamples practice={area} />
					</div>
				</Card>
			</div>
		{/each}
	</div>
</section>

<style lang="scss">
	.practices {
		margin-bottom: 30px;
	}

	.section-title {
		color: var(--accent-green);
		font-size: 1.5em;
		font-weight: 600;
		margin-bottom: 12px;
	}

	.split {
		display: grid;
		grid-template-columns: 250px minmax(0, 1fr);
		gap: 20px;
		align-items: start;

		@media (max-width: 850px) {
			grid-template-columns: minmax(0, 1fr);
		}
	}

	.list {
		display: flex;
		flex-direction: column;
		gap: 6px;

		& button {
			display: flex;
			justify-content: space-between;
			align-items: center;
			gap: 10px;
			text-align: left;
			padding: 12px 14px;
			border-left: 3px solid var(--border);
			color: var(--tertiary-text);
			scroll-margin-top: 120px;

			&:hover {
				background: var(--main-hover);
			}

			&.on {
				border-left-color: var(--c);
				background: var(--main-hover);
				color: var(--main-text);
				font-weight: 600;
			}
		}

		& small {
			color: var(--tertiary-text);
			font-weight: 400;
		}

		@media (max-width: 850px) {
			flex-direction: row;
			flex-wrap: wrap;

			& button {
				padding: 6px 12px;
			}
		}
	}

	.panel {
		display: flex;
		min-width: 0;
		min-height: 430px;
		font-size: 1.12em;

		&[hidden] {
			display: none;
		}

		& > :global(.card) {
			flex: 1;
			min-width: 0;
			border-top: 3px solid var(--c);
		}

		@media (max-width: 850px) {
			min-height: 0;
		}

		@media (prefers-reduced-motion: no-preference) {
			animation: panel-in 0.25s ease-out;
		}
	}

	@keyframes panel-in {
		from {
			opacity: 0;
			transform: translateY(10px);
		}
	}

	/* PracticeExamples switches to two columns based on this box's width. */
	.inner {
		container: panel / inline-size;

		& h3 {
			font-size: 1.45em;
			font-weight: 600;
			margin: 0 0 6px;
		}
	}

	.summary {
		color: var(--tertiary-text);
		line-height: 1.6;
		max-width: 80ch;
		margin-bottom: 14px;
	}

	.tools {
		list-style: none;
		margin: 0 0 20px;
		padding: 0 0 20px;
		border-bottom: 1px solid var(--border);
		display: flex;
		flex-wrap: wrap;
		gap: 6px;

		& a {
			display: inline-flex;
			align-items: center;
			gap: 6px;
			border: 1px solid var(--border);
			border-radius: 999px;
			padding: 2px 10px 2px 6px;
			font-size: 0.85em;
			color: var(--secondary-text);
			text-decoration: none;

			&:hover {
				background-color: var(--main-hover);
				border-color: var(--accent-blue);
			}
		}

		& img {
			width: 16px;
			height: 16px;
			object-fit: contain;
		}
	}
</style>
