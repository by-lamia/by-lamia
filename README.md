<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Lamia Rouf — CSE at BRAC University, Project Management Associate at AdPlay Technology" />
</p>

<p align="center">
  <a href="https://moodly-bd.netlify.app"><img src="assets/buttons/moodly-live.svg" height="40" alt="Try Moodly" /></a>
  <a href="https://www.linkedin.com/in/lamia-rouf-686bb7339"><img src="assets/buttons/linkedin.svg" height="40" alt="LinkedIn" /></a>
  <a href="mailto:lamia.rouf@g.bracu.ac.bd"><img src="assets/buttons/email.svg" height="40" alt="Email" /></a>
  <a href="https://lamia-rouf.netlify.app/"><img src="assets/buttons/portfolio.svg" height="40" alt="Portfolio" /></a>
</p>

<h2><img src="assets/icons/about.svg" width="26" align="top" />&nbsp; About me</h2>

I'm **Lamia**, a Computer Science & Engineering student at **BRAC University** in Dhaka, Bangladesh.

I like building things people actually enjoy using: interfaces that feel like games, tools that solve problems close to home, and research that asks honest questions. My work sits where **product thinking, design and code** meet.

I work as a **Project Management Associate at AdPlay Technology**, across the IT and business teams on games, campaigns and ad tech, and as a **Strategic Planner at Kahini Studios**. Before that I did content research and scripting for a Bengali podcast, so I care about the story as much as the stack.

<h2><img src="assets/icons/now.svg" width="26" align="top" />&nbsp; Right now</h2>

<p align="center"><img src="assets/now.svg" width="100%" alt="Currently: KochuriScan research, PM work at AdPlay, upgrading Moodly" /></p>

<h2><img src="assets/icons/projects.svg" width="26" align="top" />&nbsp; Featured work</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/by-lamia/Moodly-BD"><img src="assets/cards/moodly.svg" width="100%" alt="Moodly" /></a>
      <p align="center">
        <a href="https://moodly-bd.netlify.app"><img src="assets/buttons/view-live.svg" height="36" alt="Live site" /></a>
        <a href="https://github.com/by-lamia/Moodly-BD"><img src="assets/buttons/showcase.svg" height="36" alt="Showcase" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/by-lamia/stroke-lesion-global-attention"><img src="assets/cards/thesis.svg" width="100%" alt="Stroke lesion segmentation, academic research" /></a>
      <p align="center">
        <a href="https://github.com/by-lamia/stroke-lesion-global-attention"><img src="assets/buttons/details.svg" height="36" alt="Read more" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://by-lamia.github.io/al-kaaba-day-night/"><img src="assets/cards/kaaba.svg" width="100%" alt="Al-Kaaba: Day and Night, interactive 3D" /></a>
      <p align="center">
        <a href="https://by-lamia.github.io/al-kaaba-day-night/"><img src="assets/buttons/view-live.svg" height="36" alt="Live site" /></a>
        <a href="#kaaba"><img src="assets/buttons/details.svg" height="36" alt="Read more" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/by-lamia/starry-seasons"><img src="assets/cards/starry-seasons.svg" width="100%" alt="Starry Seasons, Van Gogh style generative art in Python" /></a>
      <p align="center">
        <a href="https://github.com/by-lamia/starry-seasons"><img src="assets/buttons/view-code.svg" height="36" alt="View code" /></a>
        <a href="#starry-seasons"><img src="assets/buttons/details.svg" height="36" alt="Read more" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/cards/kochuriscan.svg" width="100%" alt="KochuriScan" />
      <p align="center">
        <a href="#kochuriscan"><img src="assets/buttons/details.svg" height="36" alt="Read more" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/cards/real-or-fake.svg" width="100%" alt="Real or Fake? product checker" />
      <p align="center"><sub>Coming soon</sub></p>
    </td>
  </tr>
</table>

<details>
<summary><b>Moodly</b> &nbsp;·&nbsp; how it works</summary>
<br>

