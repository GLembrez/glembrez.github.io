---
theme: default
title: FEDEV
aspectRatio: 16/9
layout: header
columns: 1fr 2fr
shortTitle: Natural Motion Manifolds
subtitle: How understanding the geometry of the trajectory space helps us shape agile and efficient legged locomotion
authorLine: presented by Gabin Lembrez
transition: fade
media:
  - src: /media/img/nmm_render.png
    alt: Natural motion manifold visualization
---

---
layout: media-left
media: /media/img/g1_standing.png
---

# Walking is easy, right?

## Here is a robot. Make it move.  

<style>
h1 {
  font-size: 2.6em;
  margin-bottom: 0.3em;
  line-height: 1.05;
}

h1 + h3 {
  margin-top: 0;
}
</style>

---
layout: none
---

<SlidevVideo
  src="/media/video/g1_kung_fu.mp4"
  class="absolute inset-0 w-full h-full object-contain"
  autoplay
  muted
  controls
  autoreset="slide"
/>

<div class="absolute bottom-4 left-4 z-10 bg-black/60 px-3 py-2 rounded text-sm text-white/80">
  source: youtube.com/@unitreerobotics
</div>

---
layout: image
image: /media/img/g1_grid.png
backgroundSize: cover
---

# Reinforcement Learning:
### Did we solve locomotion ?

<div v-click class="research-question">
  Is it time to throw models away?
</div>

<style>
h1 {
  font-size: 3em;
  margin-bottom: 0.1em;
}

h1 + h3 {
  margin-top: 0;
}

.research-question {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);

  width: 80%;
  padding: 0.8em 1em;
  text-align: center;
  font-size: 2em;
  font-weight: 700;

  background-color: color-mix(
    in srgb,
    var(--background) 80%,
    transparent
  );
  border-radius: 0.1em;
}
</style>

---
layout: media-left
media: 
- /media/img/g1_walking_hopper_overlay.png
- /media/img/mass_spring.png
---
# The hidden geometry of simple models

<v-clicks at="+0">

- Classical locomotion template.
- Conservative nonlinear hybrid model.
    $$
        \left\{ \begin{matrix} \dot x = f(x) & x\in \mathcal{X} \\
        x^+ = \Delta_i(x^-)& x^- \in \mathcal{S}_i \end{matrix} \right. 
    $$
- No existing method that systematically accounts for its intrinsic dynamics
  
</v-clicks>

---
layout: media-left
media: 
  - /media/video/forward_nmm_hops.mp4
---

# Natural Motion Manifolds 

<div class="callout">

**Definition**: A NMM is a two dimensional *invariant* submanifold $\mathcal{M}\subset \mathcal{X}$ on which all evolutions are *periodic* and *conservative*.

</div>


<div class="citation">

Calzolari, D., Della Santina, C. & Albu-Schäffer, A. (2025). Exciting families of passive gaits in an elastic quadruped via natural motion manifold control. The International Journal of Robotics Research. 

</div>

---
layout: media-left
media: 
  - /media/img/nmm_touchdown_preview.png
  - /media/img/nmm_touchdown_continuation.png
  - /media/img/bifurcation1.svg
---
# Continuation of a family of motion 

<v-clicks at="+0">

- The *generator* is the intersection of $\mathcal{M}$ with a Poincaré section $\mathcal{S}$
- Let $r(z)=0$ identify a periodic trajectory $z$.  
    $$ 
        \left.\frac{\partial r}{\partial z}\right|_{z_k} v \implies z_{k+1} = z_k+\delta v
    $$
- *Bifurcation points*: crossing with different families of motion

</v-clicks>
  
---
layout: media-left
media:
    - media/img/generators_full.svg
    - media/img/generators_full_locomotion1.svg
    - media/img/generators_full_locomotion2.svg
    - media/img/generators_full_switch.svg
---
# Navigating the trajectory space

<v-switch unmount>
<template #0>

- Each generator encodes a continuous *family of motion*. 
- Families are connected through bifurcation points. 
- Rich behaviours emerge from hopping in place.

</template>
<template #1>
    <SlidevVideo
        src="/media/video/locomotion_2_and_6.mp4"
        autoplay muted loop controls
    />
</template>
<template #2>
    <SlidevVideo
        src="/media/video/locomotion_4_and_8.mp4"
        autoplay muted loop controls
    />
</template>
<template #3>
    <SlidevVideo
        src="/media/video/switching_2_and_4.mp4"
        autoplay muted loop controls
    />
</template>
</v-switch>


---
layout: media-left
media: 
- /media/video/three_nmm_hops.mp4
- /media/img/actuators.png
---
# Synthesis of complex motion

- *Goal*: design and stabilize a non-periodic reversal maneuver
- *Idea*: Staying close to NMMs generates agile and efficient motion
- *Method*: composition of forward, backward and switching NMMs

---
layout: media-left
media: /media/img/nmm_orbit_transfer.png
---
# One-step NMM capture using MPC

Let $\mathcal{M}_t$ be the target NMM. The *one step capture problem* is:

<v-switch>

<template #0>

$$
    \begin{align*}
    \min_{x,u,E,\phi} &  \quad \int_0^T u^T R u \; dt \\
    s.t. &\quad \dot x = f(x) \\
     &\quad x(0) = x_0 \\
        & \quad x(T) = \mathcal{M}_t (E,\phi) 
    \end{align*}
$$

</template>

<template #1>
<div class="callout">

"Reach $\mathcal{M}_t$ in $T$ seconds using as little actuation as possible"

</div>
</template>

</v-switch>

---
layout: media-left
media: /media/video/nmm_uturn.mp4
---
# Result

<v-clicks>

- Successful reversal by composition of three NMMs. 
- Staying close to the NMMs: *energy efficiency* 
- Invariance of NMMs $\implies$ always ending a step safely

</v-clicks>

---
layout: media-left
media: /media/video/walker_nmm_animation.mp4
---
# Next step: dissipative systems

In practice, legged systems dissipate energy in the ground

<v-click>

<div class="callout">

Compensate the energy loss with an energy injection controller to recover conservation:
$$
\underbrace{\dot x = f(x)}_{passive} + \underbrace{\xi \nabla E}_{injection}
$$

</div>

</v-click>

---
layout: media-left
media: /media/img/ros2_delta_hopper.png
---
# Next step: turning in 3D

- *Goal*: Turning in 3D space by composition between rotation-symmetric NMMs
- *Prerequisite*: finding families of motion satisfying 
  $$\phi (x, T) = \mathcal{R}x$$
---
layout: media-left
media: media/img/generators_full.svg
---
# Conclusion 

- The trajectory space contains useful *structured motion families*. 
- Reinforcement Learning might find such motion through stochastic exploration

<div class="callout">

We can describe and leverage this structure systematically for a fraction of the cost using the model-based approach. 

</div>

---
layout: center
class: text-center
---

# Thank you for your attention!

<style>
h1 {
  font-size: 3em;
  margin: 0;
}
</style>
