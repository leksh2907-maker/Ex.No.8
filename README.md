# Exp 8: Reproducing an Image Using Prompts for Image Generation

**Date:** 07-12-2026  
**Reg. No.:** 212225040198 

---

## Aim
To demonstrate the ability of text-to-image generation tools to reproduce an existing image by crafting precise prompts. The goal is to identify key elements within the image and use these details to generate an image as close as possible to the original.

---

## Tools/LLMs Used
- Gemini / Imagen 3 (Text-to-Image Generation Model)

---

## Procedure Followed
1. **Analyze the Given Image:** Examined the target images for subjects, dominant colors, textures, lighting conditions, background depth, composition, and photographic style.
2. **Create the Basic Prompt:** Drafted a simple initial description capturing the primary subject and setting.
3. **Refine the Prompt with More Detail:** Added specific details regarding colors, weather, lighting, and atmosphere.
4. **Identify Style and Artistic Influences:** Specified photographic style, lens perspective, and rendering quality.
5. **Adjust and Fine-tune:** Iterated based on visual discrepancies between the initial outputs and the target image.
6. **Generate & Compare:** Documented the outputs and evaluated the similarities and differences.

---

## Image 1: Winding Country Road at Moody Sunrise

### 1. Original Reference Image
<img width="3840" height="2160" alt="wallpapersden com_k-golden-sunrise-country-road_3840x2160" src="https://github.com/user-attachments/assets/02474d59-b652-49ea-bb73-1f32589b4c9c" />


### 2. Image Analysis
- **Objects/Subjects:** An S-curved country asphalt road, a large leafy tree on the right, smaller roadside bushes, a lone tree on the left hill, a cluster of silhouetted trees on the distant ridge, and dry stone walls.
- **Colors:** Warm amber, golden yellow, dark navy blue, and earthy browns/greens.
- **Textures:** Wet, reflective asphalt with puddles; dry, tall wild grass; dense foliage; heavy textured storm clouds.
- **Lighting:** Dramatic golden-hour sunrise breaking through dark clouds, creating strong sunbeams (crepuscular rays) and warm rim lighting on the grass.
- **Composition & Style:** Wide-angle landscape photography (16:9), leading lines composition using the S-curve road to draw the eye toward the horizon.

### 3. Prompt Iteration & Generated Images

#### **Iteration 1: Basic Prompt**
- **Prompt Used:**  
  > `A winding country road through rolling hills at sunrise with trees along the side.`
- **Generated Output:**  
<img width="2816" height="1536" alt="Gemini_Generated_Image_5wvovz5wvovz5wvo" src="https://github.com/user-attachments/assets/18a76ad2-89a4-46d4-be26-83bed4e6bd86" />


#### **Iteration 2: Refined Prompt**
- **Prompt Used:**  
  > `A winding country road curving through rolling hills at golden sunrise, with warm amber light reflecting on the wet road, a large leafy tree on the right, dry golden grass on both sides, and dark dramatic clouds in the sky with sun rays breaking through.`
- **Generated Output:**  
<img width="2816" height="1536" alt="Gemini_Generated_Image_sccv1bsccv1bsccv" src="https://github.com/user-attachments/assets/53229eea-57b4-47fa-a384-e930d6a8eca6" />



#### **Iteration 3: Final Detailed & Stylistic Prompt**
- **Prompt Used:**  
  > `A cinematic wide-angle landscape photograph of a winding S-curved country road leading through rolling hills at golden sunrise. The wet asphalt glistens with warm amber reflections. A large leafy tree stands on the right, a smaller tree beside the road, and a lone tree on the left hill, with a cluster of bare silhouetted trees on the distant ridge. Dry golden grass with backlit rim light lines both sides of the road. Dark navy storm clouds fill the upper sky, while glowing orange and gold clouds near the horizon let sun rays break through. Misty layered hills and distant treelines fade into haze. Moody atmosphere, HDR, ultra-detailed, realistic, 8K, golden hour lighting, shallow haze, leading lines composition, 16:9.`
- **Generated Output:**  
<img width="2752" height="1536" alt="Gemini_Generated_Image_7nn6c27nn6c27nn6" src="https://github.com/user-attachments/assets/ff39f412-17f8-4fb5-a489-48e7f93e4b09" />


### 4. Comparison Report (Image 1)
- **Similarities:** The final iteration accurately reproduced the S-curve leading line of the wet asphalt road, the amber reflections, the placement of the large leafy tree on the right, the lone tree on the left hill, and the bare silhouetted tree cluster on the distant ridge.
- **Differences & Adjustments:** Iteration 1 yielded a bright, clear morning scene with green grass. Introducing specific lighting (*"golden sunrise"*, *"sun rays"*), surface conditions (*"wet asphalt"*), and spatial placements (*"lone tree on the left hill"*) aligned the final output closely with the original reference.

