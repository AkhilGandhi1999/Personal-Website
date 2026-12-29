<script lang="ts">
	import CommonPage from '$lib/components/CommonPage.svelte';
	import Toolbox from '$lib/components/Expertise/Toolbox.svelte';
	import WhatIDo from '$lib/components/Expertise/WhatIDo.svelte';
	import { SKILLS } from '$lib/params';
	import { DESCRIPTIONS } from '$lib/seo';

	const { title } = SKILLS;
</script>

<CommonPage {title} description={DESCRIPTIONS.expertise}>
	<WhatIDo />
	<Toolbox />
</CommonPage>
