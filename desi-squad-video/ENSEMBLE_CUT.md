# Jamalpur Ke Rakshak: ensemble cut (~2:05, 9:16)

## FIX 1: Faces changed. Do this instead

**Stills: EDIT the real photo, don't GENERATE a new one.** Generating from a reference redraws the face. Editing keeps it.
In Gemini, upload ONE clear photo of that person and use:
> Edit this photo. Do not change his face, head, hair, skin tone or expression in any way. Change only his clothes to [COSTUME] and replace the background with a narrow lane in Jamalpur, Bihar at sunrise: red-brick British-era railway quarters, cycle-rickshaws, the green Kali Pahadi hill with a small Kali temple on top behind. Keep the original camera angle. Vertical 9:16.

Check each still side by side with the original photo. If it doesn't look like the person, don't use it.

**Clips: Veo will still drift a little.** To limit it:
- Use 4–6 s clips. Keep the face large and front-facing, and avoid head turns.
- **Face-swap pass:** after generating, run each clip through a face-swap tool, using the person's ORIGINAL crop as the source face. Higgsfield's face swap is one option; FaceFusion (free, needs a PC with a GPU) is another. This puts the real face back on every frame. It's the only reliable way to keep a face identical across 2 minutes.

## Real places, number plates, PIN code
Places used (all in or near Jamalpur, Munger district): Jamalpur Junction station, Jamalpur Locomotive Workshop (1862), IRIMEE, Kali Pahadi and its Kali temple, Sadar Bazar, JSA Stadium, Jamalpur Golf Course, the Jamalpur railway tunnel, and the villages Halimpur, Safiabad, Ithari and Pattam (all under PIN 811214). Munger Fort is in Munger town.

**Number plates and signboards: AI video garbles text.** Don't rely on Veo to write "BR 08" or "811214".
1. **In the stills (Gemini edit):** add to the prompt: `The motorbike's number plate reads "BR 08 X 0001" in clear black letters on a white plate.` Gemini writes text far better than Veo, and Frames to Video starts from that exact frame.
2. **If the plate warps once the clip moves:** in CapCut, add a text sticker "BR 08 X 0001" on a white box, then use Tracking to pin it to the plate.
3. Signboards the same way. For example, on the chai stall in clip 4 add: `A painted wooden signboard above the stall reads "Sadar Bazar, Jamalpur – 811214".`

Plates (made-up numbers; any real-format plate could belong to someone, so use your friends' own plates if you'd rather):
| Vehicle | Clip | Plate |
|---|---|---|
| F2's blue motorbike | 6 | BR 08 X 0001 |
| Bike C12 overtakes | 19 | BR 08 X 0002 |
| Cycle-rickshaw / auto in background | 3, 7 | BR 08 X 0003 |

PIN 811214 appears on: the chai stall signboard (clip 4), a shop signboard in Sadar Bazar (clip 18), and the end card ("Jamalpur, Munger, Bihar – 811214").

## FIX 2: Language is Angika
- **Don't ask Veo to speak Angika.** It will come out as Hindi or a generic accent. In every Veo prompt, keep the "Audio:" line to sounds only (no dialogue), then add voices in the edit.
- **Have your friends record their own lines in Angika on their phones.** It's their real voice and real dialect, which is far better than any AI voice.
- For lines spoken on camera (clips 4, 5, 25), use a lip-sync tool (Kling Lip Sync, Hedra or similar) to match the clip to the recording. Everything else plays as voice-over.

**Draft Angika lines. Have a native speaker correct them before recording; my Angika is not reliable.**
| Clip | Who | Line (Devanagari) | Roman | Meaning |
|---|---|---|---|---|
| 4 | Chai-wala | अरे बाप रे! हमरॅ समोसा कहाँ गेलै?! | Are baap re! Hamro samosa kahan gelai?! | Oh no! Where did my samosas go?! |
| 5 | LEAD (you) | आबे सब्भे केॅ बोलाबै लेॅ पड़तै। | Aabe sabbhe ke bolaabai le paṛtai. | Now I'll have to call everyone. |
| 6 | F2 | चलॅ, देर नै करॅ! | Chalo, der nai karo! | Let's go, no delay! |
| 18 | C11 | हमरा तेॅ ठंडा लागी रहलॅ छै। | Hamra te thanda laagi rahlo chhai. | I'm feeling cold. |
| 22 | All (shout) | जमालपुर के रक्षक! | Jamalpur ke Rakshak! | Guardians of Jamalpur! |
| 24 | Someone, off-screen | ई गाय ही खाय गेलै! | I gaay hi khaay gelai! | The cow ate it! |
| 25 | LEAD (sigh) | हमरॅ समोसा… | Hamro samosa… | My samosa… |

