<script lang="ts">
	// Anonymous visit counts with GoatCounter (https://akhilgandhi.goatcounter.com).
	// No cookies and nothing stored in the visitor's browser; it only adds up totals.
	// Runs on the live site only, so local previews are never counted. To leave out your own
	// visits, open the live site once with #toggle-goatcounter at the end of the address.
	import { afterNavigate } from '$app/navigation';
	import { base } from '$app/paths';
	import { SITE_ORIGIN } from '$lib/seo';

	const ENDPOINT = 'https://akhilgandhi.goatcounter.com/count';
	// Fixed version plus its fingerprint: the browser refuses the file if it was changed.
	const SCRIPT = 'https://gc.zgo.at/count.v4.js';
	const INTEGRITY = 'sha384-nRw6qfbWyJha9LhsOtSb2YJDyZdKvvCFh0fJYlkquSFjUxp9FVNugbfy8q1jdxI+';

	type Hit = { path: string; title: string; referrer?: string };
	type GoatCounter = { no_onload: boolean; count?: (hit: Hit) => void };

	let counter: GoatCounter | undefined;
	let waiting: Array<Hit> = [];
	let lastPath: string | undefined;

	const flush = () => {
		if (!counter?.count || document.visibilityState !== 'visible') return;
		waiting.forEach((hit) => counter?.count?.(hit));
		waiting = [];
	};

	const load = () => {
		counter = { no_onload: true };
		(window as unknown as { goatcounter: GoatCounter }).goatcounter = counter;
		const script = document.createElement('script');
		script.async = true;
		script.src = SCRIPT;
		script.integrity = INTEGRITY;
		script.crossOrigin = 'anonymous';
		script.dataset.goatcounter = ENDPOINT;
		script.onload = flush;
		document.head.append(script);
		// A page opened in a background tab counts once it is actually looked at.
		document.addEventListener('visibilitychange', flush);
	};

	// GoatCounter only sees full page loads by itself; this also counts clicks between pages.
	afterNavigate(() => {
		if (location.origin !== SITE_ORIGIN) return;
		const path = location.pathname.slice(base.length) || '/';
		if (path === lastPath) return;
		// Only the first page came from another site; later ones came from this one.
		const referrer = lastPath === undefined ? {} : { referrer: '' };
		lastPath = path;
		waiting.push({ path, title: document.title, ...referrer });
		if (!counter) load();
		flush();
	});
</script>
