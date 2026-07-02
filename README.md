# Unreal Engine 5 - Section 2 Realistic Landscape

This project was created as part of the Section 2 Realistic Landscape module in an Unreal Engine 5 course.

The goal was to build a realistic open-world environment using Unreal Engine’s landscape, material, foliage, lighting, and world-building systems.

---

## Skills & Tools Used

- Open world environment workflow using World Partition
- Landscape sculpting (mountains, cliffs, valleys)
- Layered landscape materials (sand, forest, rock, canyon)
- Landscape Layer Blend system for paintable terrain
- Megascans surface materials integration
- Foliage painting (grass, shrubs, vegetation, trees)
- Large-scale texture tiling optimization (UV scaling)
- Outdoor lighting setup (Directional Light, Sky Atmosphere, Volumetric Clouds)
- Post Process Volume (exposure, color grading)
- Level Instances / Packed Level Actors for scene organization

---

## Challenges & Outcomes

### Landscape Material System
Built a multi-layer landscape material allowing paintable terrain transitions between sand, forest ground, and rocky canyon areas using Landscape Layer Blend nodes.

### Texture Tiling
Early landscape materials appeared overly repetitive at scale. This was resolved by adjusting UV scaling in the landscape material, resulting in more realistic terrain density and improved visual consistency.

### Lighting Integration
Combining interior (dungeon) and exterior environments required understanding how Directional Light, Sky Light, and Post Process Volumes interact to control exposure and atmosphere.

---

## Screenshots

![Environment Overview](screenshots/Landscape_01.png)
![Mountain Landscape](screenshots/Landscape_02.png)
![Canyon Entrance](screenshots/Landscape_03.png)
![Landscape Material Graph](screenshots/material_graph.png)

---

## Summary

This project demonstrates the creation of a full Unreal Engine 5 open-world landscape, including terrain sculpting, layered material systems, foliage painting, lighting setup, and large-scale world organization techniques.