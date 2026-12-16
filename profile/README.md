<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/visoraq/.github/main/profile/assets/visoraq-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/visoraq/.github/main/profile/assets/visoraq-banner-light.png" />
    <img alt="VisoraQ — 3D Geospatial & Point Cloud Engine" src="https://raw.githubusercontent.com/visoraq/.github/main/profile/assets/visoraq-banner-dark.png" width="100%" />
  </picture>
</p>

<p align="center">
  <strong>Modern 3D Geospatial &amp; Point Cloud Engineering Stack for the Web</strong>
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-Strict%20ESM-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="WebGL & Three.js" src="https://img.shields.io/badge/WebGL-Three.js%20%2B%20CesiumJS-0EA5E9?style=flat-square" />
  <img alt="Point Clouds" src="https://img.shields.io/badge/Formats-COPC%20%C2%B7%20EPT%20%C2%B7%20Potree%202.0-4F46E5?style=flat-square" />
  <img alt="Status" src="https://img.shields.io/badge/Access-Open%20Trial%20%2F%20Early%20Access-10B981?style=flat-square" />
</p>

---

**VisoraQ** builds high-performance 3D point cloud rendering, strict-CRS data ingestion, and geospatial digital-twin infrastructure for engineering, AEC, surveying, UAV mapping, and smart-city applications.

Designed from the ground up as a **clean, tree-shakeable TypeScript/ESM ecosystem**, VisoraQ brings billion-point LiDAR and photogrammetry visualization into modern React, Vue, Svelte, Next.js, and Vite applications with deterministic coordinate accuracy and zero global-state pollution.

## Platform Architecture

```mermaid
flowchart LR
    RAW["Raw Survey Data (LAS / LAZ / XYZ)"] --> PIPE["VisoraQ Pipeline (Strict CRS + Manifest v1)"]
    PIPE --> SDK["@visoraq/sdk (WebGL2 · Three.js · CesiumJS · React)"]
    PLAT["VisoraQ Platform (Ed25519 Open Trial & Licensing)"] -. "Offline-First Verification" .-> SDK
```

## Core Ecosystem

| Module | Scope | Status |
| :--- | :--- | :---: |
| **`@visoraq/sdk`** | Modern ESM 3D point cloud & geospatial SDK with 11 tree-shakeable entry points, React bindings, unified `LayerManager`, Multi-View runtime, Multi-CRS sync, and `CesiumMapAdapter`. Built upon and modernized from Potree (`BSD-2-Clause`). | `Early Access` |
| **`@visoraq/schema`** | Dataset **Manifest v1** contract — JSON Schema, TypeScript types, strict runtime validator, and deterministic integrity digest shared across SDK and pipeline. | `Early Access` |
| **`@visoraq/pro` & Platform** | Offline-first Ed25519 license verification (`~6.5 KB` gzip, zero render-loop impact) paired with a self-hosted licensing & activation service supporting self-service 30-day **Open Trial**. | `Early Access` |
| **`VisoraQ Pipeline`** | Containerized geospatial conversion engine (`LAS/LAZ`, `COPC`, `EPT`, `Potree 2.0`, `XYZ`) with strict CRS enforcement, CLI, and MongoDB-backed job service. | `Early Access` |

## Technical Highlights

| Area | Capabilities |
| :--- | :--- |
| **Point Cloud & Formats** | Native streaming for **COPC**, **EPT**, and **Potree 2.0** octrees; pipeline ingestion for **LAS/LAZ** and **XYZ** with strict Manifest v1 metadata |
| **Geospatial & Mapping** | **Multi-CRS** coordinate synchronization (`proj4` / EPSG), camera projection correctness, **CesiumJS** globe synchronization (`CesiumMapAdapter`), and unified multi-layer scene control |
| **Developer Experience** | Pure **ESM** with strict TypeScript declarations, zero `window.*` leaks, framework-agnostic core, first-class **React** components/hooks, verified across **Vite, Next.js, Vue, Svelte, and Webpack** |
| **Enterprise & Security** | Self-hosted licensing & conversion services (Docker + MongoDB), Ed25519 cryptographic leases with clock-rollback & revocation checks, CycloneDX SBOM generation, and full third-party license compliance |

## Early Access & Open Trial

VisoraQ is currently in **Private Early Access / Open Trial** ahead of public `@visoraq/*` registry publication.

- **Try VisoraQ / Partner Inquiries:** [hungtrinh2801@gmail.com](mailto:hungtrinh2801@gmail.com)
- **Security Disclosures:** See [SECURITY.md](https://github.com/visoraq/.github/blob/main/SECURITY.md)

---

<p align="center">
  <sub>Built with precision in Vietnam · © VisoraQ</sub>
</p>