---

## Image 2: Empty City Street at Night

### 1. Original Reference Image
<img width="597" height="335" alt="images" src="https://github.com/user-attachments/assets/a47fcbfc-3077-49d4-b0b2-81594a3245c3" />


### 2. Image Analysis
- **Objects/Subjects:** A straight urban street stretching into the distance, old weathered brick and plaster buildings lining both sides, overhead street lamps, a round street sign and glowing red traffic signal on the left, a lone pedestrian walking along the left sidewalk, two parked cars on the right, bare tree branches, and overhead power lines.
- **Colors:** Monochromatic cold blue and teal palette, deep black shadows, contrasted with small accents of red (traffic light) and warm orange (distant apartment windows).
- **Textures:** Damp, slightly worn asphalt with crosswalk markings; rough, aged brick walls; soft atmospheric night haze/mist.
- **Lighting:** Overhead cool blue/cyan streetlights casting soft, elongated pools of light down the center of the road, creating a dark vignette around the edges.
- **Composition & Style:** Wide-angle street photography in one-point perspective (16:9), low-key lighting, moody and solitary cinematic atmosphere.

### 3. Prompt Iteration & Generated Images

#### **Iteration 1: Basic Prompt**
- **Prompt Used:**  
  > `An empty city street at night with street lamps and old buildings on both sides.`
- **Generated Output:**  


<img width="2371" height="1536" alt="Gemini_Generated_Image_8xzdp58xzdp58xzd (1)" src="https://github.com/user-attachments/assets/1bbe4cdb-bb85-42c3-963c-273c6b078da9" />






#### **Iteration 2: Refined Prompt**
- **Prompt Used:**  
  > `An empty city street at night lit by cool blue street lamps, damp asphalt reflecting the light, old brick buildings on both sides, parked cars on the right, a lone person walking on the left sidewalk, and a faint blue mist in the distance.`
- **Generated Output:**  
<img width="2752" height="1536" alt="Gemini_Generated_Image_6t0bm46t0bm46t0b" src="https://github.com/user-attachments/assets/2ca3e225-fda9-4157-89f5-85a2fe8cf9ab" />

#### **Iteration 3: Final Detailed & Stylistic Prompt**
- **Prompt Used:**  
  > `A cinematic wide-angle night photograph of an empty city street in one-point perspective, stretching straight toward a distant vanishing point. Cool blue and teal street lamps line both sides, casting soft glowing pools of light on the damp asphalt with faint reflections and crosswalk markings. Old weathered brick and plaster buildings stand on the left and right, with a round street sign on a pole in the left foreground and a red traffic light glowing nearby. A lone pedestrian in dark clothing walks along the left sidewalk. Two parked cars sit on the right, and bare trees and tangled overhead power lines cross the scene. A few small warm orange windows glow in the distance, and blue mist and haze fill the far end of the street. Moody, lonely, quiet atmosphere, monochromatic cold blue color grade, deep shadows, realistic, ultra-detailed, 8K, 16:9.`
- **Generated Output:**  
<img width="2816" height="1536" alt="Gemini_Generated_Image_j6ppehj6ppehj6pp" src="https://github.com/user-attachments/assets/88a214b8-0437-493d-a700-a6245a4002c0" />


### 4. Comparison Report (Image 2)
- **Similarities:** 
  - **Color & Lighting:** Iteration 3 successfully captured the monochromatic cold blue color grade, the glowing pools of light along the center of the damp road, and the subtle contrast of the red traffic light and warm orange distant windows.
  - **Composition & Elements:** The one-point perspective vanishing point, crosswalk markings, lone pedestrian on the left sidewalk, round street sign on the left pole, two parked cars on the right, and overhead power lines closely mirror the original photograph.
- **Differences & Adjustments:** 
  - Iteration 1 defaulted to warm amber/yellow European-style streetlights and cobblestone roads due to the generic prompt. 
  - Iteration 2 fixed the color temperature and added the pedestrian and parked cars, though the buildings appeared slightly modern/clean.
  - Iteration 3 resolved this by explicitly specifying *"one-point perspective"*, *"weathered brick and plaster buildings"*, *"round street sign"*, *"red traffic light"*, and *"tangled overhead power lines"*, achieving a near-identical structural and atmospheric match.

---

## Conclusion
By using detailed and well-crafted prompts, text-to-image generation models can be effective in reproducing an image closely. The quality of the generated image depends on how accurately the prompt describes the image's key elements—including color temperature, perspective, lighting pools, and specific foreground/background subjects. Through structured iteration from basic descriptions to fine-tuned stylistic prompts, both landscape and urban night scenes were reproduced with high visual fidelity.
