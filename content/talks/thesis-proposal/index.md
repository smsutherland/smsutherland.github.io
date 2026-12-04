+++
title = "Thesis Proposal"
date = 2026-12-04
draft = true
[extra]
time = 45
location = "University of Connecticut"
bib = "bib.yml"
revealplugins = [
    { name = "RevealNotes", url = "@/js/reveal-notes.js"},
    { name = "RevealMath.MathJax4", url = "@/js/math.js"},
    { name = "RevealMermaid", url = "https://cdn.jsdelivr.net/npm/reveal.js-mermaid-plugin@11.12.3/plugin/mermaid/mermaid.js"},
]

[extra.revealoptions]
mermaid = {theme = "dark", themeVariables = { darkMode = true }}
+++

{% <slide> %}
{% <slide time={30} width="75%" background_mov="background_movie.mp4"> %}
<div style="background-color: var(--crust);">

## Querying Machine Learning Robustness Using the New Simulation Model SWIMBA
### Sagan Sutherland

December 4th, 2026
</div>
{% </slide> %}

{% <slide> %}
Table of Contents
- [Intro](@/talks/thesis-proposal/index.md#intro)
- [Project 1](@/talks/thesis-proposal/index.md#p1)
- [Project 2](@/talks/thesis-proposal/index.md#p2)
- [Project 3](@/talks/thesis-proposal/index.md#p3)
- [Bonus](@/talks/thesis-proposal/index.md#conclusions)
{% </slide> %}
{% </slide> %}

{% <slide hidden={true}> %}
Talk about cosmo sims. what do they do what physics what do they evolve
init density field
simulate it forward DM + hydro
- gravit hydro SF AGN etc
- predict galaxy population properties
high uncertainty in subgrid physics
- tuned to reporoduce some statistics but differ in others
differences in numerical methods as well
- AMR vs lagrangian?

SBI cannot trust any individual simulation: CAMELS
compress into summary statistics (2pcf or power spectrum)
- information loss
- full information can be used by ML
want to do some sort of inference. mcmc
want to be independent of any galaxy physics. marginalize over uncertainty
say exactly what we train ML on
training data should incorporate uncertainty in astrophysics
{% </slide> %}

{% <slide animate={true} id="intro"> %}
## Cosmological Simulations
{% <columns ncol={2}> %}
<div class="hcenter vcenter">

#### Power Spectrum
{{ <figure src="init_pk.png"/> }}
</div>
<div class="hcenter vcenter">

#### Initial Conditions
{{ <figure src="ic_density.png"/> }}
</div>
{% </columns> %}
{% </slide> %}

{% <slide animate={true}> %}
## Cosmological Simulations
{% <columns ncol={2}> %}
<div class="hcenter vcenter">

#### Initial Conditions
{{ <figure src="ic_density.png"/> }}
</div>
<div class="hcenter vcenter">

#### Evolution
{{ <video src="evolution.mp4" attrs=`data-autoplay loop`/> }}
</div>
{% </columns> %}
{% </slide> %}

{% <slide animate={true}> %}
## Cosmological Simulations
{% <columns ncol={2}> %}
<div class="hcenter vcenter">

#### Evolution
{{ <video src="evolution.mp4" attrs=`data-autoplay loop`/> }}
</div>
<div class="vcenter">

#### Physics simulated
- dark matter
  - gravity
- gas
  - hydrodynamics
  - star formation
  - chemistry
  - cooling
- stars
  - supernova feedback
- black holes
  - AGN feedback
</div>
{% </columns> %}
{% </slide> %}

{% <slide> %}
{% <slide animate={true}> %}
## Cosmological Simulations
<div class="r-stack">
{{ <video src="https://upload.wikimedia.org/wikipedia/commons/3/3b/Lagrangian_vs_Eulerian.webm" attrs=`data-autoplay loop`/> }}
<div class="withbase fragment fade-out" style="width: 4.2in; height: 5in; position: relative; left: 0.1in;"></div>
<div class="withbase fragment fade-out" style="width: 4.2in; height: 5in; position: relative; left: 4.3in;"></div>
</div>
<small>

From [Wikimedia Commons](https://en.wikipedia.org/wiki/File:Lagrangian_vs_Eulerian.webm)
</small>
{{ <note n="L: discretize into individual parcels/particles and follow those"/> }}
{{ <note n="E: discretize the space and track flow between spaces"/> }}
{% </slide> %}

{% <slide animate={true}> %}
## Cosmological Simulations
{% <columns ncol={3}> %}
<div>

#### Lagrangian
- Gadget (Springel+01)
- Gizmo (Hopkins+15)
- **Swift** (Schaller+24)
{{ <note n="Arepo is somewhere in the middle..."/> }}
</div>
<div></div>
<div>

#### Eulerian
- Ramses (Teyssier 2010)
- Enzo (Bryan+14)
- Athena (Stone+08)
</div>
{% </columns> %}
{% </slide> %}

{% <slide animate={true}> %}
## Cosmological Simulations
{% <columns ncol={3}> %}
<div>

#### Lagrangian
![Swift figure illustrating its lagrangian nature](https://oup.silverchair-cdn.com/oup/backfile/Content_public/Journal/mnras/530/2/10.1093_mnras_stae922/2/stae922fig3.jpeg?Expires=1799337572&Signature=jUEFD4vmTGCS4wvbgUXbQQzk6dvskZdx6IzBYhiTaapsPJ0AoaU9ptrZj5OrkOwk~fyIJvkMOHd9YZf9L2bjsDfNPlglisi0SSU1AJcGvMg8tY3ZWd12AU~SpHdXAg81lN-zpQiFKhSJ8NCwaS5rVryLB3Cf9G-0WrYgN-OU5NHlM5YUPK-D-ikEo4mhzg1RQUAKtXraOQDnJbbs4GjkMm2lYsxGfoLVs0tgpW6S9G4X8b7LSKR9WDhKTQxe94cWJkFDnjcmxUlQ-hCRsTX~X~L6Rm9Agx9VgtypUCMe4ZJREMMO0q96~PP6j-EB8LA9T8ETwQ1Lb33q33i~wzo15g__&Key-Pair-Id=APKAIE5G5CRDK6RD3PGA)
<small>SWIFT Schaller+24</small>
</div>
<div class="fragment">

#### A little of both?
{{ <figure src="voronoi.png"/> }}
<small>Arepo Springel+10</small>
</div>
<div>

#### Eulerian
![athena++ figure illustrating its eulerian nature](https://user-images.githubusercontent.com/1410981/115276281-759d8580-a108-11eb-9fc9-833480b97f95.png)
<small>

[Athena++ Repository](https://github.com/PrincetonUniversity/athena)
</small>

</div>
{% </columns> %}
{% </slide> %}
{% </slide> %}

{% <slide animate={true}> %}
## Cosmological Simulations
#### Physics simulated
- dark matter
  - <span class="fragment highlight-red" data-fragment-index="0">gravity</span>
- gas
  - <span class="fragment highlight-red" data-fragment-index="0">hydrodynamics</span>
  - star formation
  - chemistry
  - cooling
- stars
  - supernova feedback
- black holes
  - AGN feedback

{% <note> %}
Red are simulated somewhat directly\
others have to be modeled 
{% </note> %}
{% </slide> %}

{% <slide> %}
<iframe width="1340" height="754" data-src="https://www.youtube.com/embed/zfxBa_Zp6WM?autoplay=1&mute=1&loop=1&controls=0&playlist=zfxBa_Zp6WM" title="IllustrisTNG vs SIMBA vs Astrid vs Magneticum" frameborder="0" allow="autoplay" referrerpolicy="strict-origin-when-cross-origin"></iframe>
{{ <note n="These are tuned to match statistics like the SFRH but there's a lot of freedom for differences between models"/> }}
{% </slide> %}

{% <slide animate={true} time={15}> %}
## Simulation Based Inference (SBI)
$P(\theta|x) = \frac{P(x|\theta)P(\theta)}{P(x)}$\
$\theta = (\Omega_\mathrm{m}, \sigma_8)$
{% </slide> %}

{% <slide animate={true} time={120}> %}
## Simulation Based Inference (SBI)
$P(\theta|x) = \frac{P(x|\theta)P(\theta)}{P(x)}$\
$\theta = (\Omega_\mathrm{m}, \sigma_8)$
{{ <figure src="sbi_clovell.png" height="65vh"/> }}
<small>Graphic from Christopher Lovell adapted from Matt Ho</small>

{% <note> %}
Say we have a joint probability distribution
Ideally we run a simulation with a bunch of different parameters, that way we can get a joint distribution.
Then, for a given set of parameters, we know what range of results we get in the data. That's our likelihood.
We can combine that with out priors to get a posterior: given some data, what is the probability distribution of $\theta$

Realistically, we don't get a nice joint distribution like this.
We're just sampling this distribution with each simulation realization.
Our data is going to be more complicated than a single number.
It could be a 2 point correlation function for galaxies, or a power spectrum of the matter.
For more complicated data, machine learning can be used to perform this process, making predictions of $\theta$ given some $x$.
Using machine learning also allows us to use more complicated data (galaxy graphs, whole images, etc.).
Work is ongoing to determine what quantities are best suited for use with ML.
{% </note> %}
{% </slide> %}

{% <slide> %}
## Putting it all together
{% <columns ncol={2} widths="5fr 4fr"> %}
<div class="vcenter">

- We can use machine learning to predict cosmology
- Lots of uncertainty in galaxy physics

- We need to account for that uncertainty somehow

<div class="fragment" data-fragment-index="0">
↓

Generate data from multiple galaxy formation models.
</div>
<div class="fragment" data-fragment-index="2">
↓

**Robustness**: How well can our methods make predictions based on data from unseen physics?
</div>
</div>
<div class="fragment fade-left" data-fragment-index="1">

![CAMELS logo](https://camels.readthedocs.io/en/latest/_images/logo.jpg)
</div>

{% </columns> %}
{% </slide> %}

{% <slide time={5} id="p1"> %}
# Project 1: SWIMBA
{% </slide> %}

{% <slide> %}
## SWIMBA
{% <columns ncol={2}> %}
<div class="vcenter">

- Take the AGN and stellar feedback prescriptions from SIMBA (Davé+19) and re-implement them in a new subgrid model.
- Implemented in SWIFT (Schaller+24) as compared to SIMBA implemented in GIZMO (Hopkins+15).
- Takes other processes like chemistry and star formation from Swift-EAGLE.

**Tuned to match SIMBA's z = 0 summary statistics!**
</div>
<div class="vcenter">
{{ <video src="simba_swimba_compare.mp4" attrs=`data-autoplay loop style="max-height: 85vh"`/> }}
</div>

{% </columns> %}
{% </slide> %}

{% <slide animate={true}> %}
{% <columns ncol={2}> %}
<div class="vcenter">
<p>
A comparison of <span style="color: #D55E00;">SWIMBA</span> and <span style="color: #2094b5;">SIMBA</span> in many key quantities, showing the range of their cosmic variance.
</p>

- 27 runs
- 27 initial conditions
- Same physics

</div>

{{ <figure src="CV.svg" height="90vh"/> }}
{% </columns> %}

{% <note> %}
Each has a set of 27 separate runs, each with different initial conditions.
Colored ranges show the full extent of the 27 runs, and lines show the medians.
{% </note> %}

{% </slide> %}

{% <slide animate={true} time={30}> %}

<div class="elementhcenter" data-id="header">
<h2 class="withbase" style="padding: 0.1em">power spectra</h2>
</div>
{{ <figure src="CV.svg" height="90vh" zoom={2.3} on={[0.53, 0.5]} style="z-index: -1;"/> }}
<div class="withbase" style="position: absolute; right: 0vw; top: 65vh;" data-id="legend_background">
{{ <figure src="CV_legend.svg" height="19vh" attrs="data-no-animate"/> }}
</div>

{% </slide> %}

{% <slide animate={true} time={30}> %}

<div class="elementhcenter" data-id="header">
<h2 class="withbase" style="padding: 0.1em">baryon fraction</h2>
</div>
{{ <figure src="CV.svg" height="90vh" zoom={3} on={[0.35, 0.97]} style="z-index: -1;"/> }}
<div class="withbase" style="position: absolute; left: 0vw; top: 25vh;" data-id="legend_background">
{{ <figure src="CV_legend.svg" height="19vh" attrs="data-no-animate"/> }}
</div>

{% </slide> %}

{% <slide animate={true} time={30}> %}
<div class="elementhcenter" data-id="header">
<h2 class="withbase" style="padding: 0.1em">stellar mass &mdash; black hole mass</h2>
</div>
{{ <figure src="CV.svg" height="90vh" zoom={3} on={[0.35, 1.22]} style="z-index: -1;"/> }}
<div class="withbase" style="position: absolute; left: 0vw; top: 25vh;" data-id="legend_background">
{{ <figure src="CV_legend.svg" height="19vh" attrs="data-no-animate"/> }}
</div>
{% </slide> %}


{% <slide> %}
## How did we make SWIMBA?
Development was spearheaded by Romeel Davé &amp; Doug Rennehan.
<br>
Tuning the model was my responsibility.

<div class="mermaid fragment" style="transform: translate(1em, -2em);">
<pre>
flowchart LR
Init --> A1{v0.1};
Init --> A2{v0.2};
Init --> A3{v0.3};
A3 --> B1{v1.1};
A3 --> B2{v1.2};
A3 --> B3{v1.3};
B2 -. "For two years..." .-> C{v100}
C --> D1{v101.1};
C --> D2{v101.2};
C --> D3{v101.3};
C --> D4{v101.4};
D1 --> E1{v102.1};
D1 --> E2{v102.2};
D1 --> E3{v102.3};
E3 --> SWIMBA!
style Init fill:darkgreen;
style A3 fill:darkgreen;
style B2 fill:darkgreen;
style C fill:darkgreen;
style D1 fill:darkgreen;
style E3 fill:darkgreen;
style SWIMBA! fill:darkgreen;
classDef bigtext font-size:17pt;
class Init,A1,A2,A3,B1,B2,B3,C,D1,D2,D3,D4,E1,E2,E3,SWIMBA! bigtext;
linkStyle 6 font-size:17pt;
</pre>
</div>

<div class="fragment r-stack">
<img data-src={{ get_url(path=page.colocated_path ~ "figs/CV.svg") }} width=530 height=600 style="transform: translate(9em, -11.3em) scale(0.25);">
<img data-src={{ get_url(path=page.colocated_path ~ "figs/CV.svg") }} width=530 height=600 style="transform: translate(9em, -15.5em) scale(0.25);">
</div>

{% <note> %}
Did I do something clever? swiftemulator? Nope! Brute force baby.

Each step has its own big multipanel plot. I manually picked the next set of parameters based on what I thought would bring the match closer together.
{% </note> %}

{% </slide> %}

{% <slide animate={true} time={2}> %}
## Why did we make SWIMBA?
{% </slide> %}

{% <slide animate={true}> %}
## Why did we make SWIMBA?
<div data-auto-animate-delay="1">

**We want to be able to use machine learning to infer cosmology!**
</div>

{% <columns ncol={2}> %}
<div class="fragment">

### Robustness
- Robust ML models are able to make accurate predictions about unseen physical models
- For example, machine learning techniques tend to have poor robustness when trained on only one model.
- Poor robustness of a model decreases our trust in its results.
</div>
<div class="fragment">

### Model Similarity
- SWIMBA implements much of the same physics as SIMBA. And it produces similar results to SIMBA.
- It stands to reason that a model trained in SIMBA could make good predictions about SWIMBA.
</div>
{% </columns> %}
<div class="fragment">

### Speed
{% <columns ncol={4} widths="1fr 3fr 1.5fr 0.7fr"> %}
<div></div>

- SWIMBA can run much faster than SIMBA.
- This allows us to make larger datasets cheaper!

| SWIMBA | 1000 CPUh |
|-------:|-----------|
| SIMBA  | 4800 CPUh |
<div></div>
{% </columns> %}
</div>
{% </slide> %}

{% <slide> %}
{% <columns ncol={2}> %}
<div class="vcenter">

## CAMELS

{% set red = `<span style="color: var(--red);">` %}
#### {{red}}C</span>osmology and {{red}}A</span>strophysics with {{red}}M</span>achin{{red}}E</span> {{red}}L</span>earning {{red}}S</span>imulations
- Large training dataset including thousands of simulations.
- Varying cosmological parameters so that we can try to predict those.
- Also vary astrophysical parameters to try and smooth over the uncertainty in baryonic physics.

We already have a SIMBA dataset, and I have recently added an analogous SWIMBA dataset!
</div>
<div class="hcenter">
{{ <figure src="camels.jpg" width="35vw" style="margin-bottom: 0;"/> }}
<p style="margin-top: 0;"><small>(Villaescusa-Navarro+21)</small></p>
</div>
{% </columns> %}
{% </slide> %}

{% <slide> %}
{% <columns ncol={2}> %}
{{ <figure src="random_map.png" width="50vw"/> }}
<div class="vcenter">
<div>
Villaescusa-Navarro+21 showed cosmological parameters can be predicted using only the projected maps like this one:
{{ <note n="note that these are early tests"/> }}
{% <columns ncol={2} widths="1.5em 1fr"> %}
<div class="vcenter" style="font-size: 2.5em;">
➔
</div>

|           | *Ω<sub>m</sub>* | *σ<sub>8</sub>* |
|----------:|---------------|---------------|
| Predicted | 0.1498        | 0.9594        |
|    Actual | 0.1414        | 0.9786        |
{% </columns> %}

Now can we take this model, trained on images of SIMBA, and make predictions about SWIMBA?
</div>
</div>
{% </columns> %}

{% <note> %}
This map is a matter projection, but there are a variety of fields we could look at.

We're looking at a projection through a 5Mpc/h wedge through the simulation volume.
{% </note> %}
{% </slide> %}

{% <slide time={30}> %}
{% <columns ncol={2}> %}
<div class="vcenter">

Our preliminary results show...

When our image is of the total matter density,<br>**we can!**

</div>
{{ <figure src="SwimbaSIMBA_Mtot_0.svg" height="80vh"/> }}
{% </columns> %}
{% </slide> %}

{% <slide time={30}> %}
{% <columns ncol={2}> %}
<div class="vcenter">

Unfortunately, quantities more dependent on the baryonic physics (such as temperature)<br>**can't achieve the same robustness**.
</div>
{{ <figure src="SwimbaSIMBA_T_0.svg" height="80vh"/> }}
{% </columns> %}
{% </slide> %}

{% <slide time={5} id="p2"> %}
# Project 2: SWIMBA Generation 2
{% </slide> %}

{% <slide> %}
{% <columns ncol={2}> %}
<div>
Problem: Our simulations are tiny.

- 25 h<sup>-1</sup> Mpc is simply too small to include the largest structures
- Now to be fair, this is by design since we're running 1000s of these small boxes.
<br><br>
<div class="fragment" data-fragment-index="2">

- This slice of a FLAMINGO simulation shows the distribution of dark matter on very large scales (homogeneous and isotropic!)
- The largest structures can reach up to 100 Mpc!
</div>
</div>

<div class="fragment" data-fragment-index="1">
{{ <figure src="flamingo.png"/> }}
<small>Schaye+23</small>
</div>
{% </columns> %}
{% </slide> %}


{% <slide> %}
{{ <figure src="3d.png" height="80vh"/> }}
{% </slide> %}

{% <slide> %}
The CAMELS team has begun work to make a 2<sup>nd</sup> generation suite of simulations, each with a volume of $\\left(50\\,\\mathrm{h^{-1}\\,Mpc}\\right)^3$, 8x that of the original simulations
- 8x the volume means (at least) 8x the cost

{{ <note n="The IllustrisTNG suite is nearing publication and others are well on their way."/> }}

<div class="fragment">

| SWIMBA | 1000 CPUh |
|-------:|-----------|
| SIMBA  | 4800 CPUh |

The speed of SWIMBA makes it an excellent candidate for a larger suite!
</div>
{% </slide> %}

{% <slide animate={true}> %}
## A toolchain optimized for large simulation suites
- Utilize available CPUs as efficiently as possible
- Minimize the peak disk space usage
- Run simulations and create post-processed data products
- Generally applicable to many different simulation codes and many different data products
{% </slide> %}

{% <slide animate={true}> %}
## A toolchain optimized for large simulation suites
I have begin development of such a tool!

A Heterogeneous Task-Based Scheduler for Slurm

<div class="vcenter">
<div class="ljustify">

Features:
- High granularity of tasks
- Task dependencies
- First-class MPI support
- Dynamically generated tasks
- A simple Python interface
</div>
</div>
{% </slide> %}

{% <slide animate={true}> %}
## A toolchain optimized for large simulation suites
{% <columns ncol={2}> %}
<div class="vcenter">

As an example, the tasks for a single simulation might look something like this (simplified).
- Then multiply this by 1000 simulations
</div>

<div class="mermaid">
<pre>
---
config:
  flowchart:
    curve: stepAfter
---
flowchart BT
subgraph ICs[Initial Conditions]
Cleanup --> conversion[Format Conversion] --> IC[Initial Conditions] --> icpower[Initial Power Spectrum]
end
compression[Snapshot Compression] --> Simulation --> conversion
subgraph post_processing[Post-Processing]
direction BT
SubLink --> Subfind
consistent-trees --> Rockstar
power[Power Spectra]
CMD[CAMELS Multifield Dataset]
DisPerSE
end
tape[Move Unneded Data to Tape] --> post_processing --> compression
</pre>
</div>
{% </columns> %}
{% </slide> %}

{% <slide animate={true}> %}
## A toolchain optimized for large simulation suites
{% <columns ncol={2}> %}
<div class="vcenter">

Two packages exist to streamline the creation of these task trees.
- nbody-setup
- camels-post

Put together, these packages form a comprehensive simulation pipeline.
</div>

<div class="mermaid">
<pre>
---
config:
  flowchart:
    curve: stepAfter
---
flowchart BT
subgraph nbody-setup
subgraph ICs[Initial Conditions]
Cleanup --> conversion[Format Conversion] --> IC[Initial Conditions] --> icpower[Initial Power Spectrum]
end
compression[Snapshot Compression] --> Simulation --> conversion
end
subgraph camels-post
direction BT
subgraph post_processing[Post-Processing]
direction BT
SubLink --> Subfind
consistent-trees --> Rockstar
power[Power Spectra]
CMD[CAMELS Multifield Dataset]
DisPerSE
end
tape[Move Unneded Data to Tape] --> post_processing
end
camels-post --> compression
</pre>
</div>
{% </columns> %}
{% </slide> %}

{% <slide animate={true}> %}
## A toolchain optimized for large simulation suites

{% <columns ncol={2}> %}
<div>

#### camels-post
- Combine several of the post-processing tools the CAMELS team uses into a single pipeline
- Version 1 was used to produce data for the SWIMBA and PKDGRAV suites
</div>
<div>

#### nbody-setup
- Generates large suites of N-body simulations
- Version 1 made the N-body suites for SWIMBA and PKDGRAV
</div>
{% </columns> %}
Version 2 of both of these tools will use the task system I am developing!

Version 2 will be tested by generating the Astrid 50 Mpc/h N-body suite and will see further use for the SWIMBA 50 Mpc/h suite!
{% </slide> %}

{% <slide animate={true}> %}
## A toolchain optimized for large simulation suites
[Do we care about the technical details?](@/talks/thesis-proposal/index.md#p3)
{{ <note n="click to SKIP"/> }}
{% </slide> %}

{% <slide> %}
{% <slide time={5}> %}
{{ <note n="GO DOWN!"/> }}
<div class="mermaid">
<pre>
flowchart RL
D --> B --> A
D --> C --> A
</pre>
</div>
{% </slide> %}

{% <slide time={15}> %}
<div class="mermaid">
<pre>
flowchart RL
D --> B --> A
D --> C --> A
classDef Waiting fill:#202020
classDef Pending fill:#6bceb7,color:#000
class B,C,D Waiting
class A Pending
</pre>
</div>

<div class="mermaid fragment">
<pre>
flowchart RL
D --> B --> A
D --> C --> A
classDef Waiting fill:#202020
classDef Running fill:#b72fc6,color:#000
class B,C,D Waiting
class A Running
</pre>
</div>
{% </slide> %}

{% <slide time={30}> %}
{% <columns ncol={2}> %}
<div class="mermaid">
<pre>
flowchart RL
D --> B --> A
D --> C --> A
classDef Waiting fill:#202020
classDef Pending fill:#6bceb7,color:#000
classDef Succeeded fill:#2ab73d,color:#000
class D Waiting
class B,C Pending
class A Succeeded
</pre>
</div>

<div class="mermaid">
<pre>
flowchart RL
D --> B --> A
D --> C --> A
classDef Waiting fill:#202020
classDef Pending fill:#6bceb7,color:#000
classDef DepFailed fill:#87352d
classDef Failed fill:#c63c2f
class B,C,D DepFailed
class A Failed
</pre>
</div>
{% </columns> %}
{% </slide> %}
{% </slide> %}

{% <slide> %}
{% <slide time={15}> %}
{{ <note n="GO DOWN!"/> }}
<div class="mermaid">
<pre>
flowchart RL
D1 --> B1 --> A1
D1 --> C1 --> A1
A1["`A
cpus-per: 32
tasks: 1`"]
B1["`B
cpus-per: 1
tasks: 64`"]
C1["`C
cpus-per: 8
tasks: 8`"]
D1["`D
cpus-per: 1
tasks: 1`"]
D2 --> B2 --> A2
D2 --> C2 --> A2
A2["`A
cpus-per: 32
tasks: 1`"]
B2["`B
cpus-per: 1
tasks: 64`"]
C2["`C
cpus-per: 8
tasks: 8`"]
D2["`D
cpus-per: 1
tasks: 1`"]
D3 --> B3 --> A3
D3 --> C3 --> A3
A3["`A
cpus-per: 32
tasks: 1`"]
B3["`B
cpus-per: 1
tasks: 64`"]
C3["`C
cpus-per: 8
tasks: 8`"]
D3["`D
cpus-per: 1
tasks: 1`"]
</pre>
</div>
{% </slide> %}

{% <slide time={10}> %}
<div class="mermaid">
<pre>
---
config:
  packet:
    bitsPerRow: 64
    rowHeight: 50
  fontSize: 100
---
packet
+128: "free"
</pre>
</div>

<div class="mermaid">
<pre>
flowchart RL
D1 --> B1 --> A1
D1 --> C1 --> A1
A1["`A
cpus-per: 32
tasks: 1`"]
B1["`B
cpus-per: 1
tasks: 64`"]
C1["`C
cpus-per: 8
tasks: 8`"]
D1["`D
cpus-per: 1
tasks: 1`"]
D2 --> B2 --> A2
D2 --> C2 --> A2
A2["`A
cpus-per: 32
tasks: 1`"]
B2["`B
cpus-per: 1
tasks: 64`"]
C2["`C
cpus-per: 8
tasks: 8`"]
D2["`D
cpus-per: 1
tasks: 1`"]
D3 --> B3 --> A3
D3 --> C3 --> A3
A3["`A
cpus-per: 32
tasks: 1`"]
B3["`B
cpus-per: 1
tasks: 64`"]
C3["`C
cpus-per: 8
tasks: 8`"]
D3["`D
cpus-per: 1
tasks: 1`"]
A2 ~~~ D1
A3 ~~~ D2
</pre>
</div>
{% </slide> %}

{% <slide time={30}> %}
<div class="mermaid">
<pre>
---
config:
  packet:
    bitsPerRow: 64
    rowHeight: 50
  fontSize: 100
---
packet
+32: "A"
+32: "A"
+32: "A"
+32: "free"
</pre>
</div>

<div class="mermaid">
<pre>
flowchart RL
D1 --> B1 --> A1
D1 --> C1 --> A1
A1["`A
cpus-per: 32
tasks: 1`"]
B1["`B
cpus-per: 1
tasks: 64`"]
C1["`C
cpus-per: 8
tasks: 8`"]
D1["`D
cpus-per: 1
tasks: 1`"]
D2 --> B2 --> A2
D2 --> C2 --> A2
A2["`A
cpus-per: 32
tasks: 1`"]
B2["`B
cpus-per: 1
tasks: 64`"]
C2["`C
cpus-per: 8
tasks: 8`"]
D2["`D
cpus-per: 1
tasks: 1`"]
D3 --> B3 --> A3
D3 --> C3 --> A3
A3["`A
cpus-per: 32
tasks: 1`"]
B3["`B
cpus-per: 1
tasks: 64`"]
C3["`C
cpus-per: 8
tasks: 8`"]
D3["`D
cpus-per: 1
tasks: 1`"]
A2 ~~~ D1
A3 ~~~ D2
classDef Running fill:#b72fc6,color:#000
class A1,A2,A3 Running
</pre>
</div>
{% </slide> %}

{% <slide time={30}> %}
<div class="mermaid">
<pre>
---
config:
  packet:
    bitsPerRow: 64
    rowHeight: 50
  fontSize: 100
---
packet
+32: "free"
+32: "A"
+32: "A"
+32: "free"
</pre>
</div>

<div class="mermaid">
<pre>
flowchart RL
D1 --> B1 --> A1
D1 --> C1 --> A1
A1["`A
cpus-per: 32
tasks: 1`"]
B1["`B
cpus-per: 1
tasks: 64`"]
C1["`C
cpus-per: 8
tasks: 8`"]
D1["`D
cpus-per: 1
tasks: 1`"]
D2 --> B2 --> A2
D2 --> C2 --> A2
A2["`A
cpus-per: 32
tasks: 1`"]
B2["`B
cpus-per: 1
tasks: 64`"]
C2["`C
cpus-per: 8
tasks: 8`"]
D2["`D
cpus-per: 1
tasks: 1`"]
D3 --> B3 --> A3
D3 --> C3 --> A3
A3["`A
cpus-per: 32
tasks: 1`"]
B3["`B
cpus-per: 1
tasks: 64`"]
C3["`C
cpus-per: 8
tasks: 8`"]
D3["`D
cpus-per: 1
tasks: 1`"]
A2 ~~~ D1
A3 ~~~ D2
classDef Running fill:#b72fc6,color:#000
classDef Succeeded fill:#2ab73d,color:#000
classDef Pending fill:#6bceb7,color:#000
class A1 Succeeded
class A2,A3 Running
class B1,C1 Pending
</pre>
</div>
{{ <note n="In this case we would perhaps like to slot B or C into the 64 free CPUs"/> }}
{{ <note n="The scheduler does NOT do this! Instead it recognizes that those tasks may fit into a single node and waits for that to happen"/> }}
{{ <note n="In general, the scheduler will put tasks into the minimum number of nodes they will fit on to minimize extra network bandwidth"/> }}
{% </slide> %}
{% </slide> %}

{% <slide> %}
#### Not all operations have to be big MPI tasks

```py
from glob import glob
import os

def move_snapshots():
    os.mkdir("./snaps/")
    for s in glob("./snap_*.hdf5"):
        os.rename(s, "./snaps/" + s)
```
Python functions can be sent to another node and be executed, making this as flexible as a bash script<br>(albeit without the bash niceties)
{% </slide> %}

{% <slide> %}
#### Tasks can be generated dynamically

```py
from glob import glob
import os
import sim_engine as se

def run_swift():
    cmd = [
        "swift_mpi",
        "--simba",
        "--threads=32",
        "params.yml",
    ]
    if os.path.exists("restartfiles"):
        cmd.append("--restart")
    return se.Task(cmd, cpus_per_task=32, num_tasks=2)
```
Tasks can generate more tasks!

Generated tasks inherit the dependents of their parent
{% </slide> %}

{% <slide> %}
The Python interface is relatively simple
```py
import sim_engine as se

# snip the previous functions...

tasks = [
    h1 := se.Task("mpi-hello", cpus_per_task=1, num_tasks=32),
    h2 := se.Task("mpi-hello", cpus_per_task=1, num_tasks=8, dependencies=[h1]),
    swift := se.TaskGenerator(run_swift, dependencies=[h2]),
    se.PyTask(move_snapshots),
]

sched = se.Scheduler(tasks)
sched.run()
```
{{ <note n="Sorry Jon"/> }}
{% </slide> %}

{% <slide time={5} id="p3"> %}
## Project 3: Subhalo tracking
{% </slide> %}

{% <slide hidden={true}> %}
Things to talk about
- how do simulations work roughly
- why does that affect our ability to find galaxies
- talk about methods of galaxy finding and current codes
- discuss on-the-fly vs in post
- discuss problems with existing methods, or at least the one I'm trying to solve
- Talk about the proposed method
- Talk about the current implementation in echoes
  - show off some of the movies I've made
- Plans for matching hbt-herons
- Checking performance against VELOCIraptor
- discuss uses for my new method
{% </slide> %}

{% <slide animate={true}> %}
{{ <figure src="colibre_galaxies.png" height="70vh"/> }}
Galaxies from COLIBRE simulations (Schaye+26)
{% </slide> %}

{% <slide animate={true}> %}
{% <columns ncol={2}> %}
<div class="ljustify">
How do we identify these galaxies?

All we know about are the individual resolution elements that comprise them

Particles can be grouped together by
- Position
  - SUBFIND (Springel+01)
- Position + Velocity
  - Rockstar (Behroozi+13)
  - VELOCIraptor (Elahi+19)
- History
  - HBT-HERONS (Moreno+25)
{{ <note n="I'll be talking about history-based galaxy finding"/> }}
</div>
{{ <figure src="colibre_galaxies.png"/> }}
{% </columns> %}
{% </slide> %}

{% <slide animate={true}> %}
### History-based galaxy finding
{% <columns ncol={3} widths="6fr 1fr 6fr"> %}
<div class="rjustify">
<br>
Identify isolated halos in the early universe
<br><br><br>
Track identified halos forward in time, identifying new isolated structure as you go
<br><br><br>
When halos merge, use what you know about previous halos to identify them as substructure within a host halo
</div>
<p></p>
<div>
{{ <figure src="hbt+.jpeg"/> }}
<small>Illustration of the process in HBT+ (Han+18)</small>
</div>
{% </columns> %}
{% </slide> %}

{% <slide animate={true} time={30}> %}
### History-based galaxy finding
{{ <figure src="herons-identification.png"/> }}
<small>Substructure identified using HBT-HERONS (Moreno+25)</small>
{% </slide> %}

{% <slide> %}
{% <columns ncol={2}> %}
<div>

### After the fact
- Finder can be completely independent of the simulation code
- Requires (potentially very large) snapshots to be written
</div>
<div>

### On the fly
- Finder has to be integrated into the simulation code
- Finder can be run on in-memory data, without using up disk space
- Halo/subhalo information can be used to inform galaxy physics
</div>
{% </columns> %}
{% <note> %}
- Current methods are limited by their time resolution.
- Each one has a specific invocation cadence, be it the time between snapshots or the time between OTF invocations.
- Getting high time resolution here is very computationally expensive (and disk-space expensive for in-post)
- Time resolution is important when running, for example, semi-analytic models. In particular, being abole to temporally resolve starbursts is a challenge currently.
{% </note> %}
{% </slide> %}

{% <slide> %}
{% <slide animate={true}> %}
## My method: UTM (unnamed tracking method)
{% <columns ncol={2}> %}
<div class="ljustify">

- History-based
- On-the-fly
- Computationally inexpensive
- High time resolution

<p style="padding-top: 2em" class="fragment" data-fragment-index="1">
I represent structure with a actual particle in the simulation!
</p>
<div class="fragment" data-fragment-index="3">

Based on halos' history, I mark which are central and which are satellites
- Identify halos using the Friends of Friends (FoF) algorithm
- particles represent subhalos within a halo
</div>
</div>

<div class="r-stack">
<div>
{{ <figure src="utm-particles.png"/> }}
</div>
<div class="fragment" data-fragment-index="2">
{{ <figure src="utm-particles2.png"/> }}
</div>
</div>
{% </columns> %}
{{ <note n="Initial structures are found using the FoF that's already built in to the simulation code"/> }}
{{ <note n="when structures merge, the particles are still there so we can still identify them"/> }}
{% </slide> %}

{% <slide bonus={true}> %}
{{ <video src="https://hbt-herons.strw.leidenuniv.nl/videos/fof_formation.mp4" attrs=`data-autoplay loop width=1757 height=957`/> }}
Video from the HBT-HERONS team illustrating the friends-of-friends algorithm
{% </slide> %}

{% <slide bonus={true}> %}
$l_\mathrm{DM} = \sqrt[3]{\frac{m_\mathrm{DM}}{\Omega_\mathrm{CDM}\rho_\mathrm{crit}}}$

$LL = b\cdot l_\mathrm{DM}$

$b = 0.2$ finds virialized halos
{% </slide> %}

{% <slide bonus={true} hidden={true}> %}
$\rho_\mathrm{min} = \frac{\pi}{3\sqrt{2}} \rho_\mathrm{DM}$\
$\rho_\mathrm{DM} = \frac{m_\mathrm{DM}}{\frac{4}{3}\pi (LL/2)^3}$\
$\rho_\mathrm{min} = \frac{\pi}{3\sqrt{2}} \frac{m_\mathrm{DM}}{\frac{4}{3}\pi (LL/2)^3} = \frac{m_\mathrm{DM}\sqrt{2}}{LL^3}$\
$\rho_\mathrm{min} = \frac{m_\mathrm{DM}\sqrt{2}}{\left(b \sqrt[3]{\frac{m_\mathrm{DM}}{\Omega_\mathrm{CDM}\rho_\mathrm{crit}}}\right)^3} = \frac{\sqrt{2}\Omega_\mathrm{CDM}\rho_\mathrm{crit}}{b^3}$
{% </slide> %}

{% </slide> %}

{% <slide animate={true}> %}
## My method: UTM (unnamed tracking method)
Initial implementation in SWIFT!
{{ <video src="BH_9853_tri-axis.mp4" attrs=`data-autoplay loop style="width: 75%;"`/> }}
{{ <note n="The exact spawning criterion needs to be tuned, but the method is mostly in place already"/> }}
{% </slide> %}

{% <slide animate={true}> %}
## My method: UTM (unnamed tracking method)
#### Performance considerations
- It relies primarily on the FoF
  - FoF is faster than a full subhalo finding algorithm like SUBFIND
- We may need to invoke the FoF more often
- Extra particles also carry the cost of actually simulating them
  - There are few of them compared to the total number of particles, so this cost should be relatively small
{{ <note n="Particularly faster than algorithms which perform gravitational binding checks"/> }}
{% </slide> %}

{% <slide animate={true}> %}
## My method: UTM (unnamed tracking method)
#### Performance considerations

SWIFT currently supports subhalo finding on the fly using VELOCIraptor
- VELOCIraptor will be the basis of our performance comparisons
- I will measure the impact on the simulation runtime from running VELOCIraptor vs running with UTM
- Specifically, measuring how often once can invoke VELOCIraptor before it becomes slower than UTM
{{ <note n="VELOCIraptor is one of the phase-space (x + v) finders"/> }}
{% </slide> %}

{% <slide> %}
{% <slide animate={true}> %}
## My method: UTM (unnamed tracking method)
#### Accuracy

HBT-HERONS will be out point of reference
- Method is most alike UTM
- First-class support for SWIFT data
<div class="fragment ljustify">
{% <columns ncol={2}> %}
<div>

Do HBT-HERONS and UTM identify subhalos 1:1?
- What fraction of UTM subhalos are also found by HERONS and vise versa?
- Are there any common characteristics among the unmatched subhalos?
  - If so that means there's probably room for improvement!
</div>
<div>

How to properties of UTM and HERONS subhalos compare?
- Compare global statistics (subhalo mass function) and 1:1 stats for matched subhalos
- Potentially utilize a tool like SOAP (McGibbon+25) to calculate more properties about UTM subhalos
</div>
{% </columns> %}
</div>
{% </slide> %}

{% <slide bonus={true}> %}
## SOAP
Spherical Overdensity and Aperture Processor (McGibbon+25)
- Calculates halo/subhalo properties in a consistent way across multiple finders.
- Could supplement the extremely small number of properties UTM calculates on its own.
{% </slide> %}
{% </slide> %}

{% <slide width="75%" background_mov="background_movie.mp4" id="conclusions"> %}
<div style="background-color: var(--crust);">

## Conclusions
- **SWIMBA** is a remake of SIMBA
  - Dataset meant to enable detailed checks of ML robustness
  - $\sim2000\times(25\\,\mathrm{h^{-1}\\,Mpc})^3$ already simulated
  - $\sim1000\times(50\\,\mathrm{h^{-1}\\,Mpc})^3$ planned
  - Efficient simulation tooling for generating/handling large datasets
- Novel galaxy tracking technique
  - Initial implementation already underway
  - Thorough checks against HBT-HERONS planned
</div>
{% </slide> %}

{% <slide bonus={true}> %}
<div class="elementhcenter" data-id="header">
<h2 class="withbase" style="padding: 0.1em">max circular velocity</h2>
</div>
{{ <figure src="CV.svg" height="90vh" zoom={3} on={[0.65, 1.22]} style="z-index: -1;"/> }}
<div class="withbase" style="position: absolute; left: 10vw; top: 25vh;" data-id="legend_background">
{{ <figure src="CV_legend.svg" height="20vh" attrs="data-no-animate"/> }}
</div>
{% </slide> %}

{% <slide bonus={true}> %}
## max circular velocity
Adaptive softenings in gizmo change the density profile of galaxies.
{{ <figure src="adaptive_fixed.svg" width="100vw"/> }}
{% </slide> %}

{% <slide bonus={true}> %}
{{ <figure src="SwimbaSIMBA_Mtot_1.svg" height="80vh"/> }}
{{ <figure src="SwimbaSIMBA_T_1.svg" height="80vh"/> }}
{% </slide> %}

{% <slide bonus={true}> %}
{{ <figure src="SwimbaSIMBA_Mtot_2345.svg" height="90vh"/> }}
{{ <figure src="SwimbaSIMBA_T_2345.svg" height="90vh"/> }}
{% </slide> %}

{% <slide bonus={true}> %}
## Differences in star formation results...
{{ <figure src="SFR_compare.svg" height="80vh"/> }}
R&P15 = Renzini & Peng 2015, S+16 = Saintonge+2016
{% </slide> %}
