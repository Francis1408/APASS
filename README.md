# Anotated Pixel Art Sprite Sheets

Dataset used on my final undergraduate's project. It was built based on the [PAC](https://github.com/plucksquire/pac/tree/main) dataset. The following processes were taken on the original samples:

1. Assembly of the four positions (front, back, right, left) into a single sprite sheet.
2. 4x upscale using nearest neighbor interpolation. Final sprite sheet size (512x512x4).
3. Dataset reduction by removing samples that matched the following types:
    - Animation frames (Keeps a single sprite sheet for each character)
    - Non-human characters (objects, animals, cars, ships, etc)
    - Flawed samples (missing body parts, innacurate cropping)


All samples were annoated using the [CAPTIONER](https://github.com/Francis1408/Sprite_sheet_Captioner) pipeline. Some were assessed. This dataset contains the following content:

- **4372** training samples
- **747** testing samples 
