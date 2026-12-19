---
title: include
---

The CCL is **opt-in** through Studio's [Avatar Settings](../../studio/avatar-settings.md) window. To enable it:

1. From the **Avatar** tab, open [Avatar Settings](../../studio/avatar-settings.md).

   <img src="../../assets/studio/general/Toolbar-Avatar-Settings.png" width="800" alt="Avatar Settings indicated in Studio's toolbar" />

1. Select the **Movement** tab on the left side of the window and, in the **Motion&nbsp;System** section at the top, select **Classic&nbsp;Movement**.

   <img src="../../assets/studio/general/Avatar-Settings-Motion-System.png" width="600" alt="Movement tab of the Avatar Settings window, with Classic Movement selected" />

   <Alert severity="info">
   **Classic&nbsp;Movement** is the CCL with the look and feel of the legacy `Class.Humanoid` system. The **High-Fidelity** option enables High-Fidelity Motion, an opt-in CCL motion system in Studio Beta. It uses Motion Matching, Root Motion, and over 150 new animation clips to give characters grounded movement with a sense of weight and momentum. **Classic&nbsp;Movement** remains fully supported. For details, see the [High-Fidelity Motion announcement](https://devforum.roblox.com/t/studio-beta-high-fidelity-motion-leveling-up-roblox-character-movement/5023799).
   </Alert>

1. In the **Abilities** section at the bottom of the window, all of the standard abilities like **Running**, **Jumping**, and **Climbing** are enabled by default. To disable any of them at runtime, uncheck the associated box. The **Abilities** section stays at the bottom whether you select **Classic&nbsp;Movement** or **High-Fidelity**.

   <Alert severity="warning">
   It's not recommended to disable **Running**, as doing so will prevent characters from moving along the ground. Additionally, you should always keep **Getting&nbsp;Up** enabled if **Falling&nbsp;Down** is enabled, as a mismatch will allow characters to fall down (trip) but never get back up.
   </Alert>