Give every recruit one short Angika line of their own: record it, drop it on their clip.

Every friend is a hero. Rule that makes it work: **one real face per generated clip.**
The group moments use shots from behind, freeze-frames and your REAL group photos, never one AI frame full of faces.

## Before you start: merge duplicates
If C06 / C07 / C13 are the same person as F3, use F3 only. If C08 = C15, use C08 only.
Delete any recruitment row below for a person who's a duplicate.

## The look
- **You (LEAD):** full black armored suit, cape, half-mask (as before)
- **Everyone else:** THEIR OWN CLOTHES from the photo + an **orange gamchha tied as a cape**. Cheap desi superhero look, and keeping their real outfit helps Veo keep their face.

## Story
**Act 1: The alarm (0:00–0:24).** Jamalpur wakes. The lead walks in. The chai-wala screams: the legendary samosa tray has vanished. The lead looks at the camera: he needs everyone.
**Act 2: Recruitment (0:24–1:38).** One gag per friend, ~5 s each.
**Act 3: Assemble (1:38–2:05).** Rapid lineup, the squad marches from behind, the culprit is revealed (the cow), then credits roll over your REAL group photos.

---

## Stills (Gemini / Nano Banana)
Upload ONLY that person's crop each time.

**Cameo still template**
> Keep this man's exact face, skin tone, hairstyle, beard and clothing from the reference photo. Add an orange cotton gamchha tied around his neck as a superhero cape. [POSE]. A narrow lane in Jamalpur, Bihar, an old railway town with red-brick British-era railway quarters, cycle-rickshaws and the green Kali Pahadi hill with a small Kali temple on top behind, at sunrise, dusty ground. Photorealistic, cinematic 35mm, warm side light, vertical 9:16.

Squad stills S1–S11 are as in PRODUCTION_PACK.md. New stills: R01–R13 (one per cameo, pose listed in the table below), plus S12 (chai-wala, no reference).

---

## Timeline and prompts
Veo settings: 9:16, highest quality, 8 s. Trim to the "Use" length in the edit.
Lead's cape in the foreground = "the shoulder and black cape of a caped man, seen from behind, out of focus in the foreground". This puts you in every recruitment shot without adding a second face.

### Act 1
| # | Use | Start | Prompt |
|---|---|---|---|
| 1 | 4 s | text | Wide establishing shot of Jamalpur, Bihar at sunrise: mist over red-brick British-era railway quarters, an old steam locomotive on display, railway tracks, the green Kali Pahadi hill with a small Kali temple on top behind, a rooster on a wall. Slow aerial push-in toward a narrow lane. Photorealistic, cinematic, vertical 9:16. Audio: rooster crow, distant temple bell. |
| 2 | 5 s | S3 | Low-angle close-up of black armored boots stepping slowly off a train onto the platform of Jamalpur Junction railway station, dust puffs in golden light, cape hem swaying. Camera tilts up to the utility belt. Audio: heavy footsteps on gravel. |
| 3 | 7 s | S1 | Tracking shot from behind as a man in a matte-black armored suit and long black cape walks out of Jamalpur Junction railway station into Sadar Bazar, Jamalpur, Munger, Bihar, an old railway town with red-brick British-era railway quarters, cycle-rickshaws and the green Kali Pahadi hill with a small Kali temple on top behind, cape rippling, a white cow crossing ahead. Audio: footsteps, cow bell. |
| 4 | 4 s | S12 | At a roadside chai stall in Sadar Bazar near Jamalpur Junction station, Munger, Bihar, a plump chai seller in a vest stares at an empty steel tray in horror, then throws his hands up and shouts. Photorealistic, cinematic, vertical 9:16. Audio: a dramatic shocked shout, a dropped ladle clangs. |
| 5 | 4 s | S2 | Slow push-in on the serious face of a man in a black armored suit and black half-mask over his eyes. He slowly turns to look straight into the camera. Subtle movement only. Audio: low dramatic music hit. |