- Pick how you feel and Moodly suggests music and movies that fit the mood.
- Songs play **inside the site**, so you never get thrown out to another app.
- Three hand-designed themes: **Neon Arcade**, **Starry Night** and **Cat Café**, with game-like buttons and animations.
- I did all of it: UI/UX, front-end and API setup. It's live on Netlify and was recognised by BRAC University.
- The code is private so the design stays original. The public [showcase repo](https://github.com/by-lamia/Moodly-BD) has screenshots and details.

</details>

<details id="thesis">
<summary><b>Stroke lesion segmentation</b> &nbsp;·&nbsp; academic research</summary>
<br>

- **Title:** *Behaviour and Contribution of Global Attention Mechanisms in Tiled 3D Convolutional Neural Networks for Stroke Lesion Segmentation*
- Brain MRI scans are too big for GPU memory, so the network works on **3D tiles**. The question: does global attention, inside a tile or across tiles, really help find stroke lesions?
- Built **five design generations** on one small 3D U-Net, each tested against a **parameter-matched control** on ISLES 2022 and ISLES 2026.
- Context from other tiles changed Dice by only **−0.0049 to +0.0022**. The real gains came from a convolution over neighbouring tiles (+0.0238 in 7 of 7 folds) and global context blocks at every stage (+0.0137 in 7 of 7 folds).

</details>

<details id="kaaba">
<summary><b>Al-Kaaba: Day and Night</b> &nbsp;·&nbsp; how it works</summary>
<br>

- An interactive 3D scene of the Kaaba and Masjid al-Haram that runs in any browser. Drag to walk all the way around it.
- Switch between **daylight** (sun, clouds, pigeons, long shadow) and **night** (stars, crescent moon, glowing lanterns). It opens in day or night based on your clock.
- I put myself in the scene as a pilgrim in a pink hijab. A small tracker counts my **7 rounds of tawaf**, and everyone raises a hand at the Black Stone.
- No 3D engine and no library: one `index.html` on a single canvas, with my own 3D projection, back-face culling and depth sorting.
- [Try it live](https://by-lamia.github.io/al-kaaba-day-night/) &nbsp;·&nbsp; [Code](https://github.com/by-lamia/al-kaaba-day-night)

</details>

<details id="starry-seasons">
<summary><b>Starry Seasons</b> &nbsp;·&nbsp; how it works</summary>
<br>

- A Van Gogh style landscape that paints itself through a year: summer wheat, autumn furrows, winter snow and a starry night.
- Everything is code. No images or drawing tools, just about **34,000 brush strokes a frame**, each placed, coloured and turned by Python.
- The strokes follow **flow fields**: the sky drifts round swirling vortices, the cypress rises in curling flames, and the wheat sways in one long wave of wind.
- Each season has its own life: crows and poppies, falling leaves, snow with chimney smoke, and stars with fireflies.
- The video shows the painting beside its own code, scrolling to the part that is drawing each season.
- [Code and video](https://github.com/by-lamia/starry-seasons)

</details>

<details id="kochuriscan">
<summary><b>KochuriScan</b> &nbsp;·&nbsp; how it works</summary>
<br>

- Pulls **Sentinel-2** and **Sentinel-1 SAR** imagery through Google Earth Engine every 2–3 days.
- Uses vegetation and water indices (NDAVI, NDWI, NDRE) to map water hyacinth (*kochuri pana*) mats and estimate their decay stage.
- Rotting mats drain oxygen from the water, so the dashboard flags **hypoxia risk** before fish start dying.
- Planned stack: Python worker, PostgreSQL + PostGIS, Express.js, React + Mapbox GL.

</details>

<h2><img src="assets/icons/stack.svg" width="26" align="top" />&nbsp; Tech stack</h2>

<p align="center"><img src="assets/tech-stack.svg" width="100%" alt="Programming: Python, C++, HTML, CSS. Web and hosting: Next.js, Vercel, Netlify, VS Code. Design and editing: Figma, Canva Pro, CapCut, InShot, Snapseed. Office: MS Word, Excel, PowerPoint." /></p>

<h2><img src="assets/icons/toolbox.svg" width="26" align="top" />&nbsp; Beyond code</h2>

<p align="center"><img src="assets/beyond-code.svg" width="100%" alt="Project management, BRD and spec writing, UI/UX design, game design and prize plans, Google Ads and Measurement, video editing, podcast research and scripts, data reporting" /></p>

<h2><img src="assets/icons/contact.svg" width="26" align="top" />&nbsp; Let's talk</h2>

Open to internships, product and project roles, and collaborations on things that help people in Bangladesh and beyond.

<p align="center">
  <a href="https://www.linkedin.com/in/lamia-rouf-686bb7339"><img src="assets/buttons/linkedin.svg" height="40" alt="LinkedIn" /></a>
  <a href="mailto:lamia.rouf@g.bracu.ac.bd"><img src="assets/buttons/email.svg" height="40" alt="Email" /></a>
  <a href="https://lamia-rouf.netlify.app/"><img src="assets/buttons/portfolio.svg" height="40" alt="Portfolio" /></a>
</p>

<p align="center"><img src="assets/footer.svg" width="100%" alt="Thanks for drifting by" /></p>
