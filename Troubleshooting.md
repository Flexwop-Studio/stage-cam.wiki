# Troubleshooting

## Second window doesn't open
- Make sure you are using Fabric, not Forge
- Make sure Fabric API is installed
- Try restarting the game

## Cameras not saving
- Make sure you are using version 1.2.1 or later
- Check that your `.minecraft/config/cameramod/` folder exists after saving

## Camera feed is blurry or has artifacts
- Disable Bloom and TAA in your shader settings
- See [Shader Compatibility](Shader-Compatibility)

## Game performance drops
- StageCam renders the scene twice per frame
- Try lowering your render distance
- Disable shaders when using StageCam

## Keybinds not working
- Open Options → Controls → StageCam and check for conflicts
- Make sure you have a Numpad (laptop users may need to enable Num Lock)