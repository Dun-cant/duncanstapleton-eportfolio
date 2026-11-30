<script lang='ts'>
	import { T as Threlte } from '@threlte/core';
    import { Float, createTransition } from '@threlte/extras';
    import * as THREE from 'three';
    import gsap from 'gsap';
    import { elasticOut } from 'svelte/easing';
    import { goto } from '$app/navigation';

    export let position: [number, number, number] = [0,0,0];
    export let geometry: THREE.BufferGeometry = new THREE.IcosahedronGeometry(3);
    export let rate = 0.5;
    export let color = 0xff0000;
    export let destination = '';

    const soundeEffects = [
        new Audio('/sounds/hit1.ogg'),
        new Audio('/sounds/hit2.ogg'),
        new Audio('/sounds/hit3.ogg'),
    ]

    let visable = false;

    const material = new THREE.MeshStandardMaterial({
        color,
        transparent: true,
        opacity: 1
    });

    function handleClick(event: MouseEvent) {
        gsap.utils.random(soundeEffects).play();
        if ('object' in event && event.object instanceof THREE.Mesh) {
            gsap.to(event.object.rotation, {
                x: `+=${gsap.utils.random(0, 3)}`,
                y: `+=${gsap.utils.random(0, 3)}`,
                z: `+=${gsap.utils.random(0, 3)}`,
                duration: 1.3,
                ease: 'elastic.out(.7,0.3)',
                yoyo: true
            });

            if (event.object.material instanceof THREE.MeshStandardMaterial) {
                const meshMaterial = event.object.material;
                gsap.killTweensOf(meshMaterial);

                gsap.timeline({ overwrite: true })
                    .to(meshMaterial, {
                        opacity: 0.08,
                        duration: 0.25,
                        ease: 'power2.out'
                    })
                    .to(meshMaterial, {
                        opacity: 1,
                        duration: 1.8,
                        ease: 'power2.inOut'
                    });
            }
        }

        if (destination) {
            window.setTimeout(() => goto(destination), 180);
        }
    }

    const bounce = createTransition((ref) => {
        return {
            tick(t) {
                if (t > 0) visable = true;
                ref.scale.set(t, t, t)
            },
            easing: elasticOut,
            duration: gsap.utils.random(800, 1200),
            delay: gsap.utils.random(0,500)
        }
    })

</script>

<Threlte.Group position={position.map((p) => p *2)}>
    <Float 
        speed={5 * rate} 
        rotationSpeed={5 * rate} 
        rotationIntensity={6 * rate} 
        floatIntensity={5 * rate}
    >
        <Threlte.Mesh 
            {visable} 
            {geometry} 
            in={bounce}
            material={material}
            interactive
            on:click={handleClick}
        ></Threlte.Mesh>
    </Float>
</Threlte.Group>