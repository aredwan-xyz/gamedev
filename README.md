<div align="center">

<img src="assets/banner.jpg" alt="Awesome Game Development Banner" width="100%">

# 🎮 Awesome Game Development

### The ultimate, curated collection of game engines, frameworks, tools, assets, and learning resources for game developers.

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

[**Engines**](#-game-engines) · [**Art & Assets**](#-art--assets) · [**Audio**](#-audio--music) · [**Design**](#-game-design--theory) · [**Code**](#-programming-languages--frameworks) · [**Learn**](#-learning--tutorials) · [**Contribute**](#-contributing)

---

</div>

> **What is this?** A hand-picked, organized, and actively maintained list of the very best resources for game development — from engines and art tools to marketing strategies and accessibility guidelines. Whether you're building your first Pong clone or shipping a AAA title, this is your compass.

## 📋 Table of Contents

<details>
<summary><b>Click to expand full Table of Contents</b></summary>

- [🚀 Game Engines](#-game-engines)
  - [General Purpose (2D & 3D)](#general-purpose-2d--3d)
  - [2D-Focused Engines](#2d-focused-engines)
  - [3D-Focused Engines](#3d-focused-engines)
  - [Fantasy Consoles & Retro](#fantasy-consoles--retro)
  - [Web & HTML5 Engines](#web--html5-engines)
  - [ECS Frameworks](#ecs-frameworks)
- [🖥 Programming Languages & Frameworks](#-programming-languages--frameworks)
- [🎨 Art & Assets](#-art--assets)
  - [2D Art & Pixel Art](#2d-art--pixel-art)
  - [2D Animation & Skeletal](#2d-animation--skeletal)
  - [3D Modeling & Sculpting](#3d-modeling--sculpting)
  - [3D Animation](#3d-animation)
  - [Textures, Materials & Shaders](#textures-materials--shaders)
  - [VFX & Particles](#vfx--particles)
  - [Free Asset Repositories](#free-asset-repositories)
  - [Fonts for Games](#fonts-for-games)
- [🎵 Audio & Music](#-audio--music)
  - [Audio Middleware](#audio-middleware)
  - [Music Creation (DAWs)](#music-creation-daws)
  - [Sound Effects & Generators](#sound-effects--generators)
  - [Free Audio Resources](#free-audio-resources)
- [🎮 Game Design & Theory](#-game-design--theory)
  - [Essential Books](#essential-books)
  - [Design Tools](#design-tools)
- [🗺 Level Design & World Building](#-level-design--world-building)
- [🧠 AI & Procedural Generation](#-ai--procedural-generation)
  - [Pathfinding](#pathfinding)
  - [Procedural Generation](#procedural-generation)
  - [Narrative & Dialogue AI](#narrative--dialogue-ai)
  - [ML & LLM Integration](#ml--llm-integration)
- [📐 Physics Engines](#-physics-engines)
- [🎭 UI / UX Frameworks](#-ui--ux-frameworks)
- [🌐 Networking & Multiplayer](#-networking--multiplayer)
- [🔧 Version Control & Collaboration](#-version-control--collaboration)
- [🧪 Testing, Debugging & Profiling](#-testing-debugging--profiling)
- [📦 Build, CI/CD & Distribution](#-build-cicd--distribution)
- [📱 Platform SDKs & XR](#-platform-sdks--xr)
- [♿ Accessibility](#-accessibility)
- [💰 Marketing, Analytics & Monetization](#-marketing-analytics--monetization)
- [📚 Learning & Tutorials](#-learning--tutorials)
  - [Courses & Structured Learning](#courses--structured-learning)
  - [YouTube Channels](#youtube-channels)
  - [Blogs & Written Tutorials](#blogs--written-tutorials)
  - [Game Jams](#game-jams)
  - [Communities](#communities)
- [🤝 Contributing](#-contributing)

</details>

---

## 🚀 Game Engines

### General Purpose (2D & 3D)
*Full-featured engines capable of handling both 2D and 3D projects.*

- **[Godot Engine](https://godotengine.org/)** — Free, open-source engine with a dedicated 2D pipeline and a rapidly maturing 3D renderer. *(GDScript, C#, C++, GDExtension)*
- **[Unity](https://unity.com/)** — Industry standard for mobile, indie, and mid-tier games. Massive asset store and ecosystem. *(C#)*
- **[Unreal Engine](https://www.unrealengine.com/)** — The AAA powerhouse. Nanite, Lumen, MetaHumans, and visual scripting via Blueprints. *(C++, Blueprints)*
- **[Stride](https://www.stride3d.net/)** — Open-source C# game engine with a full editor, formerly Xenko (by Silicon Studio). *(C#)*
- **[Flax Engine](https://flaxengine.com/)** — Modern engine with a Unreal-like editor, open-source, excellent C# and C++ support. *(C#, C++)*
- **[O3DE (Open 3D Engine)](https://o3de.org/)** — Apache-licensed AAA engine backed by the Linux Foundation, successor to Amazon Lumberyard. *(C++, Lua, Python)*

### 2D-Focused Engines
- **[GameMaker](https://gamemaker.io/)** — Iconic 2D engine behind *Undertale*, *Hyper Light Drifter*, and *Katana ZERO*. *(GML, Visual)*
- **[Defold](https://defold.com/)** — Zero-setup, cross-platform 2D engine with incredibly small build sizes. Backed by King. *(Lua)*
- **[Cocos2d-x](https://www.cocos.com/en)** — Battle-tested cross-platform 2D engine used in thousands of mobile titles. *(C++, JavaScript, Lua)*
- **[Solar2D](https://solar2d.com/)** — Free, open-source 2D framework (formerly Corona SDK) for rapid mobile game dev. *(Lua)*
- **[HaxeFlixel](https://haxeflixel.com/)** — Cross-platform 2D engine in Hax, inspired by the original Flixel. *(Haxe)*
- **[Heaps.io](https://heaps.io/)** — High-performance 2D/3D game framework used to build *Dead Cells*. *(Haxe)*

### 3D-Focused Engines
- **[Fyrox](https://fyrox.rs/)** — Feature-rich open-source 3D game engine written in Rust with a full scene editor. *(Rust)*
- **[Panda3D](https://www.panda3d.org/)** — Mature open-source 3D engine developed by Disney and CMU. *(Python, C++)*
- **[jMonkeyEngine](https://jmonkeyengine.org/)** — Full-featured 3D game engine for Java developers. *(Java)*
- **[Torque 3D](https://torque3d.org/)** — Open-source 3D engine with a long heritage in indie game development. *(C++, TorqueScript)*

### Fantasy Consoles & Retro
*Intentionally constrained environments that spark creativity.*
- **[PICO-8](https://www.lexaloffle.com/pico-8.php)** — The original fantasy console. 128x128 resolution, 16 colors, built-in code/sprite/map/sound editors. *(Lua)*
- **[TIC-80](https://tic80.com/)** — Open-source alternative to PICO-8 with multiple language support. *(Lua, JS, Fennel, Moonscript, Wren, Squirrel)*
- **[Pixel Vision 8](https://pixelvision8.itch.io/pv8)** — Customizable fantasy console focused on building retro-style games. *(Lua, C#)*
- **[LIKO-12](https://liko-12.github.io/)** — Open-source fantasy computer with a built-in operating system. *(Lua)*

### Web & HTML5 Engines
- **[Phaser](https://phaser.io/)** — The leading HTML5 game framework. Huge community, excellent docs. *(JavaScript, TypeScript)*
- **[PixiJS](https://pixijs.com/)** — Blazing fast 2D WebGL renderer, often used as a rendering backend. *(JavaScript, TypeScript)*
- **[Babylon.js](https://www.babylonjs.com/)** — Powerful, feature-complete 3D engine for the web by Microsoft. *(JavaScript, TypeScript)*
- **[Three.js](https://threejs.org/)** — The definitive 3D library for the web. Not a game engine, but foundational. *(JavaScript)*
- **[PlayCanvas](https://playcanvas.com/)** — Cloud-hosted WebGL game engine with a collaborative editor. *(JavaScript)*
- **[Excalibur.js](https://excaliburjs.com/)** — Friendly TypeScript 2D game engine for the web. *(TypeScript)*

### ECS Frameworks
*Entity-Component-System architectures for building engines from scratch.*
- **[Bevy](https://bevyengine.org/)** — Data-driven ECS game engine in Rust. Rapidly growing, vibrant community. *(Rust)*
- **[EnTT](https://github.com/skypjack/entt)** — Header-only, incredibly fast ECS library for C++. *(C++)*
- **[Flecs](https://www.flecs.dev/)** — Fast, lightweight ECS with a REST API and web-based explorer. *(C, C++)*
- **[Arch](https://github.com/genaray/Arch)** — High-performance C# ECS with support for .NET and Unity. *(C#)*

---

## 🖥 Programming Languages & Frameworks

| Language | Strengths in Gamedev | Key Engines / Frameworks |
|---|---|---|
| **C++** | Maximum performance, low-level hardware access | Unreal, O3DE, custom engines |
| **C#** | Versatile, garbage-collected, strong tooling | Unity, Godot, Stride, MonoGame |
| **Rust** | Memory safety without GC, fearless concurrency | Bevy, Fyrox, Macroquad |
| **Lua** | Ultra-lightweight embedding, rapid prototyping | LÖVE, Defold, PICO-8, Roblox |
| **Python** | Rapid prototyping, tool scripting, ML/AI | Panda3D, Pygame, Ren'Py |
| **GDScript** | Purpose-built for Godot, Python-like syntax | Godot Engine |
| **Haxe** | Transpiles to C++, JS, C#, Java; true cross-platform | Heaps.io, HaxeFlixel |
| **JavaScript/TS** | Web-native, instant distribution, zero install | Phaser, Babylon.js, Three.js |
| **Java** | Cross-platform, mature ecosystem | LibGDX, jMonkeyEngine |
| **GML** | Designed for GameMaker, beginner-friendly | GameMaker |

**Notable Frameworks (not full engines):**
- **[Raylib](https://www.raylib.com/)** — Simple, no-frills C library for learning and prototyping games. Bindings in 70+ languages. *(C)*
- **[MonoGame](https://monogame.net/)** — Spiritual successor to XNA. Used to build *Celeste*, *Stardew Valley*. *(C#)*
- **[LibGDX](https://libgdx.com/)** — Mature cross-platform Java framework for 2D/3D games. *(Java, Kotlin)*
- **[LÖVE](https://love2d.org/)** — Delightful 2D game framework. Tiny, fast, and perfect for game jams. *(Lua)*
- **[Pygame](https://www.pygame.org/)** — The classic Python game library. Best for learning and small projects. *(Python)*
- **[Macroquad](https://macroquad.rs/)** — Simple and easy-to-use Rust game library inspired by Raylib. *(Rust)*
- **[Ren'Py](https://www.renpy.org/)** — The standard engine for visual novels, used by thousands of titles. *(Python)*
- **[SFML](https://www.sfml-dev.org/)** — Simple, fast multimedia library for C++ with bindings in many languages. *(C++)*
- **[SDL](https://www.libsdl.org/)** — The cross-platform foundation layer used by Valve, Blizzard, and many engines. *(C)*

---

## 🎨 Art & Assets

### 2D Art & Pixel Art
- **[Aseprite](https://www.aseprite.org/)** — Industry-standard animated sprite editor and pixel art tool. *(Paid / open-source build)*
- **[Krita](https://krita.org/)** — Professional open-source painting program for concept art, illustration, and textures. *(Free)*
- **[Piskel](https://www.piskelapp.com/)** — Free online/offline pixel art and animated sprite editor. *(Free)*
- **[Pyxel Edit](https://pyxeledit.com/)** — Pixel art editor with powerful tilemap support. *(Paid)*
- **[GraphicsGale](https://graphicsgale.com/)** — Lightweight animation editor for pixel art, now freeware. *(Free)*
- **[Pixelorama](https://orama-interactive.itch.io/pixelorama)** — Open-source pixel art editor built with Godot. *(Free)*
- **[TexturePacker](https://www.codeandweb.com/texturepacker)** — Create optimized sprite sheets and texture atlases. *(Paid)*

### 2D Animation & Skeletal
- **[Spine](https://esotericsoftware.com/)** — Industry-leading 2D skeletal animation for games. *(Paid)*
- **[DragonBones](https://dragonbones.github.io/)** — Free, open-source 2D skeletal animation and interactive content creation. *(Free)*
- **[Spriter 2 (Brashmonkey)](https://brashmonkey.com/)** — Modular 2D animation tool with automatic mesh deformation. *(Paid)*
- **[COA Tools](https://github.com/ndee85/coa_tools)** — Open-source 2D cutout animation tool addon for Blender. *(Free)*

### 3D Modeling & Sculpting
- **[Blender](https://www.blender.org/)** — The free, open-source 3D creation suite. Modeling, sculpting, rigging, animation, rendering, compositing. *(Free)*
- **[ZBrush](https://www.maxon.net/en/zbrush)** — The industry standard for high-poly digital sculpting. *(Paid)*
- **[Blockbench](https://www.blockbench.net/)** — Free low-poly and voxel model editor. Popular for Minecraft modding. *(Free)*
- **[MagicaVoxel](https://ephtracy.github.io/)** — Lightweight voxel art editor and path tracing renderer. *(Free)*
- **[ArmorPaint](https://armorpaint.org/)** — Open-source 3D PBR texture painting tool, alternative to Substance Painter. *(Free)*
- **[Dust3D](https://dust3d.org/)** — Quick 3D modeling tool. Auto-UV, auto-rigging, great for game asset prototyping. *(Free)*

### 3D Animation
- **[Mixamo](https://www.mixamo.com/)** — Free 3D character auto-rigging and animation library by Adobe. *(Free)*
- **[Cascadeur](https://cascadeur.com/)** — AI-assisted 3D keyframe animation software with physics-based tools. *(Freemium)*
- **[AccuRIG](https://actorcore.reallusion.com/auto-rig)** — AI auto-rigging tool for humanoid characters by Reallusion. *(Free)*

### Textures, Materials & Shaders
- **[Substance 3D (Adobe)](https://www.adobe.com/products/substance3d.html)** — Industry-standard suite: Painter, Designer, Sampler, Stager. *(Paid)*
- **[Material Maker](https://www.materialmaker.org/)** — Open-source procedural PBR material maker built with Godot. *(Free)*
- **[Shader Graph (Unity)](https://unity.com/features/shader-graph)** — Node-based shader editor built into Unity. *(Free with Unity)*
- **[Shadertoy](https://www.shadertoy.com/)** — Social platform for sharing and learning GLSL shaders. *(Free)*
- **[The Book of Shaders](https://thebookofshaders.com/)** — Gentle, interactive guide to GLSL fragment shaders. *(Free)*

### VFX & Particles
- **[Effekseer](https://effekseer.github.io/en/)** — Free, open-source particle effects tool with engine integrations (Unity, UE, Godot). *(Free)*
- **[Particle Park](https://particle-park.com/)** — Free online visual particle editor for quick prototyping. *(Free)*
- **[Niagara (Unreal)](https://dev.epicgames.com/documentation/en-us/unreal-engine/niagara-visual-effects)** — Unreal Engine's next-gen VFX system. *(Free with Unreal)*
- **[VFX Graph (Unity)](https://unity.com/features/visual-effect-graph)** — GPU-based node visual effect graph for Unity. *(Free with Unity)*

### Free Asset Repositories
- **[Kenney.nl](https://kenney.nl/assets)** — Thousands of CC0 game assets (2D, 3D, audio, UI). The "Asset Jesus." *(CC0)*
- **[OpenGameArt](https://opengameart.org/)** — Massive repository of free game art, music, and sound effects. *(Various licenses)*
- **[Poly Haven](https://polyhaven.com/)** — High-quality CC0 HDRIs, textures, and 3D models. *(CC0)*
- **[itch.io Game Assets](https://itch.io/game-assets)** — Huge marketplace with many free asset packs from indie creators. *(Various)*
- **[Quaternius](https://quaternius.com/)** — Free CC0 low-poly 3D model packs. *(CC0)*
- **[Mixkit](https://mixkit.co/)** — Free HD video clips, music, and sound effects. *(Free license)*
- **[Ambientcg](https://ambientcg.com/)** — Free CC0 PBR materials, HDRIs, and 3D models. *(CC0)*
- **[Game-icons.net](https://game-icons.net/)** — 4,000+ free SVG game icons. *(CC BY 3.0)*

### Fonts for Games
- **[Google Fonts](https://fonts.google.com/)** — Massive open-source font library. *(Free)*
- **[Fontstruct](https://fontstruct.com/)** — Build pixel-perfect bitmap fonts online. *(Free)*
- **[Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P)** — Classic arcade/pixel font. *(Free)*
- **[FontForge](https://fontforge.org/)** — Open-source font editor for creating custom game typefaces. *(Free)*

---

## 🎵 Audio & Music

### Audio Middleware
- **[FMOD](https://www.fmod.com/)** — Adaptive audio engine with deep integration into Unity, Unreal, Godot, and more. *(Free for indie)*
- **[Wwise](https://www.audiokinetic.com/en/products/wwise/)** — The most comprehensive interactive audio middleware. *(Free for indie)*
- **[Fabric](https://www.tazman-audio.co.uk/)** — Modular audio middleware for Unity. *(Paid)*

### Music Creation (DAWs)
- **[LMMS](https://lmms.io/)** — Free, open-source digital audio workstation. Excellent for chiptune and game music. *(Free)*
- **[Bosca Ceoil](https://boscaceoil.net/)** — Dead-simple free music creation tool designed specifically for games. *(Free)*
- **[Audacity](https://www.audacityteam.org/)** — Free, open-source multi-track audio recording and editing. *(Free)*
- **[Reaper](https://www.reaper.fm/)** — Professional DAW with a generous evaluation license. *(Paid, free eval)*
- **[BeepBox](https://www.beepbox.co/)** — Free online chiptune music editor. Zero install. *(Free)*

### Sound Effects & Generators
- **[Bfxr](https://www.bfxr.net/)** — Browser-based retro game sound effect generator. *(Free)*
- **[jsfxr](https://sfxr.me/)** — Web port of sfxr with a modern UI for quick sound effects. *(Free)*
- **[ChipTone](https://sfbgames.itch.io/chiptone)** — Free online tool for generating vintage-style sound effects. *(Free)*
- **[LabChirp](https://labbed.itch.io/labchirp)** — Advanced sound effect generator with precise waveform control. *(Free)*

### Free Audio Resources
- **[FreeSound](https://freesound.org/)** — Massive collaborative database of CC-licensed audio samples. *(Various CC)*
- **[OpenGameArt (Audio)](https://opengameart.org/art-search-advanced?field_art_type_tid%5B%5D=13)** — Community-sourced game music and sound effects. *(Various)*
- **[Incompetech](https://incompetech.com/)** — Royalty-free music by Kevin MacLeod, used in tens of thousands of videos and games. *(CC BY)*
- **[Pixabay Music](https://pixabay.com/music/)** — Free music and sound effects for any project. *(Pixabay License)*

---

## 🎮 Game Design & Theory

### Essential Books
- **[The Art of Game Design](https://www.schellgames.com/art-of-game-design/)** — By Jesse Schell. The most cited book on game design, organized around 100+ "lenses."
- **[A Theory of Fun for Game Design](https://www.theoryoffun.com/)** — By Raph Koster. Why games are fun and how to make them better.
- **[Game Feel](http://www.game-feel.com/)** — By Steve Swink. A deep dive into the tactile sensation of interacting with virtual game worlds.
- **[Level Up! The Guide to Great Video Game Design](https://www.wiley.com/en-us/Level+Up%21+The+Guide+to+Great+Video+Game+Design%2C+3rd+Edition-p-9781119863328)** — By Scott Rogers. Practical guide to every aspect of game design.
- **[Rules of Play](https://mitpress.mit.edu/9780262240451/rules-of-play/)** — By Salen & Zimmerman. The academic foundation for game design theory.
- **[Game Programming Patterns](https://gameprogrammingpatterns.com/)** — By Robert Nystrom. Free web book on software architecture patterns for games.
- **[Game Mechanics: Advanced Game Design](https://www.oreilly.com/library/view/game-mechanics-advanced/9780132946742/)** — By Ernest Adams & Joris Dormans. Deep exploration of systemic game mechanics.

### Design Tools
- **[Machinations](https://machinations.io/)** — Visual platform for designing, balancing, and simulating game economies. *(Freemium)*
- **[Miro](https://miro.com/)** — Collaborative whiteboard ideal for brainstorming, mind mapping, and GDD creation. *(Freemium)*
- **[Notion](https://www.notion.so/)** — All-in-one workspace used widely as a Game Design Document (GDD) tool. *(Freemium)*
- **[Twine](https://twinery.org/)** — Open-source tool for creating interactive, nonlinear stories and branching narratives. *(Free)*
- **[Articy:draft](https://www.articy.com/)** — Professional tool for game narrative design and dialogue trees. *(Paid)*

---

## 🗺 Level Design & World Building

- **[Tiled](https://www.mapeditor.org/)** — The standard free, open-source 2D tilemap editor. Exports to JSON/XML/TMX. *(Free)*
- **[LDtk](https://ldtk.io/)** — Modern, intuitive 2D level editor by the creator of *Dead Cells*. Designed for indie devs. *(Free)*
- **[TrenchBroom](https://trenchbroom.github.io/)** — Cross-platform Quake-style BSP level editor for 3D brush-based mapping. *(Free)*
- **[ProBuilder (Unity)](https://unity.com/features/probuilder)** — Build, edit, and texture 3D geometry directly in the Unity editor. *(Free with Unity)*
- **[World Machine](https://www.world-machine.com/)** — Procedural terrain generation and texturing for landscapes. *(Freemium)*
- **[Gaea](https://quadspinner.com/)** — Node-based terrain generation with erosion, snow, and geological simulation. *(Freemium)*
- **[Dungeondraft](https://dungeondraft.net/)** — Beautiful 2D map-making tool. Originally for tabletop RPGs, excellent for game prototyping. *(Paid)*

---

## 🧠 AI & Procedural Generation

### Pathfinding
- **[A* Pathfinding Project](https://arongranberg.com/astar/)** — High-performance pathfinding for Unity with grid, navmesh, and point graphs. *(Free/Pro)*
- **[Recast & Detour](https://github.com/recastnavigation/recastnavigation)** — Industry-standard navmesh generation and pathfinding (used in Unreal, Unity). *(Free)*
- **[Flowfield Pathfinding](https://leifnode.com/2013/12/flow-field-pathfinding/)** — Algorithm for RTS-style mass unit pathfinding. *(Concept/Tutorial)*

### Procedural Generation
- **[Wave Function Collapse](https://github.com/mxgmn/WaveFunctionCollapse)** — Generate tilemap or bitmap output from a single example. *(Free)*
- **[FastNoise2](https://github.com/Auburn/FastNoise2)** — Modular node-based noise generation library (Perlin, Simplex, Cellular). *(Free)*
- **[libnoise](http://libnoise.sourceforge.net/)** — C++ library for generating coherent noise, great for terrain. *(Free)*
- **[Houdini (SideFX)](https://www.sidefx.com/)** — The professional standard for procedural content creation in games and film. *(Free for indie)*
- **[Dungeon Generation Algorithms](https://www.boristhebrave.com/2020/09/12/dungeon-generation-algorithms/)** — Comprehensive overview of PCG algorithms for dungeons. *(Tutorial)*

### Narrative & Dialogue AI
- **[Ink](https://www.inklestudios.com/ink/)** — Open-source scripting language for interactive narrative by Inkle Studios (*80 Days*, *Heaven's Vault*). *(Free)*
- **[Yarn Spinner](https://yarnspinner.dev/)** — Dialogue system for Unity and Godot, inspired by Twine. *(Free)*
- **[Dialogue System for Unity](https://www.pixelcrushers.com/dialogue-system/)** — Comprehensive quest and dialogue framework. *(Paid)*

### ML & LLM Integration
- **[Unity ML-Agents](https://unity.com/products/machine-learning-agents)** — Train intelligent game agents using reinforcement learning in Unity. *(Free)*
- **[Hugging Face for Games](https://huggingface.co/blog/unity-api)** — Integrate open-source ML models (LLMs, speech, vision) into game engines. *(Free)*
- **[Inworld AI](https://inworld.ai/)** — AI-driven NPCs with personality, memory, and contextual dialogue. *(Freemium)*

---

## 📐 Physics Engines

- **[Box2D](https://box2d.org/)** — The standard 2D rigid-body physics engine. Used by Angry Birds, Limbo, and many engines. *(Free)*
- **[Chipmunk2D](https://chipmunk-physics.net/)** — Lightweight, fast 2D physics library. *(Free)*
- **[Bullet Physics](https://pybullet.org/wordpress/)** — Open-source 3D physics engine used in Blender, GTA, and film VFX. *(Free)*
- **[Jolt Physics](https://github.com/jrouwe/JoltPhysics)** — Modern, high-performance 3D physics engine written in C++. Used by Horizon Forbidden West. *(Free)*
- **[Rapier](https://rapier.rs/)** — Fast 2D and 3D physics engine for Rust and JavaScript (via WASM). *(Free)*
- **[NVIDIA PhysX](https://developer.nvidia.com/physx-sdk)** — AAA-grade physics engine, now open-source. *(Free)*
- **[Havok](https://www.havok.com/)** — The physics engine behind Halo, Zelda: Tears of the Kingdom, and countless AAA titles. *(Paid/Licensed)*

---

## 🎭 UI / UX Frameworks

- **[Dear ImGui](https://github.com/ocornut/imgui)** — Immediate-mode GUI for debug tools, editors, and in-game overlays. C++ with many bindings. *(Free)*
- **[Noesis GUI](https://www.noesisengine.com/)** — XAML-based UI framework for Unity, Unreal, and native. *(Freemium)*
- **[UI Toolkit (Unity)](https://docs.unity3d.com/Manual/UIElements.html)** — Unity's modern retained-mode UI system using USS/UXML. *(Free with Unity)*
- **[UMG (Unreal)](https://dev.epicgames.com/documentation/en-us/unreal-engine/umg-ui-designer)** — Unreal Motion Graphics for in-game UIs. *(Free with Unreal)*
- **[Nuclex](https://nuclexframework.codeplex.com/)** — Lightweight game UI framework for C++. *(Free)*
- **[RmlUi](https://github.com/mikke89/RmlUi)** — Render HTML/CSS-based UI in C++ game engines. *(Free)*

---

## 🌐 Networking & Multiplayer

- **[Mirror](https://mirror-networking.com/)** — High-level networking library for Unity. Successor to UNet. *(Free)*
- **[Fish-Net](https://fish-networking.gitbook.io/)** — Feature-rich Unity networking solution, competitor to Mirror with prediction. *(Free)*
- **[Photon Engine](https://www.photonengine.com/)** — World's #1 independent cross-platform multiplayer service. *(Freemium)*
- **[Nakama](https://heroiclabs.com/)** — Open-source game server for social, matchmaking, leaderboards, and realtime multiplayer. *(Free/Enterprise)*
- **[Colyseus](https://colyseus.io/)** — Authoritative multiplayer framework for Node.js. *(Free)*
- **[Steam Networking](https://partner.steamgames.com/doc/features/networking)** — Valve's free relay networking with NAT traversal for Steam games. *(Free)*
- **[Epic Online Services (EOS)](https://dev.epicgames.com/en-US/services)** — Free cross-platform services: lobbies, voice, anti-cheat, and matchmaking. *(Free)*
- **[LiteNetLib](https://github.com/RevenantX/LiteNetLib)** — Lightweight reliable UDP library for .NET/Mono. *(Free)*
- **[Netcode for GameObjects (Unity)](https://docs-multiplayer.unity3d.com/)** — Unity's official networking framework. *(Free with Unity)*
- **[WebRTC](https://webrtc.org/)** — Real-time peer-to-peer communication standard, useful for browser multiplayer. *(Free)*

---

## 🔧 Version Control & Collaboration

> [!IMPORTANT]
> Standard Git does not handle large binary assets (models, textures, audio) well. Game teams need specialized tooling.

- **[Git](https://git-scm.com/)** — The foundational version control system. Essential, but pair it with LFS for games. *(Free)*
- **[Git LFS](https://git-lfs.com/)** — Git extension for versioning large binary files (textures, audio, models). *(Free)*
- **[Perforce Helix Core](https://www.perforce.com/products/helix-core)** — The VCS used by most AAA studios. Handles massive binary repos natively. *(Free for small teams)*
- **[Plastic SCM (Unity)](https://www.plasticscm.com/)** — Version control by Unity with visual branching and a game-friendly workflow. *(Free for Unity users)*
- **[Anchorpoint](https://www.anchorpoint.app/)** — Git-based version control with a visual UI, designed specifically for game artists. *(Freemium)*
- **[GitHub Desktop](https://desktop.github.com/)** — Simple GUI for Git, good for designers and artists on teams. *(Free)*

---

## 🧪 Testing, Debugging & Profiling

- **[RenderDoc](https://renderdoc.org/)** — Free, open-source GPU frame debugger. Supports Vulkan, D3D11/12, OpenGL. *(Free)*
- **[Tracy Profiler](https://github.com/wolfpld/tracy)** — Real-time, nanosecond-resolution frame profiler for C, C++, Lua, and more. *(Free)*
- **[PIX](https://devblogs.microsoft.com/pix/)** — Performance tuning and debugging for DirectX games on Windows and Xbox. *(Free)*
- **[Intel GPA](https://www.intel.com/content/www/us/en/developer/tools/graphics-performance-analyzers/overview.html)** — Graphics performance analysis for optimizing rendering workloads. *(Free)*
- **[Unity Profiler](https://docs.unity3d.com/Manual/Profiler.html)** — Built-in CPU, GPU, memory, and rendering profiler. *(Free with Unity)*
- **[Unreal Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine)** — Unreal's standalone telemetry and profiling tool. *(Free with Unreal)*
- **[Superluminal](https://superluminal.eu/)** — Low-overhead C/C++ CPU profiler for game studios. *(Paid)*
- **[Unity Test Framework](https://docs.unity3d.com/Packages/com.unity.test-framework@latest)** — NUnit-based unit and integration testing for Unity. *(Free with Unity)*
- **[Godot GDUnit4](https://github.com/MikeSchulze/gdUnit4)** — Unit testing framework for Godot 4.x. *(Free)*

---

## 📦 Build, CI/CD & Distribution

- **[Steamworks SDK](https://partner.steamgames.com/)** — Official SDK for publishing, achievements, workshop, and DRM on Steam. *(Free)*
- **[itch.io](https://itch.io/)** — Indie-friendly platform for distributing and selling games. *(Free / revenue share)*
- **[Butler (itch.io)](https://itch.io/docs/butler/)** — Command-line tool for pushing builds to itch.io with delta patching. *(Free)*
- **[GOG Galaxy SDK](https://docs.gog.com/galaxyapi/)** — SDK for DRM-free distribution on GOG. *(Free)*
- **[GameCI](https://game.ci/)** — GitHub Actions for Unity: automated builds, testing, and deployment. *(Free)*
- **[Fastlane](https://fastlane.tools/)** — Automate iOS and Android builds, screenshots, and releases. *(Free)*
- **[Codemagic](https://codemagic.io/)** — CI/CD built for mobile apps, including Flutter and Unity mobile builds. *(Freemium)*
- **[GitHub Actions](https://github.com/features/actions)** — General-purpose CI/CD. Combine with GameCI for game-specific workflows. *(Free for public repos)*

---

## 📱 Platform SDKs & XR

### Console & PC
- **[Steamworks](https://partner.steamgames.com/)** — Steam integration: achievements, cloud saves, matchmaking, workshop. *(Free)*
- **[Xbox GDK](https://developer.microsoft.com/en-us/games/xbox/)** — Official SDK for publishing to Xbox and PC via Microsoft Store. *(Free, ID@Xbox program)*
- **[PlayStation Partners](https://partners.playstation.net/)** — Official developer program for PlayStation platforms. *(Application required)*
- **[Nintendo Developer Portal](https://developer.nintendo.com/)** — Official portal for Switch development. *(Application required)*

### Mobile
- **[Apple GameKit / Game Center](https://developer.apple.com/game-center/)** — Leaderboards, achievements, and matchmaking for iOS/macOS. *(Free)*
- **[Google Play Games Services](https://developers.google.com/games/services)** — Achievements, leaderboards, and cloud saves for Android. *(Free)*

### XR / VR / AR
- **[OpenXR](https://www.khronos.org/openxr/)** — Open standard for cross-platform VR/AR development. *(Free)*
- **[Meta Quest SDK](https://developer.oculus.com/)** — Official SDK for Meta Quest headsets. *(Free)*
- **[SteamVR / OpenVR](https://store.steampowered.com/steamvr)** — Valve's VR runtime and SDK. *(Free)*
- **[AR Foundation (Unity)](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@latest)** — Cross-platform AR framework for Unity (ARKit + ARCore). *(Free with Unity)*
- **[Godot XR](https://docs.godotengine.org/en/stable/tutorials/xr/index.html)** — OpenXR integration for Godot 4. *(Free)*

---

## ♿ Accessibility

> [!CAUTION]
> Accessibility is not optional — it's how you ensure your game can be enjoyed by the widest possible audience, including ~1 billion people with disabilities worldwide.

- **[Xbox Accessibility Guidelines (XAGs)](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/101)** — The gold standard. 23 comprehensive guidelines covering motor, vision, hearing, cognition, and speech.
- **[Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/)** — Tiered checklist (basic → intermediate → advanced) for making games accessible.
- **[AbleGamers Includification Guide](https://ablegamers.org/)** — Practical accessibility tips from the largest disability-focused gaming nonprofit.
- **[WHO GATE (Game Accessibility Testing)](https://www.who.int/health-topics/assistive-technology)** — World Health Organization resources on assistive technology.
- **[The Last of Us Part II: Accessibility](https://www.playstation.com/en-us/games/the-last-of-us-part-ii/)** — Case study: Naughty Dog's industry-leading 60+ accessibility features.
- **[Accessible Player Experiences (APX)](https://accessible.games/accessible-player-experiences/)** — Framework for evaluating game accessibility patterns.

---

## 💰 Marketing, Analytics & Monetization

- **[Presskit()](https://dopresskit.com/)** — Free tool for generating professional press kits for your game. *(Free)*
- **[SteamDB](https://steamdb.info/)** — Track Steam sales, player counts, and competitor analysis. *(Free)*
- **[SteamPageAudit](https://steampageaudit.com)** — Free Steam store page audit with score and top issue, no signup; optional $29 one-time decision report (percentile vs 596 unreleased games, wishlist/follower x7-x20 sales estimate) and $149 human review. *(Freemium)*
- **[GameAnalytics](https://gameanalytics.com/)** — Free analytics platform built specifically for games. *(Free)*
- **[Unity Gaming Services Analytics](https://unity.com/solutions/gaming-services)** — Player analytics, remote config, and A/B testing. *(Freemium)*
- **[PlayFab (Microsoft)](https://playfab.com/)** — Backend-as-a-Service for games: player data, leaderboards, economy, and analytics. *(Freemium)*
- **[Firebase for Games](https://firebase.google.com/solutions/games)** — Analytics, Crashlytics, Remote Config, and A/B testing. *(Freemium)*
- **[How to Market a Game](https://howtomarketagame.com/)** — Chris Zukowski's essential blog on indie game marketing (wishlists, Steam strategy). *(Free blog)*
- **[Indie Game Business Guide (GDC)](https://gdcvault.com/search#q=%22indie%20game%20business%22)** — GDC talks on the business side of indie development. *(Free / Paid vault)*

---

## 📚 Learning & Tutorials

### Courses & Structured Learning
- **[Harvard CS50 – Intro to Game Development](https://cs50.harvard.edu/games/)** — Free university-level course covering game design and development with LÖVE, Unity, and more.
- **[Game Programming Patterns (Web Book)](https://gameprogrammingpatterns.com/)** — Free, beautifully written book on software architecture for games.
- **[Red Blob Games](https://www.redblobgames.com/)** — Interactive visual explanations of algorithms for games: A*, hexagonal grids, procedural generation.
- **[Handmade Hero](https://handmadehero.org/)** — Build a complete game engine from scratch in C, every line explained. 600+ episodes.
- **[The Cherno (Game Engine Series)](https://www.youtube.com/c/TheChernoProject)** — Building a 2D/3D game engine from scratch in C++.
- **[Ben Eater's Computer Science Series](https://www.youtube.com/c/BenEater)** — Not game-specific, but foundational for understanding hardware and low-level systems.

### YouTube Channels
- **[Brackeys](https://www.youtube.com/@Brackeys)** — Legendary Unity tutorial channel. Archived but still invaluable. *(700k+ tutorials)*
- **[Sebastian Lague](https://www.youtube.com/@SebastianLague)** — Deep-dive visual explorations of algorithms, procedural generation, and rendering.
- **[The Coding Train](https://www.youtube.com/@TheCodingTrain)** — Fun, energetic coding challenges covering physics, AI, and creative coding.
- **[GDQuest](https://www.youtube.com/@GDQuest)** — The best Godot-focused channel, high-quality structured courses.
- **[Game Maker's Toolkit (GMTK)](https://www.youtube.com/@GMTK)** — Brilliant game design analysis and the host of the world's biggest game jam.
- **[Miziziziz](https://www.youtube.com/@Miziziziz)** — Rapid indie game dev tips, devlogs, and game jam content.
- **[Jonas Tyroller](https://www.youtube.com/@JonasTyroller)** — Game design tips, devlogs, and marketing for indie developers.
- **[Thomas Brush](https://www.youtube.com/@ThomasBrush)** — Solo dev insights on art, design, and the business of indie games.

### Blogs & Written Tutorials
- **[Catlike Coding](https://catlikecoding.com/)** — Deep, impeccably written Unity C# and shader tutorials.
- **[Alan Zucconi](https://www.alanzucconi.com/)** — Tutorials on shaders, procedural generation, AI, and math for games.
- **[Amit Patel (Red Blob Games)](https://www.redblobgames.com/)** — Interactive articles on pathfinding, map generation, and game math.
- **[Gaffer On Games](https://gafferongames.com/)** — Definitive articles on game networking, physics, and time synchronization.
- **[Game Developer (gamedeveloper.com)](https://www.gamedeveloper.com/)** — Industry news, postmortems, and deep-dive technical articles.

### Game Jams
*Build a game under constraints — the best way to learn fast.*
- **[Ludum Dare](https://ldjam.com/)** — The world's longest-running game jam. 48h or 72h, solo or team.
- **[Global Game Jam](https://globalgamejam.org/)** — Largest in-person game jam, held simultaneously worldwide.
- **[GMTK Game Jam](https://itch.io/jam/gmtk-jam-2024)** — Massive online jam hosted by Game Maker's Toolkit. 20,000+ participants.
- **[itch.io Jams](https://itch.io/jams)** — Hundreds of jams running constantly across every theme and genre.
- **[JS13kGames](https://js13kgames.com/)** — JavaScript game jam where the entire game must be under 13KB.

### Communities
- **[r/gamedev (Reddit)](https://www.reddit.com/r/gamedev/)** — The largest game development community on Reddit.
- **[r/IndieDev](https://www.reddit.com/r/IndieDev/)** — Indie game development community for sharing devlogs and WIPs.
- **[Game Dev Discord Servers](https://disboard.org/servers/tag/gamedev)** — Active Discord communities for real-time help and collaboration.
- **[TIGSource Forums](https://forums.tigsource.com/)** — Devlog-centric indie game development forums.
- **[GameDev.net](https://www.gamedev.net/)** — One of the oldest game development communities and article archives.
- **[GDC Vault](https://gdcvault.com/)** — Thousands of talks and slides from the Game Developers Conference. *(Free + Paid)*
- **[Hacker News (Show HN: Game)](https://news.ycombinator.com/)** — Tech community where many game tools get discovered and discussed.

---

## 🤝 Contributing

Contributions are what make this list awesome! We welcome additions from everyone.

**How to contribute:**
1. 📖 Read the [**Contribution Guidelines**](CONTRIBUTING.md).
2. ✅ Read the [**Code of Conduct**](CODE_OF_CONDUCT.md).
3. 📝 Use the [**Submit a Resource**](../../issues/new?template=submit_resource.yml) issue template, or open a PR directly!

---

## 📜 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work. See [LICENSE](LICENSE).

---

<div align="center">
  
*"A game is a series of interesting decisions."* — **Sid Meier**

**⭐ If you found this useful, please star the repo! It helps other developers discover these resources.**

</div>
