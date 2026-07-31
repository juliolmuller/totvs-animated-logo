<h1 align="center">
  :gem: Interactive 3D TOTVS Logo
</h1>

<p align="center">
  <a href="#trophy-lessons-learned">Lessons Learned</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#rocket-technologies--resources">Technologies</a>
</p>

<p align="center">
  <img src="https://img.shields.io/static/v1?labelColor=000000&color=012233&label=created%20at&message=july%202026" alt="Creation Date" />

  <img src="https://img.shields.io/github/last-commit/juliolmuller/totvs-animated-logo?label=updated%20at&labelColor=000000&color=012233" alt="Update Date" />

  <img src="https://img.shields.io/static/v1?labelColor=000000&color=012233&label=PRs&message=welcome" alt="Pull Requests Welcome" />

  <img src="https://img.shields.io/github/license/juliolmuller/totvs-animated-logo?labelColor=000000&color=012233" alt="Project License" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4dfb0afd-5d27-4262-b511-3c6ae096d8bb" alt="Demo" />
</p>

This project is a browser-based, interactive 3D recreation of the TOTVS logo. Built with Three.js, it lets you tweak geometry, material, and animation in real time through a control panel — orbit the scene with the mouse, zoom with the scroll wheel, and watch the metallic hexagonal ring spin with dynamic lighting.

> DISCLAIMER: This is an unofficial fan project for learning and experimentation. TOTVS is a registered trademark of its respective owner.

[Check out the page running!](https://juliolmuller.github.io/totvs-animated-logo)

## :trophy: Lessons Learned

- Procedurally generating a rounded hexagonal shape with quadratic Bézier curves in 2D;
- Extruding a 2D shape with beveled edges using `THREE.ExtrudeGeometry`;
- Creating hollow solids by subtracting an inner contour via `Shape.holes`;
- Applying `MeshPhysicalMaterial` for metallic, clear-coated surfaces with realistic lighting;
- Building an interactive parameter panel with `lil-gui` and rebuilding geometry on the fly;
- Setting up orbital camera controls and animated directional lighting for a polished 3D scene;

## :rocket: Technologies & Resources

- HTML & CSS
- JavaScript (ES Modules)
- [WebGL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)
- [Three.js](https://threejs.org/)
- [lil-gui](https://lil-gui.georgealways.com/)
- [OrbitControls](https://threejs.org/docs/#examples/en/controls/OrbitControls) (Three.js addon)

---

:star2: Feel free to submit pull requests to improve this project.
