---
layout: "post"
title: "The Effectiveness Of rr Chaos Mode: A Chromium Case Study"
date: "2026-12-14 1:00:00 +1200"
permalink: "/2026/12/effectiveness-of-rr-chaos-mode.html"
---

[rr chaos mode](https://robert.ocallahan.org/2016/02/introducing-rr-chaos-mode.html) lets you record and replay program executions with somewhat cleverly randomized scheduling and memory allocation to try to make rare bugs reproduce more frequently. I recently did an experiment to measure the effectiveness of rr chaos mode on a set of Chromium flaky tests and I think the results are interesting: it worked.

The full methodology is below but basically I spent 640 vCPU hours running several hundred Chromium flaky tests, with rr and without rr, and got these results:

<style>
table, tr { border: 1px solid black; width: 100%; text-align: left; }
</style>

|   |no-rr |rr |
|---|-------|----|
|Runs per test|477|56|
|Total tests with a successful reproduction|147|**239**|
|Number of tests reproduced by this mode only|26|**118**|

So in this experiment, with its fixed compute budget, using rr chaos mode is significantly more effective at reproducing failures than running them normally. This is in spite of the fact that recording with rr chaos mode was 8x slower on average so it does many fewer test runs. (rr overhead isn't normally this high, but overhead on short-lived multiprocess tests is high, and only getting one vCPU means it doesn't benefit from using extra cores to compress the recording.)

<style>
body {
  --surface: #ffffff; --text: #191919; --text-2: #666666;
  --grid: #ebebeb; --axis: #bdbdbd;
  --s1: #257de0; --s2: #f47230;
}
svg { width: 100%; height: auto; display: block; overflow: visible;
  color-scheme: light;
}
.grid { stroke: var(--grid); stroke-width: 1; }
.axis { stroke: var(--axis); stroke-width: 1; }
.brk { stroke: var(--text-2); stroke-width: 1.5; }
.tick, .note { fill: var(--text-2); font-size: 12px; }
.label { fill: var(--text-2); font-size: 13px; }
.direct { fill: var(--text); font-size: 12px; font-weight: 600; }
.dot { fill: var(--s1); fill-opacity: .55; }
.dot:hover { fill-opacity: .9; }
.line { fill: none; stroke-width: 2; stroke-linejoin: round; }
.line.s1 { stroke: var(--s1); } .line.s2 { stroke: var(--s2); }
.hoverdot { stroke: var(--surface); stroke-width: 2; }
.hoverdot.s1 { fill: var(--s1); } .hoverdot.s2 { fill: var(--s2); }
.cross { stroke: var(--axis); stroke-width: 1; }
.legend { display: flex; gap: 16px; margin: 0 0 8px; color: var(--text-2); font-size: 13px; }
.legend i { display: inline-block; width: 14px; height: 3px; border-radius: 2px;
            vertical-align: middle; margin-right: 6px; }
 #tip { position: fixed; pointer-events: none; display: none; white-space: pre;
       background: var(--surface); color: var(--text); border: 1px solid var(--axis);
       border-radius: 6px; padding: 6px 8px; font-size: 12px;
       box-shadow: 0 2px 8px rgba(0,0,0,.15); }
</style>

This (AI-assisted) chart shows that if we ran the tests serially, the number of tests that we'd have interesting reproductions for over time.

