<!--
  LineChart.svelte - Native Svelte 5 SVG Line Chart
  Zero-dependency, fully reactive. Allows multiple datasets.
-->
<script lang="ts">
    import { onMount } from "svelte";

    export interface Dataset {
        label: string;
        data: number[];
        color: string;
    }

    interface Props {
        labels: string[];
        datasets: Dataset[];
        height?: number;
        showGrid?: boolean;
        showPoints?: boolean;
        tension?: number; // 0 to 1 for bezier curves
    }

    let {
        labels = [],
        datasets = [],
        height = 240,
        showGrid = true,
        showPoints = true,
        tension = 0.3,
    }: Props = $props();

    let containerWidth = $state(0);
    let chartElement: HTMLElement;

    // ViewBox Constants
    const PADDING_TOP = 20;
    const PADDING_BOTTOM = 30;
    const PADDING_LEFT = 40;
    const PADDING_RIGHT = 10;

    // Derive scales
    let maxValue = $derived(
        Math.max(...datasets.flatMap((d) => d.data), 10) * 1.1, // Add 10% headroom
    );

    let graphWidth = $derived(
        Math.max(containerWidth - PADDING_LEFT - PADDING_RIGHT, 0),
    );
    let graphHeight = $derived(
        Math.max(height - PADDING_TOP - PADDING_BOTTOM, 0),
    );

    function getX(index: number) {
        if (labels.length <= 1) return PADDING_LEFT;
        return PADDING_LEFT + (index / (labels.length - 1)) * graphWidth;
    }

    function getY(value: number) {
        return PADDING_TOP + graphHeight - (value / maxValue) * graphHeight;
    }

    // Smooth SVG Path generation (Bezier approximation)
    function createSmoothPath(data: number[]) {
        if (data.length === 0) return "";
        if (data.length === 1) return `M ${getX(0)},${getY(data[0])}`;

        let path = `M ${getX(0)},${getY(data[0])}`;

        for (let i = 0; i < data.length - 1; i++) {
            const x0 = getX(i);
            const y0 = getY(data[i]);
            const x1 = getX(i + 1);
            const y1 = getY(data[i + 1]);

            if (tension === 0) {
                path += ` L ${x1},${y1}`;
            } else {
                const cp1x = x0 + (x1 - x0) * tension;
                const cp1y = y0;
                const cp2x = x1 - (x1 - x0) * tension;
                const cp2y = y1;
                path += ` C ${cp1x},${cp1y} ${cp2x},${cp2y} ${x1},${y1}`;
            }
        }
        return path;
    }

    // Generate Y-axis grid lines (5 steps)
    let yAxisTicks = $derived([
        maxValue,
        maxValue * 0.75,
        maxValue * 0.5,
        maxValue * 0.25,
        0,
    ]);

    // ResizeObserver for responsive SVG
    onMount(() => {
        if (!chartElement) return;
        const ro = new ResizeObserver((entries) => {
            containerWidth = entries[0].contentRect.width;
        });
        ro.observe(chartElement);
        return () => ro.disconnect();
    });
</script>

<div
    class="chart-container"
    bind:this={chartElement}
    style="height: {height}px;"
>
    {#if containerWidth > 0}
        <svg width="100%" height="100%" viewBox="0 0 {containerWidth} {height}">
            <!-- Grid & Y Axis Labels -->
            {#if showGrid}
                {#each yAxisTicks as tick}
                    {@const y = getY(tick)}
                    <line
                        x1={PADDING_LEFT}
                        y1={y}
                        x2={containerWidth - PADDING_RIGHT}
                        y2={y}
                        stroke="currentColor"
                        stroke-width="1"
                        class="text-white/10"
                        stroke-dasharray="4"
                    />
                    <text
                        x={PADDING_LEFT - 8}
                        y={y + 4}
                        text-anchor="end"
                        class="fill-gray-400 text-[11px]"
                    >
                        {Math.round(tick)}
                    </text>
                {/each}
            {/if}

            <!-- X Axis Labels (sparsify if too many) -->
            {#each labels as label, i}
                {@const x = getX(i)}
                <!-- Basic logic: show all if < 10, otherwise show every Nth -->
                {#if labels.length <= 14 || i % Math.ceil(labels.length / 7) === 0 || i === labels.length - 1}
                    <text
                        {x}
                        y={height - 8}
                        text-anchor="middle"
                        class="fill-gray-400 text-[11px]"
                    >
                        {label}
                    </text>
                {/if}
            {/each}

            <!-- Paths -->
            {#each datasets as dataset}
                {@const pathData = createSmoothPath(dataset.data)}
                <!-- Line -->
                {#if pathData}
                    <path
                        d={pathData}
                        fill="none"
                        stroke={dataset.color}
                        stroke-width="3"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                    />

                    <!-- Area Fill below the line -->
                    <path
                        d="{pathData} L {getX(
                            dataset.data.length - 1,
                        )},{height - PADDING_BOTTOM} L {getX(0)},{height -
                            PADDING_BOTTOM} Z"
                        fill="url(#gradient-{dataset.color.replace('#', '')})"
                        opacity="0.2"
                    />
                {/if}

                <defs>
                    <linearGradient
                        id="gradient-{dataset.color.replace('#', '')}"
                        x1="0"
                        y1="0"
                        x2="0"
                        y2="1"
                    >
                        <stop
                            offset="0%"
                            stop-color={dataset.color}
                            stop-opacity="0.8"
                        />
                        <stop
                            offset="100%"
                            stop-color={dataset.color}
                            stop-opacity="0"
                        />
                    </linearGradient>
                </defs>

                <!-- Points -->
                {#if showPoints}
                    {#each dataset.data as val, i}
                        <circle
                            cx={getX(i)}
                            cy={getY(val)}
                            r="4"
                            fill={dataset.color}
                            stroke="#0a0f1c"
                            stroke-width="2"
                            class="transition-all hover:r-6 cursor-pointer"
                        >
                            <title>{labels[i]}: {val}</title>
                        </circle>
                    {/each}
                {/if}
            {/each}
        </svg>
    {/if}
</div>

<style>
    .chart-container {
        width: 100%;
        position: relative;
        user-select: none;
    }
</style>
