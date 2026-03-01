<!--
  BarChart.svelte - Native Svelte 5 SVG Bar Chart
  Zero-dependency, fully reactive. Allows single/multiple datasets.
-->
<script lang="ts">
    import { onMount } from "svelte";
    import type { Dataset } from "./LineChart.svelte";

    interface Props {
        labels: string[];
        datasets: Dataset[];
        height?: number;
        showGrid?: boolean;
        barRadius?: number;
        stacked?: boolean;
        barWidthPercent?: number; // How much of the available segment width the bar takes (0.1 to 1.0)
    }

    let {
        labels = [],
        datasets = [],
        height = 240,
        showGrid = true,
        barRadius = 4,
        stacked = false,
        barWidthPercent = 0.6,
    }: Props = $props();

    let containerWidth = $state(0);
    let chartElement: HTMLElement;
    let hoveredBar = $state<{ datasetIndex: number; dataIndex: number } | null>(
        null,
    );

    // ViewBox Constants
    const PADDING_TOP = 20;
    const PADDING_BOTTOM = 30;
    const PADDING_LEFT = 40;
    const PADDING_RIGHT = 10;

    // Compute Scales
    let maxValue = $derived.by(() => {
        if (stacked && datasets.length > 0) {
            const sums = labels.map((_, i) =>
                datasets.reduce((sum, ds) => sum + (ds.data[i] || 0), 0),
            );
            return Math.max(...sums, 10) * 1.1;
        }
        const maxData = Math.max(...datasets.flatMap((d) => d.data), 10);
        return maxData * 1.1;
    });

    let graphWidth = $derived(
        Math.max(containerWidth - PADDING_LEFT - PADDING_RIGHT, 0),
    );
    let graphHeight = $derived(
        Math.max(height - PADDING_TOP - PADDING_BOTTOM, 0),
    );

    let xStep = $derived(labels.length > 0 ? graphWidth / labels.length : 0);

    // Calculate specific bar widths inside the segment
    let segmentTotalWidth = $derived(xStep * barWidthPercent);

    let barWidth = $derived.by(() => {
        if (stacked || datasets.length <= 1) return segmentTotalWidth;
        // Side by side bars
        return segmentTotalWidth / datasets.length - 2; // 2px gap between sibling bars
    });

    function getXOffset(datasetIndex: number) {
        if (stacked || datasets.length <= 1) return 0;
        // Calculate offset from center of segment
        const totalGroupWidth =
            barWidth * datasets.length + 2 * (datasets.length - 1);
        const startGroupX = -totalGroupWidth / 2;
        return startGroupX + datasetIndex * (barWidth + 2);
    }

    function getY(value: number) {
        if (maxValue === 0) return PADDING_TOP + graphHeight;
        return PADDING_TOP + graphHeight - (value / maxValue) * graphHeight;
    }

    function getBarHeight(value: number) {
        if (maxValue === 0) return 0;
        return (value / maxValue) * graphHeight;
    }

    // Precompute stacked Y bases for each column
    let stackedBases = $derived.by(() => {
        if (!stacked) return [];
        const bases: number[][] = [];
        for (let c = 0; c < labels.length; c++) {
            let currentY = PADDING_TOP + graphHeight;
            const colStack = [];
            for (const ds of datasets) {
                const val = ds.data[c] || 0;
                const h = getBarHeight(val);
                currentY -= h;
                colStack.push({ y: currentY, height: h });
            }
            bases.push(colStack);
        }
        return bases;
    });

    // Grid
    let yAxisTicks = $derived([
        maxValue,
        maxValue * 0.75,
        maxValue * 0.5,
        maxValue * 0.25,
        0,
    ]);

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
            <!-- Grid -->
            {#if showGrid}
                {#each yAxisTicks as tick}
                    {@const y = Math.max(getY(tick), PADDING_TOP)}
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

            <!-- X Axis Labels -->
            {#each labels as label, i}
                {@const xCenter = PADDING_LEFT + i * xStep + xStep / 2}
                {#if labels.length <= 14 || i % Math.ceil(labels.length / 7) === 0}
                    <text
                        x={xCenter}
                        y={height - 8}
                        text-anchor="middle"
                        class="fill-gray-400 text-[11px]"
                    >
                        {label}
                    </text>
                {/if}
            {/each}

            <!-- Bars -->
            {#each labels as _, colIndex}
                {@const xSegmentCenter =
                    PADDING_LEFT + colIndex * xStep + xStep / 2}

                {#each datasets as dataset, dsIndex}
                    {@const val = dataset.data[colIndex] || 0}

                    {#if val > 0}
                        <!-- svelte-ignore a11y_mouse_events_have_key_events -->
                        <!-- svelte-ignore a11y_no_static_element_interactions -->
                        <g
                            onmouseover={() =>
                                (hoveredBar = {
                                    datasetIndex: dsIndex,
                                    dataIndex: colIndex,
                                })}
                            onmouseleave={() => (hoveredBar = null)}
                            class="cursor-pointer transition-opacity"
                            style="opacity: {hoveredBar &&
                            (hoveredBar.datasetIndex !== dsIndex ||
                                hoveredBar.dataIndex !== colIndex)
                                ? 0.4
                                : 1};"
                        >
                            {#if stacked}
                                {@const stackBlock =
                                    stackedBases[colIndex][dsIndex]}
                                <!-- Stacked logic ignores X offsets -->
                                <rect
                                    x={xSegmentCenter - barWidth / 2}
                                    y={stackBlock.y}
                                    width={Math.max(barWidth, 2)}
                                    height={Math.max(stackBlock.height, 2)}
                                    fill={dataset.color}
                                    rx={dsIndex === datasets.length - 1
                                        ? barRadius
                                        : 0}
                                    ry={dsIndex === datasets.length - 1
                                        ? barRadius
                                        : 0}
                                >
                                    <title
                                        >{dataset.label}: {val} ({labels[
                                            colIndex
                                        ]})</title
                                    >
                                </rect>
                            {:else}
                                <!-- Side-by-side Logic -->
                                {@const barX =
                                    xSegmentCenter + getXOffset(dsIndex)}
                                {@const barY = getY(val)}
                                {@const barH = getBarHeight(val)}

                                <rect
                                    x={barX}
                                    y={barY}
                                    width={Math.max(barWidth, 2)}
                                    height={Math.max(barH, 2)}
                                    fill={dataset.color}
                                    rx={barRadius}
                                    ry={barRadius}
                                    class="transition-all duration-300"
                                >
                                    <title
                                        >{dataset.label}: {val} ({labels[
                                            colIndex
                                        ]})</title
                                    >
                                </rect>
                            {/if}
                        </g>
                    {/if}
                {/each}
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
