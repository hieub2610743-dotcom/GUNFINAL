Repeating Flintlock Pistol (Lorenzoni 6-Shot) - 64x64 Sung Hoa Mai Style + 8 Animations (Single & Dual Wield v3)
=================================================================================================================

Files included:
- repeating_flintlock_pistol.bbmodel        : Blockbench project (64x64 SHM texture + 8 embedded animations)
- repeating_flintlock_pistol.geo.json       : Minecraft Bedrock geometry (64x64 Per-Face UV, 125 cubes, 3 locators)
- repeating_flintlock_pistol.animation.json : Minecraft Bedrock / GeckoLib 1.8.0 animation file (8 animations)
- repeating_flintlock_pistol.png            : 64x64 pixel-art swatch atlas matching sung_hoa_mai.png

--- SINGLE-HANDED ANIMATIONS (1 SÚNG) ---
1. animation.repeating_flintlock_pistol.shoot        (0.40s) : Bắn 1 tay, 6 viên, độ bật nhẹ, ổ xoay 60 deg
2. animation.repeating_flintlock_pistol.misfire      (0.30s) : Xịt thuốc trời mưa / nước (wet_sizzle + misfire_tick)
3. animation.repeating_flintlock_pistol.reload       (3.00s) : Thay đạn Lorenzoni 1 tay
4. animation.repeating_flintlock_pistol.inspect      (3.00s) : Inspect xoay súng 360 deg trên tay

--- DUAL-WIELDING ANIMATIONS (2 SÚNG CẢ 2 TAY) ---
5. animation.repeating_flintlock_pistol.dual_shoot   (0.30s) : Bắn 2 tay tốc độ cao (0.3s/viên), bật gọn nghiêng trục
6. animation.repeating_flintlock_pistol.dual_misfire (0.10s) : Xịt thuốc trời mưa / dưới nước cực gọn (0.1s)
7. animation.repeating_flintlock_pistol.dual_reload  (5.00s) : Nạp đạn cả 2 súng (5.0s) với chu kỳ cần & ổ xoay đầy đủ
8. animation.repeating_flintlock_pistol.dual_inspect (3.00s) : Inspect súng đôi xoay ngược 360 deg gọn không va chạm giữa màn hình

--- v3 (Overwatch Dual-Wield + Player Arms) ---
- Added `right_arm` (`right_arm_wide`, `right_arm_slim`) and `left_arm` (`left_arm_wide`, `left_arm_slim`) bones using standard 64x64 Minecraft player skin UVs (base + sleeve overlay inflate 0.22).
- In-game, RepeatingFlintlockPistolRenderer overrides those bones with the player's actual skin texture. In Blockbench they appear untextured intentionally so they do not pollute the pistol PNG.
- Added 4 mirrored left-hand animations (`dual_shoot_left`, `dual_misfire_left`, `dual_reload_left`, `dual_inspect_left`) — total 12 animations.

--- v4 (Third-Person Grip Fit + First-Person PlayerEntityModel Arms) ---
- Third-person pistol display translation fixed from [0, 1.5, 1] to [0, -5.0, -3.0] (scale 0.85).
- First-person pistol display updated to rotation [2, 9, -2], translation [-1.4, 1.9, -4.6], scale [0.76, 0.76, 0.76].
- RepeatingFlintlockPistolRenderer now captures animated right_arm/left_arm matrices and renders the player's real PlayerEntityModel arm (EntitySolid) + sleeve (EntityTranslucent) AFTER super.render(...) to avoid mid-render buffer switches.
- geo.json, animation.json (recomputed inspect/dual_inspect/dual_inspect_left counter-keyframes), and .bbmodel synced 1:1 with the new arm pose.

--- v5 (Trigger Grip Hold + Fixed Shoulder Inspect with 3 Full Spins) ---
- Moved hand grip anchor forward from lower wooden stock [±0.20, 2.50, 4.85] to trigger guard / upper grip [±0.14, 3.05, 1.15].
- Updated thirdperson_righthand/lefthand translation to [0, -4.6, -0.4] (scale 0.85) so the fist grips right at the trigger guard.
- Updated firstperson_righthand/lefthand to rotation [1, 6, -1], translation [-1.5, 2.1, -3.8], scale [0.76, 0.76, 0.76].
- Added `gun_spin` bone (parent `root`, pivot [0, 3.05, 0.90]) wrapping body, trigger, hammer, frizzen (+ locators) as a sibling of right_arm/left_arm.
- Rebuilt inspect, dual_inspect, and dual_inspect_left: gun_spin rotates 3 full revolutions (0° -> 1080°) smoothly around the trigger finger while root only lifts/tilts gently (±8-10° wrist angle) and arms have ZERO rotation/counter-keyframes (no more shoulder spinning!).

--- v6 (Synced 3-Spin Audio + On-Screen Inspect Pivot + Sleeve Visibility + Midrange Convergence) ---
- RepeatingFlintlockPistolItem.java: synced inspect/dual_inspect sounds to all 3 gun_spin revolutions (spinWhoosh ticks 11, 23, 36; gripCatch tick 45; hammerCock tick 49).
- RepeatingFlintlockPistolRenderer.java: respected player.isPartVisible(PlayerModelPart.LEFT_SLEEVE / RIGHT_SLEEVE) and tightened ARM_ROT_Y from 22.0f to 18.0f to reduce stock clipping through the outer sleeve while keeping trigger grip hold.
- models/item/repeating_flintlock_pistol.json: adjusted firstperson_righthand/lefthand rotation from [1, 6, -1] to [1, 3, -1] (~9.94-block barrel convergence instead of 5.44 blocks).
- geo.json, animation.json, .bbmodel (1:1 synced): moved gun_spin pivot to [0.0, 3.05, -1.5] and raised inspect/dual_inspect/dual_inspect_left root.position keyframes (peak y=2.35, z=-5.50, dual outward x=±0.55) so all 3 spins stay fully inside FOV 70° 16:9 viewport with clean center clearance.