<div class="legend"><span><i style="background:var(--s1)"></i>no-rr</span><span><i style="background:var(--s2)"></i>rr</span></div>
<svg id="c2" viewBox="0 0 720 520" role="img" aria-labelledby="c2t"><line class="grid" x1="64.0" x2="696.0" y1="464.0" y2="464.0"/>
<text class="tick" x="56.0" y="464.0" text-anchor="end" dominant-baseline="middle">0</text>
<line class="grid" x1="64.0" x2="696.0" y1="375.2" y2="375.2"/>
<text class="tick" x="56.0" y="375.2" text-anchor="end" dominant-baseline="middle">50</text>
<line class="grid" x1="64.0" x2="696.0" y1="286.4" y2="286.4"/>
<text class="tick" x="56.0" y="286.4" text-anchor="end" dominant-baseline="middle">100</text>
<line class="grid" x1="64.0" x2="696.0" y1="197.6" y2="197.6"/>
<text class="tick" x="56.0" y="197.6" text-anchor="end" dominant-baseline="middle">150</text>
<line class="grid" x1="64.0" x2="696.0" y1="108.8" y2="108.8"/>
<text class="tick" x="56.0" y="108.8" text-anchor="end" dominant-baseline="middle">200</text>
<line class="grid" x1="64.0" x2="696.0" y1="20.0" y2="20.0"/>
<text class="tick" x="56.0" y="20.0" text-anchor="end" dominant-baseline="middle">250</text>
<line class="axis" x1="64.0" x2="64.0" y1="464.0" y2="469.0"/>
<text class="tick" x="64.0" y="484.0" text-anchor="middle">0</text>
<line class="axis" x1="154.3" x2="154.3" y1="464.0" y2="469.0"/>
<text class="tick" x="154.3" y="484.0" text-anchor="middle">100</text>
<line class="axis" x1="244.6" x2="244.6" y1="464.0" y2="469.0"/>
<text class="tick" x="244.6" y="484.0" text-anchor="middle">200</text>
<line class="axis" x1="334.9" x2="334.9" y1="464.0" y2="469.0"/>
<text class="tick" x="334.9" y="484.0" text-anchor="middle">300</text>
<line class="axis" x1="425.1" x2="425.1" y1="464.0" y2="469.0"/>
<text class="tick" x="425.1" y="484.0" text-anchor="middle">400</text>
<line class="axis" x1="515.4" x2="515.4" y1="464.0" y2="469.0"/>
<text class="tick" x="515.4" y="484.0" text-anchor="middle">500</text>
<line class="axis" x1="605.7" x2="605.7" y1="464.0" y2="469.0"/>
<text class="tick" x="605.7" y="484.0" text-anchor="middle">600</text>
<line class="axis" x1="696.0" x2="696.0" y1="464.0" y2="469.0"/>
<text class="tick" x="696.0" y="484.0" text-anchor="middle">700</text>
<line class="axis" x1="64.0" x2="696.0" y1="464.0" y2="464.0"/>
<text class="label" x="380.0" y="508.0" text-anchor="middle">time (hours)</text>
<text class="label" transform="translate(16 242.0) rotate(-90)" text-anchor="middle">number of test failures reproduced</text>
<path class="line s1" d="M64.00 464.00 H64.09 V462.22 H64.39 V460.45 H64.45 V458.67 H64.54 V456.90 H64.67 V455.12 H64.68 V453.34 H64.92 V451.57 H64.92 V449.79 H64.94 V448.02 H65.10 V446.24 H65.10 V444.46 H65.10 V442.69 H65.12 V440.91 H65.14 V439.14 H65.21 V437.36 H65.27 V435.58 H65.34 V433.81 H65.48 V432.03 H65.50 V430.26 H65.53 V428.48 H65.55 V426.70 H65.65 V424.93 H65.66 V423.15 H65.69 V421.38 H65.70 V419.60 H65.75 V417.82 H66.47 V416.05 H66.73 V414.27 H66.75 V412.50 H66.89 V410.72 H66.92 V408.94 H67.59 V407.17 H68.83 V405.39 H69.03 V403.62 H69.54 V401.84 H69.78 V400.06 H70.07 V398.29 H70.25 V396.51 H70.33 V394.74 H70.41 V392.96 H70.46 V391.18 H70.52 V389.41 H70.58 V387.63 H71.37 V385.86 H71.39 V384.08 H71.67 V382.30 H71.74 V380.53 H71.78 V378.75 H71.87 V376.98 H72.46 V375.20 H72.71 V373.42 H72.91 V371.65 H72.93 V369.87 H73.03 V368.10 H73.23 V366.32 H73.61 V364.54 H73.83 V362.77 H73.84 V360.99 H73.87 V359.22 H73.97 V357.44 H74.41 V355.66 H74.55 V353.89 H74.60 V352.11 H75.02 V350.34 H75.04 V348.56 H75.45 V346.78 H75.55 V345.01 H76.04 V343.23 H76.27 V341.46 H76.37 V339.68 H77.57 V337.90 H77.65 V336.13 H78.27 V334.35 H79.31 V332.58 H79.37 V330.80 H80.40 V329.02 H80.42 V327.25 H80.62 V325.47 H81.10 V323.70 H82.89 V321.92 H83.32 V320.14 H84.00 V318.37 H84.93 V316.59 H85.33 V314.82 H88.86 V313.04 H90.25 V311.26 H90.70 V309.49 H91.21 V307.71 H92.26 V305.94 H96.06 V304.16 H98.16 V302.38 H99.92 V300.61 H104.65 V298.83 H104.71 V297.06 H105.40 V295.28 H106.78 V293.50 H107.89 V291.73 H108.33 V289.95 H109.18 V288.18 H117.60 V286.40 H119.62 V284.62 H121.98 V282.85 H124.31 V281.07 H125.41 V279.30 H134.50 V277.52 H136.76 V275.74 H136.90 V273.97 H150.73 V272.19 H185.23 V270.42 H208.03 V268.64 H209.44 V266.86 H217.70 V265.09 H219.58 V263.31 H221.75 V261.54 H222.47 V259.76 H224.04 V257.98 H225.14 V256.21 H232.93 V254.43 H234.73 V252.66 H248.14 V250.88 H249.72 V249.10 H265.84 V247.33 H267.82 V245.55 H274.49 V243.78 H275.48 V242.00 H297.58 V240.22 H316.90 V238.45 H361.31 V236.67 H371.96 V234.90 H376.52 V233.12 H387.83 V231.34 H398.17 V229.57 H417.25 V227.79 H433.95 V226.02 H446.21 V224.24 H450.37 V222.46 H462.00 V220.69 H474.66 V218.91 H506.55 V217.14 H508.72 V215.36 H512.34 V213.58 H518.99 V211.81 H545.39 V210.03 H554.18 V208.26 H570.97 V206.48 H589.62 V204.70 H606.53 V202.93 H635.28 V202.93"/>
<text class="direct" x="631.3" y="194.9" text-anchor="end">no-rr: 147</text>
<path class="line s2" d="M64.00 464.00 H65.40 V462.22 H66.22 V460.45 H66.57 V458.67 H67.16 V456.90 H67.37 V455.12 H67.52 V453.34 H67.79 V451.57 H68.02 V449.79 H68.03 V448.02 H68.16 V446.24 H68.92 V444.46 H69.18 V442.69 H69.34 V440.91 H69.58 V439.14 H69.59 V437.36 H70.00 V435.58 H70.08 V433.81 H70.19 V432.03 H70.23 V430.26 H70.61 V428.48 H70.63 V426.70 H70.77 V424.93 H70.83 V423.15 H70.87 V421.38 H70.92 V419.60 H71.01 V417.82 H71.03 V416.05 H71.22 V414.27 H71.80 V412.50 H72.00 V410.72 H72.75 V408.94 H72.97 V407.17 H73.05 V405.39 H73.74 V403.62 H73.78 V401.84 H73.81 V400.06 H73.86 V398.29 H74.04 V396.51 H74.13 V394.74 H74.56 V392.96 H74.59 V391.18 H74.68 V389.41 H75.52 V387.63 H75.95 V385.86 H76.16 V384.08 H77.36 V382.30 H78.03 V380.53 H78.58 V378.75 H79.98 V376.98 H80.38 V375.20 H81.24 V373.42 H82.45 V371.65 H82.64 V369.87 H83.77 V368.10 H84.07 V366.32 H84.68 V364.54 H85.23 V362.77 H85.39 V360.99 H86.49 V359.22 H87.06 V357.44 H87.88 V355.66 H87.94 V353.89 H88.57 V352.11 H88.73 V350.34 H90.07 V348.56 H90.38 V346.78 H90.45 V345.01 H90.55 V343.23 H91.17 V341.46 H92.01 V339.68 H96.56 V337.90 H97.57 V336.13 H97.99 V334.35 H98.32 V332.58 H98.66 V330.80 H99.84 V329.02 H101.68 V327.25 H103.52 V325.47 H104.38 V323.70 H104.84 V321.92 H105.24 V320.14 H105.45 V318.37 H105.93 V316.59 H106.03 V314.82 H106.71 V313.04 H108.46 V311.26 H108.80 V309.49 H109.32 V307.71 H110.96 V305.94 H111.07 V304.16 H111.08 V302.38 H111.17 V300.61 H112.10 V298.83 H113.62 V297.06 H113.90 V295.28 H115.42 V293.50 H116.23 V291.73 H116.47 V289.95 H116.49 V288.18 H116.67 V286.40 H117.54 V284.62 H117.60 V282.85 H118.08 V281.07 H118.18 V279.30 H119.39 V277.52 H121.62 V275.74 H122.37 V273.97 H122.62 V272.19 H124.23 V270.42 H125.14 V268.64 H125.41 V266.86 H128.74 V265.09 H130.57 V263.31 H132.60 V261.54 H133.08 V259.76 H134.94 V257.98 H135.84 V256.21 H137.55 V254.43 H140.34 V252.66 H141.36 V250.88 H142.65 V249.10 H148.11 V247.33 H150.54 V245.55 H150.86 V243.78 H151.56 V242.00 H153.54 V240.22 H153.68 V238.45 H154.07 V236.67 H156.00 V234.90 H157.74 V233.12 H158.63 V231.34 H158.70 V229.57 H161.49 V227.79 H163.54 V226.02 H164.64 V224.24 H165.23 V222.46 H167.12 V220.69 H167.79 V218.91 H168.10 V217.14 H170.39 V215.36 H170.89 V213.58 H175.72 V211.81 H183.05 V210.03 H183.15 V208.26 H185.85 V206.48 H188.04 V204.70 H189.94 V202.93 H192.07 V201.15 H192.79 V199.38 H192.90 V197.60 H199.56 V195.82 H199.63 V194.05 H200.50 V192.27 H200.80 V190.50 H201.44 V188.72 H201.78 V186.94 H203.91 V185.17 H204.16 V183.39 H204.32 V181.62 H205.59 V179.84 H206.36 V178.06 H211.18 V176.29 H212.22 V174.51 H214.69 V172.74 H218.04 V170.96 H218.23 V169.18 H218.27 V167.41 H221.71 V165.63 H224.07 V163.86 H227.53 V162.08 H232.75 V160.30 H233.34 V158.53 H236.75 V156.75 H241.45 V154.98 H246.13 V153.20 H248.72 V151.42 H249.84 V149.65 H250.40 V147.87 H251.90 V146.10 H258.57 V144.32 H261.22 V142.54 H269.19 V140.77 H271.12 V138.99 H271.73 V137.22 H280.68 V135.44 H295.47 V133.66 H296.66 V131.89 H298.57 V130.11 H303.22 V128.34 H303.73 V126.56 H305.82 V124.78 H306.27 V123.01 H309.70 V121.23 H310.83 V119.46 H312.61 V117.68 H314.39 V115.90 H316.74 V114.13 H323.10 V112.35 H323.43 V110.58 H330.66 V108.80 H333.15 V107.02 H347.74 V105.25 H366.63 V103.47 H368.34 V101.70 H368.69 V99.92 H370.26 V98.14 H381.28 V96.37 H381.84 V94.59 H396.21 V92.82 H398.43 V91.04 H400.07 V89.26 H405.16 V87.49 H426.26 V85.71 H427.37 V83.94 H430.03 V82.16 H438.96 V80.38 H449.80 V78.61 H456.39 V76.83 H460.06 V75.06 H472.30 V73.28 H475.57 V71.50 H475.84 V69.73 H481.44 V67.95 H485.84 V66.18 H489.40 V64.40 H494.17 V62.62 H494.32 V60.85 H495.52 V59.07 H504.43 V57.30 H516.96 V55.52 H517.60 V53.74 H518.49 V51.97 H528.74 V50.19 H584.04 V48.42 H598.74 V46.64 H600.74 V44.86 H603.70 V43.09 H620.76 V41.31 H623.84 V39.54 H632.92 V39.54"/>
<text class="direct" x="628.9" y="31.5" text-anchor="end">rr: 239</text>
<g id="cross" visibility="hidden"><line class="cross" y1="20.0" y2="464.0"/><circle class="hoverdot s1" r="4"/><circle class="hoverdot s2" r="4"/></g>
<rect id="hit" x="64.0" y="20.0" width="632.0" height="444.0" fill="transparent"/></svg>

Normal execution initially reproduces bugs faster than under rr chaos mode, but pretty soon (around 60 vCPU-hours) rr chaos mode overtakes it. Neither approach seems to have leveled out yet.
 
