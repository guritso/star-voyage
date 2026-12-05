<script lang="ts">
    import SpaceCanvas from '#lib/components/canvas/SpaceCanvas.svelte';
    import { loadAllStars } from '#lib/stars.ts';
    import { browser } from '$app/env';

    // Load stars only in browser (client-side) to avoid SSR issues
    if (browser) {
        loadAllStars();
    }
</script>

<SpaceCanvas />
