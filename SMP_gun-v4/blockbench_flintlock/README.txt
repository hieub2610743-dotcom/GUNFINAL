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
