# Desi Squad: The Last Samosa (production pack)

Vertical 9:16 · ~50 s · 10 shots · Watermark: "Abhinav KR · AI-generated" (added in the edit, never in prompts)

## Cast and reference files (`references/`)
| Code | Who | Upload these |
|---|---|---|
| LEAD | You | you_1_restaurant, you_5_kurta, you_4_fullbody_suv |
| F1 | Bearded friend, tilak | F1_beard_tilak_1_stall, F1_beard_tilak_2_bike |
| F2 | Young friend, aviators | F2_sunglasses_1_stall, F2_sunglasses_2_bike |
| F3 | Bearded friend, teal tee | F3_teal_tee_1_bike (only one clear photo; add more if you have them) |

Upload ONLY that person's files when you make their still. Never mix two people's refs in one upload.

---

## STEP 1: Stills (Gemini / Nano Banana)

Base prompt. Replace [COSTUME] and [POSE]:
> Keep this man's exact face, face shape, skin tone, hairstyle, beard and build from the reference photos. Do not change his identity. [COSTUME]. [POSE]. Narrow Indian village lane at sunrise: old brick and mud houses, colorful wooden doors, small balconies, parked bicycles, a charpoy, hand-painted walls, dusty ground. Photorealistic, cinematic 35mm film look, warm low side light, subtle dust in the air, vertical 9:16.

Costumes:
- **LEAD:** Premium matte-black armored tactical suit with a subtle bat emblem on the chest, black gauntlets, utility belt, long heavy black cape. A sculpted black half-mask covers only his forehead and eye area; cheeks, jaw, beard and mouth fully visible
- **F1:** Matte-black tactical armor, an orange cotton gamchha worn as a flowing cape, red tilak on forehead, thick forearms
- **F2:** Black armored riding suit, aviator sunglasses, red patterned gamchha tied as a scarf trailing in the wind
- **F3:** Black tactical vest over a teal t-shirt, smartphone strapped to his forearm, utility pouches

Stills to generate:
| Still | Person | [POSE] |
|---|---|---|
| S1 | LEAD | Seen from behind, walking away down the lane, cape visible |
| S2 | LEAD | Chest-up close-up, serious expression, looking slightly off-camera |
| S3 | LEAD (no face ref needed) | Low-angle close-up of black armored boots on dusty ground, cape hem visible, no face |
| S4 | F2 | Sitting astride a blue sport motorbike, front three-quarter view |
| S5 | F1 | Standing in a colorful wooden doorway, medium shot |
| S6 | F3 | Medium close-up, looking down at the phone on his forearm |
| S7 | Squad, NO face refs | Four caped men seen from behind walking side by side down the lane, wide shot, villagers on both sides. (Describe all 4 costumes, no faces visible) |
| S8 | Built in 2 passes | Roadside chai stall with a yellow wooden table. Pass 1: LEAD + F1 sitting at the table in costume. Pass 2 (edit that image): add F2 + F3. Cameo friends blurred in background |

Reject any still that doesn't look like the person. Everything after this inherits the face.

---

## STEP 2: Clips

Every clip: 9:16, highest quality mode, 8 s (5 s on Higgsfield).
Negative prompt, where the tool has a field: `subtitles, logo, distorted hands, extra fingers, extra limbs, face morphing, flicker, plastic skin, full-face mask, cartoon`

**1 · Boots.** Higgsfield, start frame S3, camera preset: low-angle tilt up
> Black armored boots step slowly onto a dusty village lane at sunrise, small puffs of dust catching golden light, cape hem swaying. The camera slowly tilts up to waist height, revealing the utility belt.

**2 · The walk.** Flow/Veo, Frames to Video, start S1
> Smooth tracking shot from behind as the caped man walks slowly and confidently down the narrow village lane. His black cape ripples in the morning breeze. Ahead, a cow slowly crosses the lane, unbothered. Dust floats in sunbeams. Audio: heavy footsteps on gravel, cow bell, a distant pressure cooker whistle.

**3 · Village reacts.** Flow/Veo, text only (no photos)
> Narrow Indian village lane at sunrise. Children playing with a ball freeze mid-game and stare in surprise. An elderly man on a charpoy slowly lowers his newspaper and adjusts his glasses in disbelief. Two women at a doorway stop talking mid-sentence. Realistic expressions, cinematic. Audio: ball bouncing away, sudden silence, a child whispers.

**4 · Speedster arrives.** Flow/Veo, start S4
> The man on the blue motorbike skids to a stop in a spray of dust, the red gamchha whipping behind him. He slowly lowers his aviator sunglasses with one finger and looks ahead, dead serious. Audio: engine roar, tyre skid, dust settling.

**5 · Strongman arrives.** Flow/Veo, start S5
> The bearded man steps out of the doorway, flings his orange gamchha over his shoulder like a cape, and slowly cracks his knuckles. Low-angle shot, slight slow motion. Audio: door creak, fabric whoosh, knuckle crack.

**6 · Gadget guy.** Higgsfield, start S6, camera preset: slow push-in
> He taps the phone strapped to his forearm; a soft blue glow lights his face. He looks up and nods once, gravely.
(Higgsfield sound support varies. If it has none, add a beep in CapCut.)

**7 · Squad walk.** Flow/Veo, start S7
> Slow-motion wide shot from behind: four caped men walk side by side down the village lane, capes and gamchhas billowing, villagers stepping aside to watch, a dog trotting alongside. Golden morning light, dust in the air. Audio: epic low drum hits, footsteps in sync.

**8 · He spots it.** Higgsfield, start S2, camera preset: slow dolly-in
> Slow push-in on the man's serious face. His eyes scan left, then right, then stop and narrow as he spots something. Subtle head movement only.

**9 · The mission.** Flow/Veo, start S8
> Slow-motion close-up of a steel plate holding one last golden samosa on a yellow wooden table at a roadside chai stall, steam rising. Cut wide: the four costumed men sit around the table in total seriousness, sipping chai from small glasses. Audio: dramatic music swell, then a slurp of chai.

**10 · Betrayal.** Flow/Veo, use Extend on clip 9
> A cow casually walks up to the table and eats the last samosa. The four men freeze, staring at the cow in stunned silence. Audio: crunch, cow bell, long silence.

---

## STEP 3: Fix and finish
1. **Runway:** fix any broken hands or capes, and color-match clips 1, 6, 8 (Higgsfield) to the Veo clips.
2. **CapCut:** cut in the order 1 → 10. Hard cut on the cow at clip 10, hold 1 s on the frozen faces.
3. Text bottom-center, white, ~35% opacity, small: `Abhinav KR · AI-generated`
4. Export 1080×1920.

Or add the watermark with ffmpeg:
```
ffmpeg -i final.mp4 -vf "drawtext=text='Abhinav KR · AI-generated':fontcolor=white@0.35:fontsize=h/45:x=(w-tw)/2:y=h-th-h/30" -c:a copy final_wm.mp4
```

## If a tool refuses
- Veo refuses a real face → try Ingredients to Video with the still. If that fails too, use Kling for that shot.
- A face drifts after 3 tries → regenerate the still, not the clip.
- Get each friend's OK before posting.
