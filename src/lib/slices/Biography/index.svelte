<script lang="ts">
	import Bounded from '$lib/components/Bounded.svelte';
import Button from '$lib/components/Button.svelte';
	import Heading from '$lib/components/Heading.svelte';
	import type { Content } from '@prismicio/client';
	import { PrismicImage, PrismicRichText } from '@prismicio/svelte';
	import Avatar from './Avatar.svelte';
	import { page } from '$app/stores';

	export let slice: Content.BiographySlice;

	$: isEducationPage = $page.url.pathname === '/education' || $page.url.pathname.startsWith('/education/');
</script>

<Bounded data-slice-type={slice.slice_type} data-slice-variation={slice.variation}>
	<div class="grid gap-x-8 gap-y-6 md:grid-cols-[2fr.1fr]">
		<Heading size="xl" class="col-start-1">
			{slice.primary.heading}
		</Heading>

		<div class={isEducationPage
			? 'col-start-1 prose prose-invert prose-slate prose-2xl education-description'
			: 'col-start-1 prose prose-invert prose-slate prose-2xl'}>
			{#if isEducationPage}
				<PrismicRichText field={slice.primary.description} class="text-red-500" />
			{:else}
				<PrismicRichText field={slice.primary.description} />
			{/if}
		</div>
		<Button linkField={slice.primary.button_link} label={slice.primary.button_label} />

		<Avatar
			image={slice.primary.profile_picture}
			images={[
				slice.primary.profile_picture,
				slice.primary.image_2,
				slice.primary.image_3,
				slice.primary.image_4,
				slice.primary.image_5
			]}
			class="row-start-1 max-w-sm md:col-start-2 md:row-end-3"
		/>
	</div>
</Bounded>

<style>
	.education-description :global(p:first-of-type) {
		color: #E63946;
	}
</style>