S12 (chai-wala, no reference): "plump middle-aged Indian chai seller in a white vest at a roadside chai stall with a yellow wooden table, holding an empty steel tray, sunrise, photorealistic, 9:16"

### Act 2: Recruitment
Each prompt starts with: **"In [PLACE], Jamalpur, Munger, Bihar, at sunrise, the shoulder and black cape of a caped man are out of focus in the foreground. Beyond him,"** and ends with **"Photorealistic, cinematic, vertical 9:16."** Replace [PLACE] with that row's place from the table below.

| # | [PLACE] |
|---|---|
| 6 F2 | the road below Kali Pahadi hill, a small Kali temple on the hilltop |
| 7 F1 | a crowded lane in Sadar Bazar |
| 8 F3 | the old red-brick gate of the Jamalpur Locomotive Workshop, built in 1862 |
| 9 C01 | a mango orchard in Halimpur village |
| 10 C02 | a flat rooftop with Kali Pahadi hill in the distance |
| 11 C03 | a chai stall outside Jamalpur Junction railway station |
| 12 C04 | the open ground of JSA Stadium |
| 13 C05 | the green fairway of the Jamalpur Golf Course |
| 14 C06 | the stone steps up Kali Pahadi hill |
| 15 C08 | outside the colonial-era building of IRIMEE, the Indian Railways institute |
| 16 C09 | the fields of Safiabad village |
| 17 C10 | the hilltop Kali temple on Kali Pahadi |
| 18 C11 | a busy shopfront street in Sadar Bazar |
| 19 C12 | the road beside the railway tracks near Jamalpur tunnel |
| 20 C14 | a mud courtyard in Ithari village |
| 21 C16 | the old gate of Munger Fort |

| # | Who | Hero name | Use | Start still / [POSE] | Prompt middle |
|---|---|---|---|---|---|
| 6 | F2 | Speedster | 5 s | S4 | the man in aviator sunglasses skids his blue motorbike to a stop in a spray of dust and slowly lowers his sunglasses. Audio: engine roar, skid. |
| 7 | F1 | Strongman | 5 s | S5 | the bearded man with a red tilak and orange gamchha cape lifts a stuck wooden handcart out of a pothole in one heave. Audio: grunt, thud. |
| 8 | F3 | Gadget | 5 s | S6 | the bearded man in a tactical vest taps the phone strapped to his forearm; a blue glow lights his face; he nods. Audio: beep. |
| 9 | C01 | Thahaka (the laugh) | 5 s | R01: standing under a mango tree, grinning | the grinning man in a patterned shirt and orange gamchha cape laughs so hard that a mango drops from the tree into his hand. Audio: big laugh, thunk. |
| 10 | C02 | Network Man | 5 s | R02: on a flat rooftop holding a phone up high | the man in a maroon shirt and orange gamchha cape stands on a rooftop holding his phone to the sky, searching for signal, then pumps his fist in triumph. Audio: wind, a single notification ding. |
| 11 | C03 | Chai Master | 5 s | R03: at a chai stove holding two steel cups | the man in a brown kurta and orange gamchha cape pours chai from one cup to another from an impossible height without spilling a drop. Audio: liquid stream, sizzle. |
| 12 | C04 | Blaster | 5 s | R04: holding a party popper like a cannon | the man in a red striped t-shirt and orange gamchha cape aims a party popper like a bazooka and fires; confetti explodes across the lane. Audio: bang, kids cheering. |
| 13 | C05 | Professor | 5 s | R05: crouching over a map drawn in the dust with a stick | the man in clear-framed glasses and orange gamchha cape draws a plan in the dust with a stick, then pushes his glasses up; the lenses glint in the sun. Audio: scratching stick, a glint chime. |
| 14 | C06 | Selfie Cam (skip if = F3) | 5 s | R06: holding phone at arm's length | the bearded man in an orange gamchha cape raises his phone for a selfie; the flash fires and a nearby goat leaps in surprise. Audio: shutter click, goat bleat. |
| 15 | C08 | Babu | 5 s | R08: at a wooden desk on the street with files | the man in a formal light-blue shirt and orange gamchha cape slams a rubber stamp onto a government file with dramatic force; papers fly. Audio: stamp thud, paper flutter. |
| 16 | C09 | Shadow | 5 s | R09: half-hidden behind a haystack | the man in a black cap and orange gamchha cape rises silently from behind a haystack, startling a chicken that flaps away. Audio: rustle, chicken squawk. |
| 17 | C10 | Shankh | 5 s | R10: holding a conch shell | the man in a black shirt with a red tilak and orange gamchha cape blows a conch shell; a flock of birds bursts from the rooftops. Audio: deep conch blast, wings. |
| 18 | C11 | Thandi Man | 5 s | R11: shivering in a beanie in bright sun | in blazing sunshine, the man in a black beanie and orange gamchha cape shivers and sips hot chai while sweating villagers fan themselves around him. Audio: teeth chatter, slurp. |
| 19 | C12 | Rocket | 5 s | R12: in a sprinting stance | the man in a green check shirt and orange gamchha cape sprints down the lane so fast he overtakes a moving motorbike; his cape snaps behind him. Audio: whoosh, surprised horn. |
| 20 | C14 | Pehlwan | 5 s | R14: arm-wrestling at a charpoy | the man in a check shirt with a red tilak and orange gamchha cape wins an arm-wrestle on a charpoy so hard that the charpoy collapses. Audio: grunt, wooden crack, crowd gasp. |
| 21 | C16 | Mr Cool | 5 s | R16: walking, sunglasses on, adjusting collar | the man in dark sunglasses, white shirt and orange gamchha cape walks in slow motion adjusting his collar while villagers stare, fanning themselves. Audio: slow cool bass beat. |

