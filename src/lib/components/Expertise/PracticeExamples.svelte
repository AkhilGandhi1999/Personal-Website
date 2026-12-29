<script lang="ts">
	import { base } from '$app/paths';
	import { evidenceForPractice, type Evidence, type Practice } from '$lib/expertise';

	export let practice: Practice;

	$: examples = evidenceForPractice(practice.id);
	// One heading per job/project instead of a label on every line.
	$: groups = examples.reduce((acc, ex) => {
		const last = acc.find((g) => g.href === ex.href);
		if (last) last.items.push(ex);
		else acc.push({ href: ex.href, title: ex.sourceLong, items: [ex] });
		return acc;
	}, [] as Array<{ href: string; title: string; items: Array<Evidence> }>);

	// Split out figures (99.99%, 10+, ~30, sub-30-second) so they can be bold.
	const parts = (text: string) =>
		text.split(/((?:sub-)?~?\b\d[\d.]*(?:%|\+|-second)|~\d+)/).map((t, i) => ({
			t,
			strong: i % 2 === 1
		}));
</script>

<div class="examples" class:many={examples.length >= 4}>
	{#each groups as g}
		<section>
			<h4><a href={`${base}${g.href}`}>{g.title}</a></h4>
			<ul>
				{#each g.items as ex}
					<li>
						{#each parts(ex.text) as p}{#if p.strong}<strong>{p.t}</strong>{:else}{p.t}{/if}{/each}
					</li>
				{/each}
			</ul>
		</section>
	{/each}
</div>

<style lang="scss">
	.examples {
		font-size: 1em;
		line-height: 1.65;
		color: var(--secondary-text);
	}
	section + section {
		margin-top: 22px;
	}
	/* Few examples: one readable column. Four or more: two columns on wide screens. */
	li {
		max-width: 78ch;
	}
	h4 {
		font-size: 0.85em;
		font-weight: 600;
		margin: 0 0 8px;
		& a {
			color: var(--accent-blue);
			text-decoration: none;
			&:hover {
				text-decoration: underline;
			}
		}
	}
	ul {
		list-style: none;
		margin: 0;
		padding: 0;
		display: grid;
		gap: 14px 36px;
	}
	li {
		position: relative;
		padding-left: 18px;
		&::before {
			content: '';
			position: absolute;
			left: 0;
			top: 0.65em;
			width: 6px;
			height: 6px;
			border-radius: 50%;
			background: var(--accent-green);
		}
	}
	strong {
		font-weight: 600;
		color: var(--main-text);
	}
	@container panel (min-width: 820px) {
		.many {
			columns: 2;
			column-gap: 40px;
			& section {
				margin: 0 0 22px;
			}
			& h4 {
				break-after: avoid;
			}
			& ul {
				display: block;
			}
			& li {
				break-inside: avoid;
				margin-bottom: 14px;
			}
		}
	}
</style>
