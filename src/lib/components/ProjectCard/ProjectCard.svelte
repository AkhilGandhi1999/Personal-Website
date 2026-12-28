<script lang="ts">
	import { countMonths, getMonthName } from '$lib/utils/helpers';
	import Chip from '../Chip/Chip.svelte';
	import Card from '../Card/Card.svelte';
	import CardTitle from '../Card/CardTitle.svelte';
	import CardLink from '../Card/CardLink.svelte';
	import CardDivider from '../Card/CardDivider.svelte';
	import ChipIcon from '../Chip/ChipIcon.svelte';
	import CardLogo from '../Card/CardLogo.svelte';
	import type { Project } from '$lib/types';
	import { getAssetURL } from '$lib/data/assets';
	import { base } from '$app/paths';
	import { projectBullets, projectTools, toolsIn } from '$lib/expertise';

	export let project: Project;
	/** Tool picked in the filter row; matching bullets stand out, the rest fade. */
	export let highlight: string | undefined = undefined;

	const bullets = projectBullets(project);
	const tools = projectTools(project);
	// Older entries have one free-text description: show it as a paragraph, not a one-item list.
	const asList = !!project.bullets?.length;
	$: months = countMonths(project.period.from, project.period.to);
	$: period = `${months} month${months > 1 ? 's' : ''}`;
	$: from = `${getMonthName(project.period.from.getMonth())} ${project.period.from.getFullYear()}`;
	$: to = project.period.to
		? `${getMonthName(project.period.to.getMonth())} ${project.period.to.getFullYear()}`
		: 'now';
</script>

<Card id={project.slug} color={project.color}>
	<!-- Eight direct children, one per shared row: see .projects-list in routes/projects. -->
	<div class="project-card-top">
		<CardLogo alt="" src={getAssetURL(project.logo)} size={48} radius={'0'} />
		<div class="project-card-links">
			{#each project.links as link}
				<CardLink label={link.label ?? ''} to={link.to} />
			{/each}
		</div>
	</div>
	<CardTitle title={project.name} />
	<CardDivider />
	<div class="project-card-mid">
		<p class="project-card-type">{project.type}</p>
		<p class="project-card-period">{period}</p>
	</div>
	{#if asList}
		<ul class="project-card-bullets">
			{#each bullets as bullet}
				<li class:dim={highlight && !toolsIn(bullet).includes(highlight)}>{bullet.text}</li>
			{/each}
		</ul>
	{:else}
		<p class="project-card-description">{project.description}</p>
	{/if}
	<div class="project-card-bottom">
		<Chip label={from} />
		{#if from !== to}
			<Chip label={to} />
		{/if}
	</div>
	<CardDivider />
	<div class="project-card-technologies">
		{#each tools as tech}
			<ChipIcon
				logo={getAssetURL(tech.logo)}
				name={tech.name}
				href={`${base}/skills/${tech.slug}`}
			/>
		{/each}
	</div>
</Card>

<style lang="scss">
	.project-card {
		&-description {
			margin-bottom: 20px;
		}

		&-top {
			margin-bottom: 16px;
			display: flex;
			justify-content: space-between;
			align-items: center;

			/* Same box for every logo, whatever its shape. */
			& :global(.card-logo) {
				width: 48px;
				height: 48px;
				object-fit: contain;
				object-position: left center;
			}
		}

		&-links,
		&-technologies {
			display: flex;
		}

		&-mid {
			margin-bottom: 16px;
			display: flex;
			justify-content: space-between;
			align-items: baseline;
			gap: 16px;
			color: var(--secondary-text);
			font-size: 0.9em;
			font-style: italic;
			font-weight: 300;
		}

		&-links {
			/* Link buttons and chips carry a 2.5px margin; cancel it so edges meet the lines. */
			margin-right: -2.5px;
		}

		&-bottom {
			margin: 0 -2.5px;
			display: flex;
			justify-content: space-between;
			font-size: 0.75em;
			font-weight: 400;
			font-family: var(--mono-f);
			letter-spacing: 0;
		}

		&-period {
			white-space: nowrap;
		}

		&-type {
			text-transform: uppercase;
		}

		&-bullets {
			margin: 0 0 20px;
			padding-left: 18px;
			list-style: disc;
			display: flex;
			flex-direction: column;
			gap: 8px;
			flex: 1;
			line-height: 1.45em;
			font-size: 0.9em;
			color: var(--accent-text);

			& li {
				transition: opacity 0.2s;
			}

			& li::marker {
				color: var(--accent-green);
			}

			& li.dim {
				opacity: 0.3;
			}
		}

		&-technologies {
			flex-wrap: wrap;
			/* Keep icons square when the card next door needs more icon lines. */
			align-content: flex-start;
		}

		&-description {
			white-space: pre-line;
			line-height: 1.4em;
			font-size: 0.9em;
			flex: 1;
			color: var(--accent-text);
		}
	}
</style>
