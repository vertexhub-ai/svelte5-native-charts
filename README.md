# 📊 Svelte 5 Native Charts

A zero-dependency, 100% SVG, and purely native charting library built exclusively for **Svelte 5 Runes**. 

Ditch legacy wrapper libraries (like Chart.js, Recharts, or ApexCharts) that inject hundreds of kilobytes into your payload. This library relies purely on Svelte 5's reactivity model (`$props`, `$derived`) to geometrically map your data directly into lightweight, server-side renderable SVGs.

## 🚀 Features

* **Svelte 5 Runes Only:** Fully embraces the new reactivity model.
* **Zero Dependencies:** No hidden math or rendering engines. It's just Svelte and SVG.
* **Tiny Footprint:** Single-file components that bundle down to kilobytes.
* **Server-Side Rendering (SSR) Ready:** The charts are purely deterministic HTML/SVG, so they render perfectly on the server with zero layout shift (CLS).
* **Fully Responsive:** Scales automatically to its container.
* **Typescript Ready:** Exported properties are fully typed.

## 📦 Installation

```bash
npm install svelte5-native-charts
# or 
bun add svelte5-native-charts
# or 
pnpm add svelte5-native-charts
```

## 🛠 Usage

### BarChart

```svelte
<script lang="ts">
  import { BarChart } from 'svelte5-native-charts';
  
  const myData = [
    { label: 'Jan', value: 120, formatOptions: { prefix: '$' } },
    { label: 'Feb', value: 250, formatOptions: { prefix: '$' } }
  ];
</script>

<div style="height: 300px;">
  <BarChart data={myData} showGrid={true} color="#3b82f6" />
</div>
```

### DoughnutChart

```svelte
<script lang="ts">
  import { DoughnutChart } from 'svelte5-native-charts';
  
  const myDistribution = [
    { label: 'Desktop', value: 60, color: '#3b82f6' },
    { label: 'Mobile', value: 30, color: '#10b981' },
    { label: 'Tablet', value: 10, color: '#f59e0b' }
  ];
</script>

<div style="height: 250px;">
  <DoughnutChart data={myDistribution} holeSize={0.65} showLegend={true} />
</div>
```

### LineChart

```svelte
<script lang="ts">
  import { LineChart } from 'svelte5-native-charts';
  
  const myTimeline = [
    { label: 'Week 1', value: 10 },
    { label: 'Week 2', value: 25 },
    { label: 'Week 3', value: 45 }
  ];
</script>

<div style="height: 300px;">
  <LineChart data={myTimeline} smooth={true} />
</div>
```

## 🤝 Contributing
Since Svelte 5 is new, we'd love community PRs adding more chart primitives (Radars, Scatters) using the exact same Zero-Dependency SVG philosophy. 

Built with passion and pure Svelte 5 magic. 🧙‍♂️
