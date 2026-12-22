<script lang="ts">
	import { browser, dev } from '$app/env';
	import { page } from '$app/state';
	import { inject, pageview } from '@vercel/analytics';
	import '../app.css';

	if (browser) {
		inject({
			mode: dev ? 'development' : 'production',
			disableAutoTrack: true,
			framework: 'sveltekit'
		});
	}
	$effect(() => {
		if (page.route.id) pageview({ route: page.route.id, path: page.url.pathname });
	});

	let { children } = $props();
</script>

<svelte:head>
	<link
		rel="stylesheet"
		href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
		integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY="
		crossorigin=""
	/>
</svelte:head>

{@render children()}