The next chart plots the reproduction rate (number of successful reproductions / number of runs) for rr vs no-rr. Each dot represents a set of tests, with the size of the dot roughly proportional to the number of tests.

<svg viewBox="0 0 720 520" role="img" aria-labelledby="c1t"><line class="grid" x1="64.0" x2="696.0" y1="454.0" y2="454.0"/>
<text class="tick" x="56.0" y="454.0" text-anchor="end" dominant-baseline="middle">0%</text>
<line class="grid" x1="74.0" x2="74.0" y1="20.0" y2="464.0"/>
<text class="tick" x="74.0" y="484.0" text-anchor="middle">0%</text>
<line class="grid" x1="64.0" x2="696.0" y1="412.0" y2="412.0"/>
<text class="tick" x="56.0" y="412.0" text-anchor="end" dominant-baseline="middle">0.1%</text>
<line class="grid" x1="116.0" x2="116.0" y1="20.0" y2="464.0"/>
<text class="tick" x="116.0" y="484.0" text-anchor="middle">0.1%</text>
<line class="grid" x1="64.0" x2="696.0" y1="372.7" y2="372.7"/>
<text class="tick" x="56.0" y="372.7" text-anchor="end" dominant-baseline="middle">0.2%</text>
<line class="grid" x1="174.2" x2="174.2" y1="20.0" y2="464.0"/>
<text class="tick" x="174.2" y="484.0" text-anchor="middle">0.2%</text>
<line class="grid" x1="64.0" x2="696.0" y1="320.7" y2="320.7"/>
<text class="tick" x="56.0" y="320.7" text-anchor="end" dominant-baseline="middle">0.5%</text>
<line class="grid" x1="251.1" x2="251.1" y1="20.0" y2="464.0"/>
<text class="tick" x="251.1" y="484.0" text-anchor="middle">0.5%</text>
<line class="grid" x1="64.0" x2="696.0" y1="281.3" y2="281.3"/>
<text class="tick" x="56.0" y="281.3" text-anchor="end" dominant-baseline="middle">1%</text>
<line class="grid" x1="309.3" x2="309.3" y1="20.0" y2="464.0"/>
<text class="tick" x="309.3" y="484.0" text-anchor="middle">1%</text>
<line class="grid" x1="64.0" x2="696.0" y1="242.0" y2="242.0"/>
<text class="tick" x="56.0" y="242.0" text-anchor="end" dominant-baseline="middle">2%</text>
<line class="grid" x1="367.5" x2="367.5" y1="20.0" y2="464.0"/>
<text class="tick" x="367.5" y="484.0" text-anchor="middle">2%</text>
<line class="grid" x1="64.0" x2="696.0" y1="190.0" y2="190.0"/>
<text class="tick" x="56.0" y="190.0" text-anchor="end" dominant-baseline="middle">5%</text>
<line class="grid" x1="444.5" x2="444.5" y1="20.0" y2="464.0"/>
<text class="tick" x="444.5" y="484.0" text-anchor="middle">5%</text>
<line class="grid" x1="64.0" x2="696.0" y1="150.7" y2="150.7"/>
<text class="tick" x="56.0" y="150.7" text-anchor="end" dominant-baseline="middle">10%</text>
<line class="grid" x1="502.7" x2="502.7" y1="20.0" y2="464.0"/>
<text class="tick" x="502.7" y="484.0" text-anchor="middle">10%</text>
<line class="grid" x1="64.0" x2="696.0" y1="111.3" y2="111.3"/>
<text class="tick" x="56.0" y="111.3" text-anchor="end" dominant-baseline="middle">20%</text>
<line class="grid" x1="560.9" x2="560.9" y1="20.0" y2="464.0"/>
<text class="tick" x="560.9" y="484.0" text-anchor="middle">20%</text>
<line class="grid" x1="64.0" x2="696.0" y1="59.3" y2="59.3"/>
<text class="tick" x="56.0" y="59.3" text-anchor="end" dominant-baseline="middle">50%</text>
<line class="grid" x1="637.8" x2="637.8" y1="20.0" y2="464.0"/>
<text class="tick" x="637.8" y="484.0" text-anchor="middle">50%</text>
<line class="grid" x1="64.0" x2="696.0" y1="20.0" y2="20.0"/>
<text class="tick" x="56.0" y="20.0" text-anchor="end" dominant-baseline="middle">100%</text>
<line class="grid" x1="696.0" x2="696.0" y1="20.0" y2="464.0"/>
<text class="tick" x="696.0" y="484.0" text-anchor="middle">100%</text>
<line class="axis" x1="64.0" x2="696.0" y1="464.0" y2="464.0"/>
<line class="axis" x1="64.0" x2="64.0" y1="20.0" y2="464.0"/>
<line class="brk" x1="102.0" y1="469.0" x2="108.0" y2="459.0"/>
<line class="brk" x1="59.0" y1="420.0" x2="69.0" y2="414.0"/>
<line class="brk" x1="108.0" y1="469.0" x2="114.0" y2="459.0"/>
<line class="brk" x1="59.0" y1="426.0" x2="69.0" y2="420.0"/>
<text class="label" x="380.0" y="508.0" text-anchor="middle">rr chaos mode failure rate (log scale)</text>
<text class="label" transform="translate(16 242.0) rotate(-90)" text-anchor="middle">no-rr failure rate (log scale)</text>
<circle class="dot" cx="358.0" cy="454.0" r="22.0" data-tip="41 tests
rr 1.79%, no-rr 0%"><title>41 tests
rr 1.79%, no-rr 0%</title></circle>
<circle class="dot" cx="416.2" cy="454.0" r="15.0" data-tip="19 tests
rr 3.57%, no-rr 0%"><title>19 tests
rr 3.57%, no-rr 0%</title></circle>
<circle class="dot" cx="474.4" cy="454.0" r="10.3" data-tip="9 tests
rr 7.14%, no-rr 0%"><title>9 tests
rr 7.14%, no-rr 0%</title></circle>
<circle class="dot" cx="450.3" cy="454.0" r="9.1" data-tip="7 tests
rr 5.36%, no-rr 0%"><title>7 tests
rr 5.36%, no-rr 0%</title></circle>
<circle class="dot" cx="508.5" cy="454.0" r="7.7" data-tip="5 tests
rr 10.7%, no-rr 0%"><title>5 tests
rr 10.7%, no-rr 0%</title></circle>
<circle class="dot" cx="493.2" cy="454.0" r="7.7" data-tip="5 tests
rr 8.93%, no-rr 0%"><title>5 tests
rr 8.93%, no-rr 0%</title></circle>
<circle class="dot" cx="74.0" cy="370.0" r="6.9" data-tip="4 tests
rr 0%, no-rr 0.21%"><title>4 tests
rr 0%, no-rr 0.21%</title></circle>
<circle class="dot" cx="532.6" cy="454.0" r="6.0" data-tip="3 tests
rr 14.3%, no-rr 0%"><title>3 tests
rr 14.3%, no-rr 0%</title></circle>
<circle class="dot" cx="532.6" cy="307.6" r="6.0" data-tip="3 tests
rr 14.3%, no-rr 0.629%"><title>3 tests
rr 14.3%, no-rr 0.629%</title></circle>
<circle class="dot" cx="450.3" cy="330.7" r="6.0" data-tip="3 tests
rr 5.36%, no-rr 0.419%"><title>3 tests
rr 5.36%, no-rr 0.419%</title></circle>
<circle class="dot" cx="358.0" cy="330.7" r="6.0" data-tip="3 tests
rr 1.79%, no-rr 0.419%"><title>3 tests
rr 1.79%, no-rr 0.419%</title></circle>
<circle class="dot" cx="74.0" cy="268.3" r="6.0" data-tip="3 tests
rr 0%, no-rr 1.26%"><title>3 tests
rr 0%, no-rr 1.26%</title></circle>
<circle class="dot" cx="74.0" cy="330.7" r="6.0" data-tip="3 tests
rr 0%, no-rr 0.419%"><title>3 tests
rr 0%, no-rr 0.419%</title></circle>
<circle class="dot" cx="573.4" cy="454.0" r="6.0" data-tip="3 tests
rr 23.2%, no-rr 0%"><title>3 tests
rr 23.2%, no-rr 0%</title></circle>
<circle class="dot" cx="542.5" cy="454.0" r="6.0" data-tip="3 tests
rr 16.1%, no-rr 0%"><title>3 tests
rr 16.1%, no-rr 0%</title></circle>
<circle class="dot" cx="551.4" cy="454.0" r="6.0" data-tip="3 tests
rr 17.9%, no-rr 0%"><title>3 tests
rr 17.9%, no-rr 0%</title></circle>
<circle class="dot" cx="416.2" cy="370.0" r="6.0" data-tip="3 tests
rr 3.57%, no-rr 0.21%"><title>3 tests
rr 3.57%, no-rr 0.21%</title></circle>
<circle class="dot" cx="358.0" cy="209.2" r="4.9" data-tip="2 tests
rr 1.79%, no-rr 3.56%"><title>2 tests
rr 1.79%, no-rr 3.56%</title></circle>
<circle class="dot" cx="579.6" cy="454.0" r="4.9" data-tip="2 tests
rr 25%, no-rr 0%"><title>2 tests
rr 25%, no-rr 0%</title></circle>
<circle class="dot" cx="358.0" cy="370.0" r="4.9" data-tip="2 tests
rr 1.79%, no-rr 0.21%"><title>2 tests
rr 1.79%, no-rr 0.21%</title></circle>
<circle class="dot" cx="696.0" cy="370.0" r="4.9" data-tip="2 tests
rr 100%, no-rr 0.21%"><title>2 tests
rr 100%, no-rr 0.21%</title></circle>
<circle class="dot" cx="416.2" cy="291.3" r="4.9" data-tip="2 tests
rr 3.57%, no-rr 0.839%"><title>2 tests
rr 3.57%, no-rr 0.839%</title></circle>
<circle class="dot" cx="74.0" cy="278.7" r="4.9" data-tip="2 tests
rr 0%, no-rr 1.05%"><title>2 tests
rr 0%, no-rr 1.05%</title></circle>
<circle class="dot" cx="671.8" cy="454.0" r="4.9" data-tip="2 tests
rr 75%, no-rr 0%"><title>2 tests
rr 75%, no-rr 0%</title></circle>
<circle class="dot" cx="521.4" cy="454.0" r="4.9" data-tip="2 tests
rr 12.5%, no-rr 0%"><title>2 tests
rr 12.5%, no-rr 0%</title></circle>
<circle class="dot" cx="590.8" cy="259.6" r="4.9" data-tip="2 tests
rr 28.6%, no-rr 1.47%"><title>2 tests
rr 28.6%, no-rr 1.47%</title></circle>
<circle class="dot" cx="566.7" cy="454.0" r="4.9" data-tip="2 tests
rr 21.4%, no-rr 0%"><title>2 tests
rr 21.4%, no-rr 0%</title></circle>
<circle class="dot" cx="613.6" cy="454.0" r="4.9" data-tip="2 tests
rr 37.5%, no-rr 0%"><title>2 tests
rr 37.5%, no-rr 0%</title></circle>
<circle class="dot" cx="521.4" cy="370.0" r="3.4" data-tip="1 test
rr 12.5%, no-rr 0.21%"><title>1 test
rr 12.5%, no-rr 0.21%</title></circle>
<circle class="dot" cx="521.4" cy="20.0" r="3.4" data-tip="1 test
rr 12.5%, no-rr 100%"><title>1 test
rr 12.5%, no-rr 100%</title></circle>
<circle class="dot" cx="508.5" cy="100.7" r="3.4" data-tip="1 test
rr 10.7%, no-rr 24.1%"><title>1 test
rr 10.7%, no-rr 24.1%</title></circle>
<circle class="dot" cx="358.0" cy="233.9" r="3.4" data-tip="1 test
rr 1.79%, no-rr 2.31%"><title>1 test
rr 1.79%, no-rr 2.31%</title></circle>
<circle class="dot" cx="551.4" cy="75.6" r="3.4" data-tip="1 test
rr 17.9%, no-rr 37.5%"><title>1 test
rr 17.9%, no-rr 37.5%</title></circle>
<circle class="dot" cx="579.6" cy="370.0" r="3.4" data-tip="1 test
rr 25%, no-rr 0.21%"><title>1 test
rr 25%, no-rr 0.21%</title></circle>
<circle class="dot" cx="696.0" cy="162.1" r="3.4" data-tip="1 test
rr 100%, no-rr 8.18%"><title>1 test
rr 100%, no-rr 8.18%</title></circle>
<circle class="dot" cx="416.2" cy="175.1" r="3.4" data-tip="1 test
rr 3.57%, no-rr 6.5%"><title>1 test
rr 3.57%, no-rr 6.5%</title></circle>
<circle class="dot" cx="358.0" cy="216.3" r="3.4" data-tip="1 test
rr 1.79%, no-rr 3.14%"><title>1 test
rr 1.79%, no-rr 3.14%</title></circle>
<circle class="dot" cx="74.0" cy="138.6" r="3.4" data-tip="1 test
rr 0%, no-rr 12.4%"><title>1 test
rr 0%, no-rr 12.4%</title></circle>
<circle class="dot" cx="416.2" cy="187.3" r="3.4" data-tip="1 test
rr 3.57%, no-rr 5.24%"><title>1 test
rr 3.57%, no-rr 5.24%</title></circle>
<circle class="dot" cx="358.0" cy="168.2" r="3.4" data-tip="1 test
rr 1.79%, no-rr 7.34%"><title>1 test
rr 1.79%, no-rr 7.34%</title></circle>
<circle class="dot" cx="691.4" cy="307.6" r="3.4" data-tip="1 test
rr 94.6%, no-rr 0.629%"><title>1 test
rr 94.6%, no-rr 0.629%</title></circle>
<circle class="dot" cx="358.0" cy="291.3" r="3.4" data-tip="1 test
rr 1.79%, no-rr 0.839%"><title>1 test
rr 1.79%, no-rr 0.839%</title></circle>
<circle class="dot" cx="684.8" cy="20.0" r="3.4" data-tip="1 test
rr 87.5%, no-rr 100%"><title>1 test
rr 87.5%, no-rr 100%</title></circle>
<circle class="dot" cx="677.6" cy="20.0" r="3.4" data-tip="1 test
rr 80.4%, no-rr 100%"><title>1 test
rr 80.4%, no-rr 100%</title></circle>
<circle class="dot" cx="493.2" cy="166.6" r="3.4" data-tip="1 test
rr 8.93%, no-rr 7.55%"><title>1 test
rr 8.93%, no-rr 7.55%</title></circle>
<circle class="dot" cx="450.3" cy="177.0" r="3.4" data-tip="1 test
rr 5.36%, no-rr 6.29%"><title>1 test
rr 5.36%, no-rr 6.29%</title></circle>
<circle class="dot" cx="662.0" cy="145.8" r="3.4" data-tip="1 test
rr 66.7%, no-rr 10.9%"><title>1 test
rr 66.7%, no-rr 10.9%</title></circle>
<circle class="dot" cx="651.6" cy="197.2" r="3.4" data-tip="1 test
rr 58.9%, no-rr 4.4%"><title>1 test
rr 58.9%, no-rr 4.4%</title></circle>
<circle class="dot" cx="640.7" cy="212.7" r="3.4" data-tip="1 test
rr 51.8%, no-rr 3.35%"><title>1 test
rr 51.8%, no-rr 3.35%</title></circle>
<circle class="dot" cx="493.2" cy="330.7" r="3.4" data-tip="1 test
rr 8.93%, no-rr 0.419%"><title>1 test
rr 8.93%, no-rr 0.419%</title></circle>
<circle class="dot" cx="74.0" cy="26.4" r="3.4" data-tip="1 test
rr 0%, no-rr 89.3%"><title>1 test
rr 0%, no-rr 89.3%</title></circle>
<circle class="dot" cx="74.0" cy="25.6" r="3.4" data-tip="1 test
rr 0%, no-rr 90.6%"><title>1 test
rr 0%, no-rr 90.6%</title></circle>
<circle class="dot" cx="532.6" cy="278.7" r="3.4" data-tip="1 test
rr 14.3%, no-rr 1.05%"><title>1 test
rr 14.3%, no-rr 1.05%</title></circle>
<circle class="dot" cx="493.2" cy="291.3" r="3.4" data-tip="1 test
rr 8.93%, no-rr 0.839%"><title>1 test
rr 8.93%, no-rr 0.839%</title></circle>
<circle class="dot" cx="521.4" cy="31.6" r="3.4" data-tip="1 test
rr 12.5%, no-rr 81.6%"><title>1 test
rr 12.5%, no-rr 81.6%</title></circle>
<circle class="dot" cx="551.4" cy="192.1" r="3.4" data-tip="1 test
rr 17.9%, no-rr 4.82%"><title>1 test
rr 17.9%, no-rr 4.82%</title></circle>
<circle class="dot" cx="508.5" cy="200.0" r="3.4" data-tip="1 test
rr 10.7%, no-rr 4.19%"><title>1 test
rr 10.7%, no-rr 4.19%</title></circle>
<circle class="dot" cx="590.8" cy="307.6" r="3.4" data-tip="1 test
rr 28.6%, no-rr 0.629%"><title>1 test
rr 28.6%, no-rr 0.629%</title></circle>
<circle class="dot" cx="566.7" cy="118.6" r="3.4" data-tip="1 test
rr 21.4%, no-rr 17.6%"><title>1 test
rr 21.4%, no-rr 17.6%</title></circle>
<circle class="dot" cx="521.4" cy="134.0" r="3.4" data-tip="1 test
rr 12.5%, no-rr 13.4%"><title>1 test
rr 12.5%, no-rr 13.4%</title></circle>
<circle class="dot" cx="74.0" cy="98.8" r="3.4" data-tip="1 test
rr 0%, no-rr 24.9%"><title>1 test
rr 0%, no-rr 24.9%</title></circle>
<circle class="dot" cx="74.0" cy="107.5" r="3.4" data-tip="1 test
rr 0%, no-rr 21.4%"><title>1 test
rr 0%, no-rr 21.4%</title></circle>
<circle class="dot" cx="474.4" cy="166.6" r="3.4" data-tip="1 test
rr 7.14%, no-rr 7.55%"><title>1 test
rr 7.14%, no-rr 7.55%</title></circle>
<circle class="dot" cx="358.0" cy="212.7" r="3.4" data-tip="1 test
rr 1.79%, no-rr 3.35%"><title>1 test
rr 1.79%, no-rr 3.35%</title></circle>
<circle class="dot" cx="508.5" cy="233.9" r="3.4" data-tip="1 test
rr 10.7%, no-rr 2.31%"><title>1 test
rr 10.7%, no-rr 2.31%</title></circle>
<circle class="dot" cx="551.4" cy="330.7" r="3.4" data-tip="1 test
rr 17.9%, no-rr 0.419%"><title>1 test
rr 17.9%, no-rr 0.419%</title></circle>
<circle class="dot" cx="590.8" cy="20.0" r="3.4" data-tip="1 test
rr 28.6%, no-rr 100%"><title>1 test
rr 28.6%, no-rr 100%</title></circle>
<circle class="dot" cx="696.0" cy="30.8" r="3.4" data-tip="1 test
rr 100%, no-rr 82.6%"><title>1 test
rr 100%, no-rr 82.6%</title></circle>
<circle class="dot" cx="559.4" cy="454.0" r="3.4" data-tip="1 test
rr 19.6%, no-rr 0%"><title>1 test
rr 19.6%, no-rr 0%</title></circle>
<circle class="dot" cx="521.4" cy="187.3" r="3.4" data-tip="1 test
rr 12.5%, no-rr 5.24%"><title>1 test
rr 12.5%, no-rr 5.24%</title></circle>
<circle class="dot" cx="474.4" cy="307.6" r="3.4" data-tip="1 test
rr 7.14%, no-rr 0.629%"><title>1 test
rr 7.14%, no-rr 0.629%</title></circle>
<circle class="dot" cx="521.4" cy="330.7" r="3.4" data-tip="1 test
rr 12.5%, no-rr 0.419%"><title>1 test
rr 12.5%, no-rr 0.419%</title></circle>
<circle class="dot" cx="358.0" cy="88.4" r="3.4" data-tip="1 test
rr 1.79%, no-rr 30%"><title>1 test
rr 1.79%, no-rr 30%</title></circle>
<circle class="dot" cx="542.5" cy="141.6" r="3.4" data-tip="1 test
rr 16.1%, no-rr 11.7%"><title>1 test
rr 16.1%, no-rr 11.7%</title></circle>
<circle class="dot" cx="74.0" cy="192.1" r="3.4" data-tip="1 test
rr 0%, no-rr 4.82%"><title>1 test
rr 0%, no-rr 4.82%</title></circle>
<circle class="dot" cx="696.0" cy="454.0" r="3.4" data-tip="1 test
rr 100%, no-rr 0%"><title>1 test
rr 100%, no-rr 0%</title></circle>
<circle class="dot" cx="686.5" cy="454.0" r="3.4" data-tip="1 test
rr 89.3%, no-rr 0%"><title>1 test
rr 89.3%, no-rr 0%</title></circle>
<circle class="dot" cx="679.5" cy="454.0" r="3.4" data-tip="1 test
rr 82.1%, no-rr 0%"><title>1 test
rr 82.1%, no-rr 0%</title></circle>
<circle class="dot" cx="605.2" cy="216.3" r="3.4" data-tip="1 test
rr 33.9%, no-rr 3.14%"><title>1 test
rr 33.9%, no-rr 3.14%</title></circle>
<circle class="dot" cx="450.3" cy="27.8" r="3.4" data-tip="1 test
rr 5.36%, no-rr 87.2%"><title>1 test
rr 5.36%, no-rr 87.2%</title></circle>
<circle class="dot" cx="521.4" cy="233.9" r="3.4" data-tip="1 test
rr 12.5%, no-rr 2.31%"><title>1 test
rr 12.5%, no-rr 2.31%</title></circle>
<circle class="dot" cx="559.4" cy="189.6" r="3.4" data-tip="1 test
rr 19.6%, no-rr 5.03%"><title>1 test
rr 19.6%, no-rr 5.03%</title></circle>
<circle class="dot" cx="605.2" cy="454.0" r="3.4" data-tip="1 test
rr 33.9%, no-rr 0%"><title>1 test
rr 33.9%, no-rr 0%</title></circle>
<circle class="dot" cx="450.3" cy="370.0" r="3.4" data-tip="1 test
rr 5.36%, no-rr 0.21%"><title>1 test
rr 5.36%, no-rr 0.21%</title></circle>
<circle class="dot" cx="416.2" cy="144.7" r="3.4" data-tip="1 test
rr 3.57%, no-rr 11.1%"><title>1 test
rr 3.57%, no-rr 11.1%</title></circle>
<circle class="dot" cx="696.0" cy="21.1" r="3.4" data-tip="1 test
rr 100%, no-rr 98.1%"><title>1 test
rr 100%, no-rr 98.1%</title></circle>
<circle class="dot" cx="74.0" cy="229.0" r="3.4" data-tip="1 test
rr 0%, no-rr 2.52%"><title>1 test
rr 0%, no-rr 2.52%</title></circle>
<circle class="dot" cx="508.5" cy="291.3" r="3.4" data-tip="1 test
rr 10.7%, no-rr 0.839%"><title>1 test
rr 10.7%, no-rr 0.839%</title></circle>
<circle class="dot" cx="74.0" cy="202.9" r="3.4" data-tip="1 test
rr 0%, no-rr 3.98%"><title>1 test
rr 0%, no-rr 3.98%</title></circle>
<circle class="dot" cx="74.0" cy="291.3" r="3.4" data-tip="1 test
rr 0%, no-rr 0.839%"><title>1 test
rr 0%, no-rr 0.839%</title></circle>
<circle class="dot" cx="74.0" cy="216.3" r="3.4" data-tip="1 test
rr 0%, no-rr 3.14%"><title>1 test
rr 0%, no-rr 3.14%</title></circle>
<circle class="dot" cx="585.4" cy="454.0" r="3.4" data-tip="1 test
rr 26.8%, no-rr 0%"><title>1 test
rr 26.8%, no-rr 0%</title></circle>
<circle class="dot" cx="416.2" cy="330.7" r="3.4" data-tip="1 test
rr 3.57%, no-rr 0.419%"><title>1 test
rr 3.57%, no-rr 0.419%</title></circle>
<circle class="dot" cx="508.5" cy="330.7" r="3.4" data-tip="1 test
rr 10.7%, no-rr 0.419%"><title>1 test
rr 10.7%, no-rr 0.419%</title></circle>
<circle class="dot" cx="640.7" cy="454.0" r="3.4" data-tip="1 test
rr 51.8%, no-rr 0%"><title>1 test
rr 51.8%, no-rr 0%</title></circle>
<circle class="dot" cx="450.3" cy="307.6" r="3.4" data-tip="1 test
rr 5.36%, no-rr 0.629%"><title>1 test
rr 5.36%, no-rr 0.629%</title></circle>
<circle class="dot" cx="74.0" cy="113.4" r="3.4" data-tip="1 test
rr 0%, no-rr 19.3%"><title>1 test
rr 0%, no-rr 19.3%</title></circle>
<circle class="dot" cx="532.6" cy="20.0" r="3.4" data-tip="1 test
rr 14.3%, no-rr 100%"><title>1 test
rr 14.3%, no-rr 100%</title></circle>
<circle class="dot" cx="566.7" cy="134.9" r="3.4" data-tip="1 test
rr 21.4%, no-rr 13.2%"><title>1 test
rr 21.4%, no-rr 13.2%</title></circle>
<circle class="dot" cx="590.8" cy="189.6" r="3.4" data-tip="1 test
rr 28.6%, no-rr 5.03%"><title>1 test
rr 28.6%, no-rr 5.03%</title></circle>
<circle class="dot" cx="696.0" cy="152.7" r="3.4" data-tip="1 test
rr 100%, no-rr 9.64%"><title>1 test
rr 100%, no-rr 9.64%</title></circle>
<circle class="dot" cx="508.5" cy="220.2" r="3.4" data-tip="1 test
rr 10.7%, no-rr 2.94%"><title>1 test
rr 10.7%, no-rr 2.94%</title></circle>
<circle class="dot" cx="654.1" cy="20.0" r="3.4" data-tip="1 test
rr 60.7%, no-rr 100%"><title>1 test
rr 60.7%, no-rr 100%</title></circle>
<circle class="dot" cx="416.2" cy="185.1" r="3.4" data-tip="1 test
rr 3.57%, no-rr 5.45%"><title>1 test
rr 3.57%, no-rr 5.45%</title></circle>
<circle class="dot" cx="649.0" cy="175.1" r="3.4" data-tip="1 test
rr 57.1%, no-rr 6.5%"><title>1 test
rr 57.1%, no-rr 6.5%</title></circle>
<circle class="dot" cx="665.6" cy="169.9" r="3.4" data-tip="1 test
rr 69.6%, no-rr 7.13%"><title>1 test
rr 69.6%, no-rr 7.13%</title></circle>
<circle class="dot" cx="669.8" cy="141.6" r="3.4" data-tip="1 test
rr 73.2%, no-rr 11.7%"><title>1 test
rr 73.2%, no-rr 11.7%</title></circle>
<circle class="dot" cx="696.0" cy="171.6" r="3.4" data-tip="1 test
rr 100%, no-rr 6.92%"><title>1 test
rr 100%, no-rr 6.92%</title></circle>
<circle class="dot" cx="696.0" cy="105.9" r="3.4" data-tip="1 test
rr 100%, no-rr 22%"><title>1 test
rr 100%, no-rr 22%</title></circle>
<circle class="dot" cx="474.4" cy="233.9" r="3.4" data-tip="1 test
rr 7.14%, no-rr 2.31%"><title>1 test
rr 7.14%, no-rr 2.31%</title></circle>
<circle class="dot" cx="590.8" cy="291.3" r="3.4" data-tip="1 test
rr 28.6%, no-rr 0.839%"><title>1 test
rr 28.6%, no-rr 0.839%</title></circle>
<circle class="dot" cx="573.4" cy="278.7" r="3.4" data-tip="1 test
rr 23.2%, no-rr 1.05%"><title>1 test
rr 23.2%, no-rr 1.05%</title></circle>
<circle class="dot" cx="450.3" cy="166.6" r="3.4" data-tip="1 test
rr 5.36%, no-rr 7.55%"><title>1 test
rr 5.36%, no-rr 7.55%</title></circle>
<circle class="dot" cx="542.5" cy="370.0" r="3.4" data-tip="1 test
rr 16.1%, no-rr 0.21%"><title>1 test
rr 16.1%, no-rr 0.21%</title></circle>
<circle class="dot" cx="590.8" cy="454.0" r="3.4" data-tip="1 test
rr 28.6%, no-rr 0%"><title>1 test
rr 28.6%, no-rr 0%</title></circle>
<circle class="dot" cx="696.0" cy="75.3" r="3.4" data-tip="1 test
rr 100%, no-rr 37.7%"><title>1 test
rr 100%, no-rr 37.7%</title></circle>
<circle class="dot" cx="673.8" cy="20.0" r="3.4" data-tip="1 test
rr 76.8%, no-rr 100%"><title>1 test
rr 76.8%, no-rr 100%</title></circle>
<circle class="dot" cx="493.2" cy="154.0" r="3.4" data-tip="1 test
rr 8.93%, no-rr 9.43%"><title>1 test
rr 8.93%, no-rr 9.43%</title></circle>
<circle class="dot" cx="634.7" cy="178.9" r="3.4" data-tip="1 test
rr 48.2%, no-rr 6.08%"><title>1 test
rr 48.2%, no-rr 6.08%</title></circle>
<circle class="dot" cx="631.6" cy="220.2" r="3.4" data-tip="1 test
rr 46.4%, no-rr 2.94%"><title>1 test
rr 46.4%, no-rr 2.94%</title></circle>
<circle class="dot" cx="609.5" cy="192.1" r="3.4" data-tip="1 test
rr 35.7%, no-rr 4.82%"><title>1 test
rr 35.7%, no-rr 4.82%</title></circle>
<circle class="dot" cx="696.0" cy="245.3" r="3.4" data-tip="1 test
rr 100%, no-rr 1.89%"><title>1 test
rr 100%, no-rr 1.89%</title></circle>
<circle class="dot" cx="521.4" cy="259.6" r="3.4" data-tip="1 test
rr 12.5%, no-rr 1.47%"><title>1 test
rr 12.5%, no-rr 1.47%</title></circle>
<circle class="dot" cx="559.4" cy="233.9" r="3.4" data-tip="1 test
rr 19.6%, no-rr 2.31%"><title>1 test
rr 19.6%, no-rr 2.31%</title></circle>
<circle class="dot" cx="643.6" cy="370.0" r="3.4" data-tip="1 test
rr 53.6%, no-rr 0.21%"><title>1 test
rr 53.6%, no-rr 0.21%</title></circle>
<circle class="dot" cx="358.0" cy="50.0" r="3.4" data-tip="1 test
rr 1.79%, no-rr 58.9%"><title>1 test
rr 1.79%, no-rr 58.9%</title></circle>
<circle class="dot" cx="74.0" cy="42.3" r="3.4" data-tip="1 test
rr 0%, no-rr 67.5%"><title>1 test
rr 0%, no-rr 67.5%</title></circle>
<circle class="dot" cx="358.0" cy="165.1" r="3.4" data-tip="1 test
rr 1.79%, no-rr 7.76%"><title>1 test
rr 1.79%, no-rr 7.76%</title></circle>
<circle class="dot" cx="508.5" cy="20.0" r="3.4" data-tip="1 test
rr 10.7%, no-rr 100%"><title>1 test
rr 10.7%, no-rr 100%</title></circle>
<circle class="dot" cx="634.7" cy="134.9" r="3.4" data-tip="1 test
rr 48.2%, no-rr 13.2%"><title>1 test
rr 48.2%, no-rr 13.2%</title></circle>
<circle class="dot" cx="551.4" cy="20.0" r="3.4" data-tip="1 test
rr 17.9%, no-rr 100%"><title>1 test
rr 17.9%, no-rr 100%</title></circle>
<circle class="dot" cx="640.7" cy="330.7" r="3.4" data-tip="1 test
rr 51.8%, no-rr 0.419%"><title>1 test
rr 51.8%, no-rr 0.419%</title></circle>
<circle class="dot" cx="631.6" cy="454.0" r="3.4" data-tip="1 test
rr 46.4%, no-rr 0%"><title>1 test
rr 46.4%, no-rr 0%</title></circle>
<circle class="dot" cx="493.2" cy="20.0" r="3.4" data-tip="1 test
rr 8.93%, no-rr 100%"><title>1 test
rr 8.93%, no-rr 100%</title></circle>
<circle class="dot" cx="634.7" cy="140.6" r="3.4" data-tip="1 test
rr 48.2%, no-rr 11.9%"><title>1 test
rr 48.2%, no-rr 11.9%</title></circle>
<circle class="dot" cx="669.8" cy="454.0" r="3.4" data-tip="1 test
rr 73.2%, no-rr 0%"><title>1 test
rr 73.2%, no-rr 0%</title></circle>
<circle class="dot" cx="559.4" cy="143.6" r="3.4" data-tip="1 test
rr 19.6%, no-rr 11.3%"><title>1 test
rr 19.6%, no-rr 11.3%</title></circle>
<circle class="dot" cx="416.2" cy="268.3" r="3.4" data-tip="1 test
rr 3.57%, no-rr 1.26%"><title>1 test
rr 3.57%, no-rr 1.26%</title></circle>
<circle class="dot" cx="579.6" cy="173.3" r="3.4" data-tip="1 test
rr 25%, no-rr 6.71%"><title>1 test
rr 25%, no-rr 6.71%</title></circle>
<circle class="dot" cx="551.4" cy="137.6" r="3.4" data-tip="1 test
rr 17.9%, no-rr 12.6%"><title>1 test
rr 17.9%, no-rr 12.6%</title></circle>
<circle class="dot" cx="579.6" cy="151.5" r="3.4" data-tip="1 test
rr 25%, no-rr 9.85%"><title>1 test
rr 25%, no-rr 9.85%</title></circle>
<circle class="dot" cx="74.0" cy="239.3" r="3.4" data-tip="1 test
rr 0%, no-rr 2.1%"><title>1 test
rr 0%, no-rr 2.1%</title></circle>
<circle class="dot" cx="74.0" cy="22.6" r="3.4" data-tip="1 test
rr 0%, no-rr 95.6%"><title>1 test
rr 0%, no-rr 95.6%</title></circle>
<circle class="dot" cx="662.0" cy="116.6" r="3.4" data-tip="1 test
rr 66.7%, no-rr 18.2%"><title>1 test
rr 66.7%, no-rr 18.2%</title></circle>
<circle class="dot" cx="661.2" cy="20.0" r="3.4" data-tip="1 test
rr 66.1%, no-rr 100%"><title>1 test
rr 66.1%, no-rr 100%</title></circle>
<circle class="dot" cx="663.4" cy="114.6" r="3.4" data-tip="1 test
rr 67.9%, no-rr 18.9%"><title>1 test
rr 67.9%, no-rr 18.9%</title></circle>
<circle class="dot" cx="579.6" cy="165.1" r="3.4" data-tip="1 test
rr 25%, no-rr 7.76%"><title>1 test
rr 25%, no-rr 7.76%</title></circle>
<circle class="dot" cx="474.4" cy="370.0" r="3.4" data-tip="1 test
rr 7.14%, no-rr 0.21%"><title>1 test
rr 7.14%, no-rr 0.21%</title></circle>
<circle class="dot" cx="493.2" cy="370.0" r="3.4" data-tip="1 test
rr 8.93%, no-rr 0.21%"><title>1 test
rr 8.93%, no-rr 0.21%</title></circle>
<circle class="dot" cx="532.6" cy="291.3" r="3.4" data-tip="1 test
rr 14.3%, no-rr 0.839%"><title>1 test
rr 14.3%, no-rr 0.839%</title></circle>
<circle class="dot" cx="532.6" cy="370.0" r="3.4" data-tip="1 test
rr 14.3%, no-rr 0.21%"><title>1 test
rr 14.3%, no-rr 0.21%</title></circle></svg>

