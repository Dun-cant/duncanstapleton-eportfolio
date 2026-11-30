<script lang='ts'>
    import { T as Threlte, useTask } from "@threlte/core";
    import * as THREE from 'three';
    import Geometry from './slices/Hero/Geometry.svelte';
    import { ContactShadows, Environment, interactivity, transitions } from '@threlte/extras';

    interactivity();
    transitions();

    const radius = 3.8;
    const planeTilt = THREE.MathUtils.degToRad(-36);
    const planeYaw = THREE.MathUtils.degToRad(-30);

    const shapeGeometries = [
        new THREE.IcosahedronGeometry(0.65),
        new THREE.DodecahedronGeometry(0.7),
        new THREE.OctahedronGeometry(0.75),
        new THREE.TetrahedronGeometry(0.75),
        new THREE.ConeGeometry(0.65, 1.3, 6)
    ];

    const shapeColors = [
        0xf29b38,
        0xe63946,
        0xa77bd8,
        0x268c8c,
        0x68b58b
    ];

    const shapeDestinations = [
        '/about',
        '/education',
        '/experience',
        '/projects-research',
        '/writing-ideas'
    ];

    const circleShapes = Array.from({ length: 10 }, (_, index) => {
        const angle = (index / 10) * Math.PI * 2;

        return {
            position: [
                Math.cos(angle) * radius,
                Math.sin(angle) * radius,
                0
            ] as [number, number, number],
            geometry: shapeGeometries[index % shapeGeometries.length],
            color: shapeColors[index % shapeColors.length]
        };
    });

    function scalePosition(position: [number, number, number]): [number, number, number] {
        return [position[0] / 2, position[1] / 2, position[2] / 2];
    }

    let circleRotation = 0;

    useTask((delta) => {
        circleRotation += delta * 0.12;
    });
</script>

<Threlte.PerspectiveCamera
    makeDefault
    position={[0,0,25]}
    aspect={1}
    fov={30}
    near={1}
    far={40}
/>

<Threlte.DirectionalLight position = {[0, 10, 30]} intensity={2}></Threlte.DirectionalLight>
<ContactShadows position={[0, -3.5, 0]} opacity={0.65} scale={40} blur={1} far={9} />

<Environment files="smallroom.hdr" path="/" format="hdr" />

<Threlte.Group rotation={[planeTilt, planeYaw, circleRotation]}>
    {#each circleShapes as shape, index}
        <Geometry
            position={scalePosition(shape.position)}
            rate={0.45 + (index % 5) * 0.05}
            geometry={shape.geometry}
            color={shape.color}
            destination={shapeDestinations[index % shapeDestinations.length]}
        />
    {/each}
</Threlte.Group>