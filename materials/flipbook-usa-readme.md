# Flip-book demo: „Spre ușă" (link între Partea 1 → 2)
Ideea: în loc de un cadru static, 5 poziții ale personajului, afișate ciclic.
Fiecare poziție are un micro-zoom → senzație de mișcare tip flip-book /stop-motion.

## Poziții (frames poses/)
| # | Poziție | Prompt esență |
|---|---|---|
| 1 | Stat pe loc, privind ușa | kid from behind, facing ajar door, standing still |
| 2 | Pas înainte, picior stâng | mid-stride, left leg forward, arms swinging |
| 3 | Pas înainte, picior drept, mai aproape | mid-stride, right leg forward, closer |
| 4 | Braț întins spre clanță | reaching out one arm toward door handle |
| 5 | Împinge ușa, lumină puternică | pushing door open, bright light spilling out |

## Parametri animație
- 25 fps master; fiecare poziție ține 0,5 s (≈ 2 poziții/sec → flip-book)
- Buclă: 5 × 0,5 s = 2,5 s, repetată de 3× → clip final ~7,5 s
- Micro-zoom 1.0 → 1.06 pe fiecare poziție (frânează senzația de „săritură")
- Capțiune statică pe tot clipul
