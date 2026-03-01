<!--
  DoughnutChart.svelte - Native Svelte 5 SVG Doughnut Chart
  Zero-dependency, fully reactive.
-->
<script lang="ts">
    import { onMount } from "svelte";

    export interface DoughnutDataset {
        label: string;
        value: number;
        color: string;
    }

    interface Props {
        data: DoughnutDataset[];
        size?: number;
        thickness?: number; // Donut ring thickness (0-100)
        showLegend?: boolean;
        cutout?: number; // Internal radius percentage (0-100)
    }

    let {
        data = [],
        size = 240,
        thickness = 40,
        showLegend = true,
        cutout = 60,
    }: Props = $props();

    let hoveredIndex = $state<number | null>(null);

    // Math derivations
    let total = $derived(data.reduce((sum, d) => sum + d.value, 0) || 1);

    // We map the values into SVG Path pie slices
    let slices = $derived.by(() => {
        let currentAngle = -90; // Start at top (12 o'clock)
        const cw = size / 2;
        const ch = size / 2;
        const radius = size / 2;
        const innerRadius = (size / 2) * (cutout / 100);

        return data.map((item, index) => {
            const angle = (item.value / total) * 360;

            // Calculate start point
            const startRad = (currentAngle * Math.PI) / 180;
            const x1 = cw + radius * Math.cos(startRad);
            const y1 = ch + radius * Math.sin(startRad);

            const inX1 = cw + innerRadius * Math.cos(startRad);
            const inY1 = ch + innerRadius * Math.sin(startRad);

            // End point
            const endAngle = currentAngle + angle;
            const endRad = (endAngle * Math.PI) / 180;
            const x2 = cw + radius * Math.cos(endRad);
            const y2 = ch + radius * Math.sin(endRad);

            const inX2 = cw + innerRadius * Math.cos(endRad);
            const inY2 = ch + innerRadius * Math.sin(endRad);

            const largeArc = angle > 180 ? 1 : 0;

            // Draw outer arc, line to inner, inner arc (reverse), line to outer
            const pathData = `
        M ${x1} ${y1}
        A ${radius} ${radius} 0 ${largeArc} 1 ${x2} ${y2}
        L ${inX2} ${inY2}
        A ${innerRadius} ${innerRadius} 0 ${largeArc} 0 ${inX1} ${inY1}
        Z
      `;

            currentAngle += angle;

            return {
                ...item,
                pathData,
                percentage: ((item.value / total) * 100).toFixed(1),
            };
        });
    });
</script>

<div class="doughnut-container flex flex-col items-center gap-6">
    <!-- Chart -->
    <div class="relative" style="width: {size}px; height: {size}px;">
        {#if data.length > 0}
            <svg
                width="100%"
                height="100%"
                viewBox="0 0 {size} {size}"
                class="transform -rotate-90"
            >
                {#each slices as slice, i}
                    <!-- svelte-ignore a11y_mouse_events_have_key_events -->
                    <!-- svelte-ignore a11y_no_static_element_interactions -->
                    <path
                        d={slice.pathData}
                        fill={slice.color}
                        class="transition-all duration-300 ease-in-out cursor-pointer origin-center"
                        style="transform: scale({hoveredIndex === i
                            ? 1.05
                            : 1});"
                        stroke="#0a0f1c"
                        stroke-width="2"
                        onmouseover={() => (hoveredIndex = i)}
                        onmouseleave={() => (hoveredIndex = null)}
                    >
                        <title
                            >{slice.label}: {slice.value} ({slice.percentage}%)</title
                        >
                    </path>
                {/each}
            </svg>

            <!-- Center Text (Total or Hovered) -->
            <div
                class="absolute inset-0 flex flex-col items-center justify-center pointer-events-none"
            >
                {#if hoveredIndex !== null && slices[hoveredIndex]}
                    <span
                        class="text-2xl font-bold text-white transition-opacity"
                        >{slices[hoveredIndex].percentage}%</span
                    >
                    <span class="text-xs text-gray-400"
                        >{slices[hoveredIndex].label}</span
                    >
                {:else}
                    <span
                        class="text-2xl font-bold text-white transition-opacity"
                        >{total}</span
                    >
                    <span class="text-xs text-gray-400">Total</span>
                {/if}
            </div>
        {:else}
            <div class="absolute inset-0 flex items-center justify-center">
                <!-- i18n -->
                <span class="text-gray-500 text-sm">Sem Dados</span>
            </div>
        {/if}
    </div>

    <!-- Legend -->
    {#if showLegend && data.length > 0}
        <div
            class="flex flex-wrap items-center justify-center gap-4 w-full px-4"
        >
            {#each slices as slice, i}
                <button
                    class="flex items-center gap-2 text-sm transition-opacity {hoveredIndex !==
                        null && hoveredIndex !== i
                        ? 'opacity-50'
                        : 'opacity-100'}"
                    onmouseenter={() => (hoveredIndex = i)}
                    onmouseleave={() => (hoveredIndex = null)}
                    onclick={() =>
                        (hoveredIndex = hoveredIndex === i ? null : i)}
                >
                    <span
                        class="w-3 h-3 rounded-full"
                        style="background-color: {slice.color}"
                    ></span>
                    <span class="text-gray-300 capitalize">{slice.label}</span>
                    <span class="text-gray-500 font-medium ml-1"
                        >({slice.percentage}%)</span
                    >
                </button>
            {/each}
        </div>
    {/if}
</div>

<style>
    .doughnut-container {
        width: 100%;
    }
</style>
