<script lang="ts">
	import "../app.css";
	import '@fontsource-variable/urbanist';
	import { PrismicPreview } from '@prismicio/svelte/kit';
	import { page } from '$app/stores';
	import { repositoryName } from '$lib/prismicio';
	import Footer from "$lib/components/Footer.svelte";
	import Header from "$lib/components/Header.svelte";
	import gsap from 'gsap';

	export let data;

	let currentHue = 222;
	const animatedHue = { value: 222 };
	let hueAnimation: gsap.core.Tween | undefined;

	function normalizeHue(hue: number): number {
		return ((hue % 360) + 360) % 360;
	}

	$: glowHue = (() => {
		const path = $page.url.pathname;
		if (path === '/' || path === '/home') return 222;
		if (path === '/about') return 32;
		if (path === '/education') return 355;
		if (path === '/experience') return 271;
		if (path === '/projects-research') return 180;
		if (path === '/writing-ideas') return 147;
		return 222;
	})();

	$: {
		glowHue;
		if (typeof window !== 'undefined') {
			if (hueAnimation) hueAnimation.kill();

			const startHue = normalizeHue(animatedHue.value);
			const targetHue = normalizeHue(glowHue);
			let difference = targetHue - startHue;
			if (difference > 180) difference -= 360;
			if (difference < -180) difference += 360;

			animatedHue.value = startHue;
			hueAnimation = gsap.to(animatedHue, {
				value: startHue + difference,
				duration: 1.2,
				ease: 'power1.inOut',
				onUpdate: () => {
					currentHue = normalizeHue(animatedHue.value);
				},
				onComplete: () => {
					currentHue = targetHue;
					animatedHue.value = targetHue;
				}
			});
		}
	}
</script>

<svelte:head>
	<title>{$page.data.title}</title>
	{#if $page.data.meta_description}
		<meta name="description" content={$page.data.meta_description} />
	{/if}
	{#if $page.data.meta_title}
		<meta name="og:title" content={$page.data.meta_title} />
	{/if}
	{#if $page.data.meta_image}
		<meta name="og:image" content={$page.data.meta_image} />
		<meta name="twitter:card" content="summary_large_image" />
	{/if}
</svelte:head>

<Header settings={data.settings}/>

<main>
	<slot />
</main>
<div
	class="background-gradient absolute inset-0 -z-50 max-h-screen"
	style={`background: radial-gradient(circle at top center, hsla(${currentHue}, 100%, 50%, 0.5) 0%, hsla(${currentHue}, 0%, 0%, 0) 50%, hsla(${currentHue}, 0%, 0%, 0) 100%); transition: background 1.2s ease;`}
></div>
<div class="pointer-events-none absolute inset-0 -z-40 h-full bg-[url('/noisetexture.jpg')] opacity-20 mix-blend-soft-light"></div>
<Footer settings={ data.settings } />

<PrismicPreview {repositoryName} />
