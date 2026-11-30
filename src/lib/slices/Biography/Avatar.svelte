<script lang="ts">
    import { onMount, tick } from "svelte";
	import { type ImageField } from "@prismicio/client";
	import { PrismicImage } from "@prismicio/svelte";
	import clsx from "clsx";
    import gsap from 'gsap';
    import { page } from '$app/stores';

    export let image: ImageField;
    export let images: ImageField[] = [];

    let activeImage = image;
    let imageIndex = 0;

    let className: string = "";
    export { className as class };

    let component: HTMLDivElement;
    $: hideEffects = $page.url.pathname === '/education' || $page.url.pathname.startsWith('/education/');

    let mounted = false;
    let removeMouseEffect: (() => void) | undefined;

    function setupAvatarEffect() {
        removeMouseEffect?.();
        removeMouseEffect = undefined;

        const avatar = component?.querySelector<HTMLElement>('.avatar');
        const highlight = component?.querySelector<HTMLElement>('.highlight');
        if (!avatar) return;

        gsap.killTweensOf([avatar, highlight].filter(Boolean));

        if (hideEffects) {
            gsap.set(avatar, { opacity: 1, scale: 1, rotation: 0 });
        } else {
            gsap.fromTo(avatar, {
                opacity: 0,
                scale: 1.4
            }, {
                opacity: 1,
                scale: 1,
                duration: 1.3,
                ease: 'power3.inOut'
            });
        }

        if (highlight && hideEffects) {
            gsap.set(highlight, { opacity: 0, x: 0 });
        }

        const handleMouseMove = (event: MouseEvent) => {
            const rect = component.getBoundingClientRect();
            const centerX = rect.left + rect.width / 2;
            const percentX = (event.clientX - centerX) / rect.width / 2;

            gsap.to(avatar, {
                rotation: gsap.utils.clamp(-2, 2, 5 * percentX),
                duration: 0.5,
                overwrite: 'auto',
                ease: 'power3.out'
            });

            if (highlight && !hideEffects) {
                gsap.to(highlight, {
                    opacity: 1 - Math.abs(percentX) - 0.7,
                    x: -10 + 20 * percentX,
                    duration: 0.5,
                    overwrite: 'auto',
                    ease: 'power3.out'
                });
            }
        };

        window.addEventListener('mousemove', handleMouseMove);
        removeMouseEffect = () => window.removeEventListener('mousemove', handleMouseMove);
    }

    function spinAvatar() {
        if (!hideEffects) return;

        const avatar = component?.querySelector<HTMLElement>('.avatar');
        if (!avatar) return;

        const availableImages = (images.length ? images : [image]).filter(
            (field) => field?.url
        );
        if (!availableImages.length) return;

        gsap.timeline({ overwrite: true })
            .to(avatar, {
                rotationY: '+=180',
                duration: 0.5,
                ease: 'power2.in'
            })
            .call(() => {
                imageIndex = (imageIndex + 1) % availableImages.length;
                activeImage = availableImages[imageIndex];
            })
            .to(avatar, {
                rotationY: '+=180',
                duration: 0.5,
                ease: 'power2.out'
            });
    }

    onMount(() => {
        mounted = true;
        setupAvatarEffect();

        return () => {
            removeMouseEffect?.();
            gsap.killTweensOf(component?.querySelectorAll('.avatar, .highlight') ?? []);
        };
    });

    $: if (mounted) {
        hideEffects;
        tick().then(() => setupAvatarEffect());
    }
</script>

<div class={clsx('relative h-80 w-80', className)} bind:this={component}>
    <button
        type="button"
        aria-label={hideEffects ? 'Spin profile image' : undefined}
        class={clsx(
            'avatar aspect-square overflow-hidden rounded-full opacity-0 p-0',
            !hideEffects && 'border-2 border-slate-700',
            hideEffects && 'cursor-pointer'
        )}
        on:click={spinAvatar}
    >
       <PrismicImage 
            field={activeImage}
            class="avatar-image h-full w-full object-fill"
            imgixParams={{ q : 90 }}
        />
        {#if !hideEffects}
            <div class="highlight absolute inset-0 w-full scale-110 bg-gradient-to-tr from-transparent via-white to-transparent opacity-0"></div>
        {/if}
    </button>
</div>

<style>
    .avatar {
        perspective: 500px;
        perspective-origin: 150% 150%;
  
    }
    .avatar-image {
        height: 100% !important; /* Force the image to fill the container */
    width: 100% !important;  /* Force the image to fill the container */
    object-fit: cover;       /* Maintain aspect ratio while covering the container */
    display: block;   
        }
</style>
