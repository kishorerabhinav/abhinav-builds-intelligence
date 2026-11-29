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

---

# EXTENDED CUT: 2 minutes (~2:01)

Same stills, prompts and settings as above, plus 3 new stills and 8 new shots (N1–N8).
Generate every clip at 8 s, then trim to the "Use" length in CapCut.

## Edit timeline
| # | Shot | Source | Use | Ends at |
|---|---|---|---|---|
| 1 | Cold open: village wakes | N1 | 4 s | 0:04 |
| 2 | Boots | Shot 1 | 5 s | 0:09 |
| 3 | The walk | Shot 2 | 8 s | 0:17 |
| 4 | Village reacts | Shot 3 | 8 s | 0:25 |
| 5 | Stand-off with the cow | N2 | 8 s | 0:33 |
| 6 | Speedster arrives | Shot 4 | 8 s | 0:41 |
| 7 | Speedster stuck behind buffalo | N3 | 6 s | 0:47 |
| 8 | Strongman arrives | Shot 5 | 8 s | 0:55 |
| 9 | Strongman rescues veg cart | N4 | 6 s | 1:01 |
| 10 | Gadget guy | Shot 6 | 5 s | 1:06 |
| 11 | Drone fail | N5 | 6 s | 1:12 |
| 12 | Rooftop briefing | N6 | 6 s | 1:18 |
| 13 | Squad walk | Shot 7 | 6 s | 1:24 |
| 14 | He spots it | Shot 8 | 5 s | 1:29 |
| 15 | The mission | Shot 9 | 8 s | 1:37 |
| 16 | Betrayal | Shot 10 | 8 s | 1:45 |
| 17 | Party crashers | N7 | 6 s | 1:51 |
| 18 | Walk into the sunrise | N8 | 5 s | 1:56 |
| — | Hold on last frame + watermark | | 5 s | 2:01 |

## New stills (Gemini)
| Still | Person | [POSE] (use the base prompt + costumes from Step 1) |
|---|---|---|
| S9 | LEAD | Side profile, standing face to face with a white cow in the lane, arms crossed |
| S10 | Squad, NO face refs | Four caped silhouettes on a village rooftop next to a water tank, backlit by the rising sun, faces in shadow |
| S11 | Built in 2 passes | Same chai stall table as S8: squad slumped and sad; cameo friends walking in holding a cake and party poppers, cameo faces small and in the background |

## New shot prompts
**N1 · Cold open.** Flow/Veo, text only
> Wide establishing shot of a small Indian village at sunrise: mist over brick and mud rooftops, smoke from a chulha, a rooster on a wall, a man cycling past with milk cans. Slow drone push-in toward a narrow lane. Audio: rooster crow, temple bell far away, birds.

**N2 · Stand-off with the cow.** Flow/Veo, start S9
> The caped man and a white cow stare at each other in total silence in the middle of the lane. He narrows his eyes. The cow slowly chews and does not move. After a beat, he quietly steps around it. Audio: wind, slow chewing, a single cow bell clank.

**N3 · Speedster stuck.** Flow/Veo, start S4
> The man on the blue motorbike revs dramatically, then is forced to crawl at walking pace behind a slow buffalo in the narrow lane. He taps the bike's horn; it gives a tiny weak beep. He sighs behind his aviators. Audio: big engine rev, then a tiny horn beep.

**N4 · Strongman's good deed.** Flow/Veo, start S5
> The bearded man in the orange gamchha cape lifts a vegetable seller's wooden handcart out of a pothole with one heroic heave. The grateful old seller hands him a single tomato. He accepts it with a solemn nod. Audio: strain grunt, wooden cart thud, gentle laugh.

**N5 · Drone fail.** Flow/Veo, start S6
> The man in the tactical vest launches a small black drone from his hand. It rises dramatically, then immediately tangles in a clothesline of drying colorful saris and hangs there. He stares up, expressionless. Audio: drone whirr, fabric snag, drone whine cutting out.

**N6 · Rooftop briefing.** Flow/Veo, start S10
> Four caped silhouettes stand on a village rooftop backlit by the rising sun, capes and gamchhas blowing. The leader slowly raises an arm and points toward the distance. The others turn their heads in unison. Audio: deep cinematic drum, wind.

**N7 · Party crashers.** Flow/Veo, start S11
> At the chai stall the four costumed men sit slumped and heartbroken. Behind them, a group of friends bursts in holding a birthday cake and firing a party popper; confetti rains down on the sad superheroes, who don't react at all. Audio: party popper bang, friends cheering, one superhero sighs.

**N8 · Into the sunrise.** Flow/Veo, start S1
> The caped man walks slowly away down the lane into the golden sunrise, cape flowing. After a moment, the white cow casually follows a few steps behind him, like a sidekick. Hold wide. Audio: soft heroic music, cow bell fading.

## Budget reality
About 26 clip generations, assuming 2 attempts per shot, plus 11 stills. Clips 15 and 17 have the most faces and will need the most retries.