There's a substantial number of tests that only reproduce with one method or the other, and the reproduction rates don't look very correlated.

When rr chaos mode reproduces (non-timeout) test failures, is it reproducing the same test failures as without rr? The answer seems to be yes. I asked Opus 5.5 to analyze the logs for the tests that had non-timeout test failures both with and without rr, and it concluded "So for 95 of the 98 tests, rr reproduces what is plausibly the same bug seen natively, and in 85% the failure point matches exactly."
 
My conclusion is that rr chaos mode works pretty well and is worth trying in a long-ish running campaign to reproduce flaky tests. Of course, in some sense this is only one data point.

It's easy to imagine techniques to improve the reproduction rates even further. Antithesis-style state space exploration should be much more powerful (albeit with tradeoffs such as requiring the tests to be packaged hermetically). No doubt rr chaos mode can be improved. More efficient record-and-replay would be a significant help. Another tack would be to ditch record-and-replay altogether and implement chaos mode without recording, e.g. as a kernel scheduler extension. The question then is, how hard would it be for agents to debug those failures without a recording?

# Methodology

The methodology:
* Picked a recent Chromium revision (a3851baebf).
* Used an AI agent to come up with a list of tests that are disabled probably due to flakiness (by examining commit logs etc). That produced a total of 1,256 unique tests (treating instances of a parameterized test as separate tests). (I picked Chromium because this step identified a lot of flaky tests.)
* Ran an agent to build Chromium and run those tests normally and under rr chaos mode.
* Once that was working, I had the agent produce a Python script to execute the same steps, with a flag to control whether rr is used or not.
  * It runs through all tests one at a time, repeating the sweep until a time limit is up.
  * If the first three runs of a test fail, we mark it as "always fails" and don't run it in the future.
  * Tests run in parallel, one per vCPU.
  * Under rr we disable printing of stack traces for test failures, since that's pretty slow under rr and not really needed since you can get the stack traces from rr's replay debugger.