(Not used: C07, C13, C15, which look like duplicates. If they're different people, copy any row and give them their own gag.)

### Act 3: Assemble
| # | Use | Start | Prompt |
|---|---|---|---|
| 22 | 16 s | — | **Lineup montage, no generation:** freeze the last frame of clips 5–21, 1 s each, with a whoosh sound on each cut. This is your "everyone together" moment, and every face is one Veo already got right. |
| 23 | 7 s | S7 (no face refs) | Slow-motion wide shot from behind: a large group of men march side by side down a narrow lane in Jamalpur, Bihar, an old railway town with red-brick British-era railway quarters, cycle-rickshaws and the green Kali Pahadi hill with a small Kali temple on top behind, one in a full black armored suit and long black cape at the center, all the others wearing everyday shirts with orange gamchhas tied as capes, capes billowing. Villagers step aside; a dog trots along. Golden sunrise, dust. Photorealistic, cinematic, vertical 9:16. Audio: epic drums, synchronized footsteps. |
| 24 | 5 s | text | Close-up: behind a haystack beside the railway tracks in Pattam village near Jamalpur, Munger, Bihar, a white cow chews slowly, a few crumbs of samosa pastry on its lips. It looks up at the camera, unbothered. Photorealistic, cinematic, vertical 9:16. Audio: music stops dead, slow crunching. |
| 25 | 4 s | S2 | Slow push-in on the masked man's face as he closes his eyes in silent despair. Subtle movement only. Audio: a single cow bell clank. |
| 26 | 10 s | — | **Credits on REAL photos, no generation:** the birthday group photo, the Durga Puja group photo and the white-kurta selfie, slow pan and zoom on each. Overlay each friend's hero name on screen in CapCut. Final card: "Jamalpur Ke Rakshak · Jamalpur, Munger, Bihar – 811214". |

S7 for this cut: "a large group of men seen from behind walking down a lane in Jamalpur, Bihar, red-brick railway quarters on both sides; one in a full black armored suit and cape at the center, the rest in everyday shirts with orange gamchha capes; faces not visible". Build it with no face references.

## Totals
- Generated clips: 23 (#22 and #26 need no generation)
- Stills: about 25
- Budget for 2 attempts per clip, so roughly 45–50 generations

## Finish
1. Runway: color-match everything to clip 3.
2. CapCut: cut in order 1 → 26. Add "Abhinav KR · AI-generated" small, faded, bottom-center.
3. Before posting: get a yes from every friend in it.
