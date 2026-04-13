# Shader Compatibility

StageCam works with shader packs but some effects may cause visual artifacts.
-# We are working on trying to fix these Issues so you can play with Bloom and TAA.

## Known Issues
| Effect | Problem |
|--------|---------|
| Bloom | Bleeds around the player model |
| TAA (Temporal Anti-Aliasing) | Causes ghosting due to the dual render pass |

## Fix
Disable **Bloom** and **TAA** in your shader settings.

StageCam will automatically show a warning in chat when you join a world if 
Iris is detected, reminding you to disable these effects.

## Tested Shaders
- Makeup Ultra Fast — disable Bloom and TAA
- Complementary Reimagined — disable Bloom and TAA