* Span up separate identical 64-vCPU AWS VMs running that script, one with rr disabled and one with rr enabled, for ten hours of testing time each --- 640 vCPU hours for each configuration.
* After the test runs are finished, an agent examined the log of each test failure and classified it as "timeout-related" or not.
* We discarded all tests that were "always fails" with rr and without rr. These are probably just broken or not really flaky. This left 958 tests.
* We discarded all tests that never failed with or without rr. (These might be fixed but not reenabled, or just really hard to reproduce.) This left 374 tests.
* We counted a test run as a successful reproduction if it reproduced a non-timeout-related failure. (We treat timeout-related failures as "not real" since they could be due to rr, or the environment, or else are likely to just not be interesting.)
* We discarded tests that had no succcessful reproductions. This leaves 265 tests with at least one successful reproduction.

<div id="tip"></div>
<script>
const tip = document.getElementById("tip");
function showTip(text, e) {
  tip.textContent = text; tip.style.display = "block";
  const w = tip.offsetWidth;
  tip.style.left = Math.min(e.clientX + 12, window.innerWidth - w - 8) + "px";
  tip.style.top = (e.clientY + 12) + "px";
}
document.querySelectorAll(".dot").forEach(d => {
  d.querySelector("title").remove();
  d.addEventListener("mousemove", e => showTip(d.dataset.tip, e));
  d.addEventListener("mouseleave", () => tip.style.display = "none");
});
const M = {"xmax": 700, "ymax": 250, "left": 64, "top": 20, "pw": 632, "ph": 444, "series": [{"name": "no-rr", "pts": [[0.0, 0], [0.0994, 1], [0.4306, 2], [0.4944, 3], [0.5956, 4], [0.7473, 5], [0.7541, 6], [1.0159, 7], [1.0162, 8], [1.0466, 9], [1.214, 10], [1.217, 11], [1.2193, 12], [1.235, 13], [1.2628, 14], [1.3446, 15], [1.4089, 16], [1.4846, 17], [1.6377, 18], [1.6642, 19], [1.6938, 20], [1.7204, 21], [1.8224, 22], [1.8393, 23], [1.8713, 24], [1.8779, 25], [1.9421, 26], [2.7353, 27], [3.0195, 28], [3.0456, 29], [3.1972, 30], [3.2366, 31], [3.9743, 32], [5.353, 33], [5.5739, 34], [6.1322, 35], [6.4064, 36], [6.728, 37], [6.9195, 38], [7.0064, 39], [7.1014, 40], [7.1528, 41], [7.2238, 42], [7.2874, 43], [8.1643, 44], [8.1816, 45], [8.4909, 46], [8.5749, 47], [8.6172, 48], [8.7186, 49], [9.3737, 50], [9.6459, 51], [9.8692, 52], [9.888, 53], [9.9975, 54], [10.2192, 55], [10.6393, 56], [10.8904, 57], [10.8966, 58], [10.9335, 59], [11.042, 60], [11.5269, 61], [11.6833, 62], [11.7431, 63], [12.2063, 64], [12.2272, 65], [12.6852, 66], [12.7968, 67], [13.3317, 68], [13.5901, 69], [13.7033, 70], [15.0284, 71], [15.1144, 72], [15.8032, 73], [16.953, 74], [17.0225, 75], [18.1634, 76], [18.1894, 77], [18.4087, 78], [18.9408, 79], [20.9173, 80], [21.4015, 81], [22.15, 82], [23.1821, 83], [23.6218, 84], [27.5347, 85], [29.0757, 86], [29.577, 87], [30.1428, 88], [31.3009, 89], [35.5059, 90], [37.8327, 91], [39.7795, 92], [45.0288, 93], [45.0941, 94], [45.8515, 95], [47.3868, 96], [48.6167, 97], [49.1032, 98], [50.0451, 99], [59.3712, 100], [61.6029, 101], [64.2165, 102], [66.8002, 103], [68.0123, 104], [78.0891, 105], [80.5831, 106], [80.7383, 107], [96.0636, 108], [134.2781, 109], [159.5324, 110], [161.0871, 111], [170.2344, 112], [172.3225, 113], [174.7253, 114], [175.5195, 115], [177.2607, 116], [178.473, 117], [187.1087, 118], [189.1038, 119], [203.9547, 120], [205.701, 121], [223.5566, 122], [225.7541, 123], [233.1427, 124], [234.239, 125], [258.7159, 126], [280.1121, 127], [329.3042, 128], [341.096, 129], [346.1415, 130], [358.674, 131], [370.1302, 132], [391.2613, 133], [409.7509, 134], [423.3369, 135], [427.9465, 136], [440.8246, 137], [454.8405, 138], [490.1658, 139], [492.5705, 140], [496.5842, 141], [503.9475, 142], [533.1829, 143], [542.9255, 144], [561.5152, 145], [582.1688, 146], [600.9066, 147], [632.7493, 147]]}, {"name": "rr", "pts": [[0.0, 0], [1.5475, 1], [2.4641, 2], [2.8456, 3], [3.5054, 4], [3.737, 5], [3.8982, 6], [4.1937, 7], [4.4548, 8], [4.4679, 9], [4.6023, 10], [5.4467, 11], [5.7334, 12], [5.9175, 13], [6.1802, 14], [6.1861, 15], [6.6415, 16], [6.7334, 17], [6.8581, 18], [6.9043, 19], [7.3216, 20], [7.347, 21], [7.5034, 22], [7.5665, 23], [7.6053, 24], [7.663, 25], [7.7606, 26], [7.7845, 27], [7.9997, 28], [8.6354, 29], [8.8658, 30], [9.6938, 31], [9.9344, 32], [10.0252, 33], [10.7858, 34], [10.8337, 35], [10.8627, 36], [10.9224, 37], [11.1245, 38], [11.2214, 39], [11.6913, 40], [11.729, 41], [11.8338, 42], [12.7543, 43], [13.2404, 44], [13.4685, 45], [14.8006, 46], [15.5363, 47], [16.1461, 48], [17.6946, 49], [18.1415, 50], [19.0941, 51], [20.4377, 52], [20.6504, 53], [21.9006, 54], [22.2282, 55], [22.9088, 56], [23.5125, 57], [23.6907, 58], [24.9139, 59], [25.5439, 60], [26.453, 61], [26.5137, 62], [27.2131, 63], [27.3855, 64], [28.873, 65], [29.2211, 66], [29.2929, 67], [29.4107, 68], [30.0956, 69], [31.0229, 70], [36.0646, 71], [37.1846, 72], [37.6447, 73], [38.01, 74], [38.3851, 75], [39.6952, 76], [41.7381, 77], [43.7721, 78], [44.7213, 79], [45.236, 80], [45.6812, 81], [45.9045, 82], [46.442, 83], [46.5479, 84], [47.3045, 85], [49.2417, 86], [49.6159, 87], [50.1972, 88], [52.0123, 89], [52.1337, 90], [52.144, 91], [52.2405, 92], [53.2719, 93], [54.9584, 94], [55.2664, 95], [56.9529, 96], [57.8443, 97], [58.1134, 98], [58.1351, 99], [58.3398, 100], [59.2971, 101], [59.3672, 102], [59.8943, 103], [60.0054, 104], [61.346, 105], [63.8157, 106], [64.6449, 107], [64.9327, 108], [66.7073, 109], [67.717, 110], [68.0146, 111], [71.7077, 112], [73.7351, 113], [75.9845, 114], [76.515, 115], [78.5715, 116], [79.5734, 117], [81.4676, 118], [84.5574, 119], [85.6861, 120], [87.1127, 121], [93.1611, 122], [95.8494, 123], [96.2047, 124], [96.9824, 125], [99.1724, 126], [99.3322, 127], [99.7623, 128], [101.8953, 129], [103.828, 130], [104.8171, 131], [104.8871, 132], [107.9776, 133], [110.2528, 134], [111.4683, 135], [112.1263, 136], [114.2191, 137], [114.953, 138], [115.2954, 139], [117.8389, 140], [118.3894, 141], [123.7369, 142], [131.8584, 143], [131.9658, 144], [134.9642, 145], [137.3874, 146], [139.4912, 147], [141.8489, 148], [142.6461, 149], [142.773, 150], [150.1401, 151], [150.2269, 152], [151.1838, 153], [151.5217, 154], [152.2232, 155], [152.6013, 156], [154.9684, 157], [155.2459, 158], [155.42, 159], [156.8212, 160], [157.6768, 161], [163.0111, 162], [164.1627, 163], [166.9036, 164], [170.6155, 165], [170.8242, 166], [170.8701, 167], [174.6737, 168], [177.2948, 169], [181.1238, 170], [186.9082, 171], [187.5642, 172], [191.3397, 173], [196.5439, 174], [201.7254, 175], [204.5984, 176], [205.8342, 177], [206.4574, 178], [208.1209, 179], [215.4998, 180], [218.4357, 181], [227.2706, 182], [229.4049, 183], [230.081, 184], [239.991, 185], [256.3783, 186], [257.6974, 187], [259.8069, 188], [264.9591, 189], [265.5207, 190], [267.8351, 191], [268.3389, 192], [272.136, 193], [273.3875, 194], [275.3579, 195], [277.333, 196], [279.9353, 197], [286.9759, 198], [287.3386, 199], [295.3503, 200], [298.113, 201], [314.2666, 202], [335.1904, 203], [337.0799, 204], [337.4697, 205], [339.2088, 206], [351.4229, 207], [352.0354, 208], [367.9576, 209], [370.413, 210], [372.2349, 211], [377.8646, 212], [401.2411, 213], [402.4642, 214], [405.4099, 215], [415.3074, 216], [427.3116, 217], [434.6128, 218], [438.673, 219], [452.2268, 220], [455.8563, 221], [456.15, 222], [462.3567, 223], [467.2285, 224], [471.172, 225], [476.4591, 226], [476.6179, 227], [477.9447, 228], [487.8221, 229], [501.6999, 230], [502.4067, 231], [503.3951, 232], [514.7456, 233], [575.9902, 234], [592.2808, 235], [594.4881, 236], [597.7713, 237], [616.6658, 238], [620.0757, 239], [630.1368, 239]]}]};
const svg = document.getElementById("c2"), hit = document.getElementById("hit");
const cross = document.getElementById("cross"), line = cross.querySelector("line");
const dots = cross.querySelectorAll("circle");
function countAt(pts, h) {
  let lo = 0, hi = pts.length - 1;          // last point with x <= h
  while (lo < hi) { const m = (lo + hi + 1) >> 1; if (pts[m][0] <= h) lo = m; else hi = m - 1; }
  return pts[lo][1];
}
hit.addEventListener("mousemove", e => {
  // Map client coordinates to viewBox units via the SVG's on-screen box.
  const r = svg.getBoundingClientRect(), vb = svg.viewBox.baseVal;
  const x = vb.x + (e.clientX - r.left) * vb.width / r.width;
  const t = (x - M.left) / M.pw * M.xmax;
  line.setAttribute("x1", x); line.setAttribute("x2", x);
  const lines = ["t = " + t.toFixed(1) + " h"];
  M.series.forEach((s, i) => {
    const end = s.pts[s.pts.length - 1][0];
    if (t > end) { dots[i].setAttribute("visibility", "hidden");
                   lines.push(s.name + ": " + s.pts[s.pts.length - 1][1] + " (finished)"); return; }
    const c = countAt(s.pts, t);
    dots[i].setAttribute("visibility", "visible");
    dots[i].setAttribute("cx", x);
    dots[i].setAttribute("cy", M.top + M.ph - c / M.ymax * M.ph);
    lines.push(s.name + ": " + c);
  });
  cross.setAttribute("visibility", "visible");
  showTip(lines.join("\n"), e);
});
hit.addEventListener("mouseleave", () => { cross.setAttribute("visibility", "hidden");
                                            tip.style.display = "none"; });
</script>

