<script lang="ts">
	import { page } from "$app/stores";
    import { asLink, type KeyTextField, type LinkField } from "@prismicio/client";
	import { PrismicLink } from "@prismicio/svelte";

    export let field: LinkField;
    export let label: KeyTextField;

    export let onLinkClick: (event:MouseEvent) => void;
    export let type: 'desktop' | 'mobile';
    export let index = 0;

    const path = asLink(field);
    $: isActive = path && ($page.url.pathname === path || $page.url.pathname === `${path}/`);

    const highlightColors = ['#F29B38', '#E63946', '#A77BD8', '#268C8C', '#68B58B'];
    $: highlightColor = highlightColors[index % highlightColors.length];
</script>

{#if type === 'desktop'}
    <PrismicLink 
        class="group relative block overflow-hidden rounded 
                px-3 py-1 text-base font-bold text-[#080B12]"
        {field} 
        on:click={onLinkClick} 
        aria-current={isActive? 'page' : undefined}
    >
    <span 
        class={`absolute inset-0 z-0 h-full rounded
                transition-transform duration-300 ease-in-out group-hover:translate-y-0 
                ${isActive? 'translate-y-0' : 'translate-y-8'}`}
        style={`background-color: ${highlightColor};`}
    >
    </span>
    <span class="relative">
        {label}
    </span> 
    </PrismicLink>
{:else}
    <PrismicLink 
        class="group relative block overflow-hidden rounded 
                px-3 text-3xl font-bold text-[#080B12]"
        {field} 
        on:click={onLinkClick} 
        aria-current={isActive? 'page' : undefined}
    >
        <span 
            class={`absolute inset-0 z-0 h-full rounded
                    transition-transform duration-300 ease-in-out group-hover:translate-y-0 
                    ${isActive? 'translate-y-0' : 'translate-y-16'}`}
            style={`background-color: ${highlightColor};`}>
                    
        </span>
        <span class="relative">
            {label}
        </span> 
    </PrismicLink>
{/if}