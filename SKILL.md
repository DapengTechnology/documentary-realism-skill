---
name: documentary-video-prompts
description: >-
  Write and refine ultra-realistic observational documentary video generation prompts
  (for Muse, Seedance, Sora, Veo, Kling, Runway, etc.) with pure-positive single-box
  structure (optional negative prompt for dual-box UIs), timed 10s scene breakdowns,
  35mm indie-film low-key lighting, anti-AI-face & subtle natural skin imperfections,
  strictly no-dialogue ambient audio, visual/presence contrast, one-by-one sequential
  interactions, and multi-clip series continuity. Use when writing, translating, splitting,
  or revising documentary-style video prompts, pitching everyday documentary topics, or
  writing companion short-video copy (纪录片质感视频提示词、超写实纪录片、毛孔真实感、
  自然皮肤瑕疵、反AI味、强压暗部、无对白环境音、分镜时间轴、反差感、后台上台、日常切片、10秒分段续写).
---

# Documentary Realism Video Prompt Writer

Write copy-ready, ultra-realistic observational documentary video prompts. Focus purely on prompt craft and directorial control—do not invoke proprietary video-generation APIs unless the user explicitly asks to render a video with a separate tool.

## Workflow & Modes

Identify what the user needs and respond directly in that mode:

1. **Write a new prompt**: Build the complete pure-positive 4-part prompt (adding optional Part 5 Negative Prompt only when a dual-box UI is requested) from the user's premise.
2. **Revise an existing prompt**: Change only the requested dimension (e.g., ethnicity, skin pore detail, pacing, contrast, one-by-one interactions, stage scale) while preserving all previously locked rules (especially no-dialogue audio and continuity).
3. **Split or continue a series**: Break any sequence exceeding 10 seconds into linked **10s** parts (`Part 1`, `Part 2`, `Part 3`...) with explicit continuity locks and a handoff table.
4. **Translate / localize**: Convert seamlessly between English and Chinese without losing concrete cinematography, skin-detail, or negative-prompt constraints.
5. **Pitch everyday documentary topics**: Offer grounded "ordinary slice-of-life" concepts (unscripted, anti-melodramatic, reliant on light, micro-expressions, and ambient sound) plus 2–3 series umbrellas.
6. **Companion social copy**: When asked (e.g., Douyin / Xiaohongshu caption), write concise, grounded copy that matches the film's quiet-to-powerful tone plus relevant hashtags.

**Hard Duration Rule (Strict 10s Only)**: Every individual generated video prompt MUST be **strictly 10 seconds** (`Duration: 10 seconds`). Never generate prompts of any other duration (no 5s, 8s, 12s, 15s, 20s, 30s, etc.). Whenever a premise, action sequence, or reveal cannot fit cleanly within 10 seconds, automatically decompose it into multiple linked **10-second** prompts (`Part 1`, `Part 2`, `Part 3`...), each with its own `0–10s` timeline, strict continuity locks, and a handoff table.

**Concise High-Signal Prompt Discipline (精炼短句、单框纯正向防反读与粉红大象)**:
- Keep every 10s prompt **clean, natural, and concise (~150–320 words)** with short, concrete visual sentences. Never bloat a 10s prompt to 600–800 words by pasting multiple repetitive `[Core Control Blocks]` or repeating the same instruction across four sections—excess length dilutes model attention and causes subjects to rush, overlap, or drift.
- **Single-Box Pure-Positive Output by Default (单框模型默认彻底不输出 `Negative Prompt:` 块)**: Most modern video generators (Muse / Muse Video 2, Sora, Veo, Seedance, Runway, etc.) have **only ONE single prompt box** with no dedicated Negative Prompt field. Pasting `Negative Prompt: beauty filter, airbrushed plastic skin, oversaturated HDR, commercial ad style` into a single box causes models to **read those terms positively and inject porcelain smoothing + commercial HDR**!
  - **Default**: Output a **pure-positive 4-part prompt** (Premise & Framing → Timeline `0–10s` → Camera, Exposure & Color → Audio — Absolutely No Dialogue) with **ZERO `Negative Prompt:` section inside the copy-ready prompt**. Express every visual, skin, lighting, solo-identity, and audio constraint 100% positively.
  - **Dual-Box Exception**: Only append Part 5 (`Negative Prompt`, compact ~12–18 static-artifact tokens) when the user explicitly requests a negative prompt or specifies a dual-box workflow (e.g., ComfyUI / Wan / Kling dedicated negative field).
- **No "Pink Elephant" action/motion prohibitions anywhere (正负面都严禁写“转向/掉头/倒退”等动作词)**:
  - **NEVER** put motion/direction verbs (`turning around`, `reversing direction`, `U-turn`, `direction reversal`, `flip`, `stepping back`, `bouncing backward`, `retreating`, `running`, `swapping positions`, `changing/morphing scenery`) in either the positive prompt OR an optional Negative Prompt.
  - Even in a dual-box Negative Prompt, keep tokens strictly to **static visual/skin/identity/audio artifacts** (~12–18 tokens).
- **Top 2 AI Video Failure Priorities** (guard via **pure positive trajectory** + explicit identity anchors):
  1. **Direction & Scenery Stability (不能走着走着方向和风景变了)**: Anchor strictly with positive motion & geography (`walks steadily straight ahead from left to right along a continuous tree-lined street as storefronts glide smoothly past in the background`), zero motion-prohibition words.
  2. **Zero Character Clones (人物不能出现复制体)**: State positively that the protagonist is the sole main figure (`Only ONE lone climber / main subject is present`; any extras look clearly distinct).
- **Only load specialized modules when the scene actually needs them** (e.g., handwriting, firearms, 360° stadium). Keep everyday prompts lean and focused.

**Default output language**: Write the video prompt in **English** (best model adherence across Seedance, Sora, Veo, Kling, etc.) unless the user asks for Chinese or bilingual output. Wrap the prompt in a clean code block so it is ready to copy, followed by a brief 1–3 line director's note highlighting the key control points.

---

## Prompt Structure (4-Part Pure-Positive Default; Optional Part 5 for Dual-Box UIs Only)

Build every full prompt in this exact order:

1. **Premise & Framing**
   - **35mm Indie Film Realism Anchor (避免商业风光片/数码游戏 CG 触发词)**: Anchor visually in **`Raw observational East Asian indie film footage (handheld 35mm cinema realism, quiet unscripted candid moment)`** (or equivalent gritty 35mm cinema documentary)—**avoid** `BBC Earth / National Geographic`, `4K`, `ultra-detailed`, `expedition camera`, or glowing scenic buzzwords (`raking sun`, `backlit floating crystals`), which push modern models (Muse 2, Veo, Grok) straight into glossy HDR wallpaper or PS5 survival-game CG.
   - **Anti-AI-Template Subject Identity**: Explicitly anchor **ordinary, unglamorous human bone structure** (`ordinary, unglamorous young East Asian woman in her mid-20s with plain everyday facial features, slightly fuller natural cheeks, unshaped dark eyebrows, calm/tired eyes, messy stray strands of straight black hair`) so the model breaks out of its default symmetrical porcelain AI-beauty face.
   - **Matte Light-Absorbing Wardrobe**: Prefer heavy matte textiles that absorb light naturally (`thick fuzzy pilling wool coat`, `coarse matte knit beanie and wool scarf`, `heavy matte faded cotton-canvas winter parka`, `muted ribbed knit sweater`). Avoid shiny/wet technical nylon or `scuffed dark hardshell` in close-ups (modern models render them with rubbery plastic/PS5 specular shaders).
   - Setting & atmosphere, solo/headcount lock (`Only ONE lone climber / main subject is present`), plus mandatory target duration (`Duration: 10 seconds` — strictly 10s only; never output any other duration).
   - For `Part 2+` clips: open with `Continue seamlessly from Part N` and restate identical facial identity, hairstyle, makeup, outfit, body proportions, and venue.
2. **Scenes / Timed Timeline (Strictly 0–10s per Prompt)**
   - Every single prompt MUST use explicit time spans totaling **10 seconds** (e.g., `0–6s`, `6–10s` or `0–3s`, `3–7s`, `7–10s`), with one clear physical action and camera move per beat.
   - **Physically Achievable Cinema Editing (实拍物理法则：特写转大远景用实拍硬切，禁用超物理倒飞变焦)**: Never write an impossible continuous camera move inside 10s (such as starting on a tight 85mm close-up and floating 200m backward/upward into a sweeping aerial mountain panorama in 3 seconds)—impossible camera physics force video models out of live-action 35mm film space into CGI/drone-VFX/video-game cutscene rendering. When a 10s clip needs both an intimate close-up and a vast panoramic reveal, use a **`Clean editorial film cut to a wide static 35mm landscape shot from a distant vantage point`** (e.g., `0–6s` 85mm close-up → `6–10s` clean editorial cut to wide 35mm panorama), or split into two linked 10s parts.
   - If a story or multi-beat concept needs more than 10 seconds, never stretch a single prompt past 10s—automatically decompose it into multiple linked **10-second** prompts (`Part 1`, `Part 2`, `Part 3`...), each with a `0–10s` timeline and a continuity handoff table.
3. **Camera, Exposure & Color (默认前侧机位 ~45° 侧前方跟拍 + 强压暗部防假补光 + 85mm 光学景深 + 35mm 胶片质感)**
   - **Default Camera Angle — Front-Three-Quarter Side Tracking (强制默认前侧机位，非 90° 正侧、非正面摆拍)**: Always default to a **steady front-three-quarter side observational handheld tracking shot (~45-degree front-side angle, consistent 180° camera side throughout all 0–10s, with authentic natural heel-to-toe walking micro-sway)** gliding smoothly ahead and slightly to one side of the subject—NOT a flat 90° pure side profile and NOT dead-center commercial head-on framing. Front-three-quarter framing captures both eyes, natural skin pores/imperfections, side-lit shadow depth, and single-axis forward momentum simultaneously.
   - **Optical Lens & Shallow DOF**: Pair front-three-quarter framing with tight `85mm telephoto 35mm-film close-up` optics and very shallow optical depth of field (`melting the background into heavy soft dark bokeh`) for expression/portrait beats, avoiding over-sharp medium shots that expose procedural CG/UE5 background textures.
   - **Deliberate Underexposure & Crushed Blacks (反“自动正面柔光箱补光”与“暗部抬灰”硬规则)**: Modern RLHF-aligned video models aggressively paint an invisible warm front fill-light onto faces and lift blacks into muddy HDR grey. Actively counter this in moody, transit, winter, outdoor, or overcast scenes with:
     - `Deliberately underexposed low-key natural overcast daylight` (or dim ambient side skylight)
     - `Face sits half in dim cool ambient side light and half in deep natural shadow` — strictly ambient environment light, zero artificial front glow
     - `Rich crushed black shadows in hair, dark clothing folds, dark rock/structures, and deep background`
     - `Shot on 35mm film stock with authentic natural lens softness, fine organic film grain, subtle low-light shadow noise, and a muted cold slate-blue desaturated indie-film palette`
     - *(For explicitly bright utilitarian interiors such as backstage fluorescent corridors, keep authentic raw practical overhead fluorescent falloff without artificial beauty fill light.)*
4. **Audio — Absolutely No Dialogue (Default Hard Rule) & Clean Mix Hierarchy**
   - Unless the user explicitly asks for speech or music, **always** enforce:
     - `Completely silent protagonist; zero dialogue, zero speaking, zero narration, zero voice-over, zero singing, zero whispered words, zero music.`
   - List 4–6 concrete, scene-specific **diegetic environmental sounds** (e.g., distant metallic rail rumble, boots crunching snow, soft steady breathing in crisp cold air, subtle matte fabric rustle, faint wind across concrete or open ridge, footsteps, soft hand-on-shoulder pats, distant-to-roaring stadium cheering).
   - **Foreground vs. Background Audio Hierarchy (High-Noise Scenes)**: When a sharp primary sound (e.g., gunfire, footsteps, breathing) coexists with loud ambience (helicopter rotors, high wind, stadium roar), rank the primary sound clearly in the foreground and keep wind/rotors controlled low in the background bed. Never write `violent wind hammering the microphone`.
5. **Optional Negative Prompt (Dual-Box UIs ONLY — Omit by Default for Single-Box Models)**
   - **OMIT this section completely by default** for single-box generators (Muse, Sora, Veo, Seedance, Runway) so negative tokens never bleed positively into the output.
   - Only include it when the user explicitly requests a Negative Prompt or uses a dual-box tool with a separate Negative Prompt field. Keep it a compact 1-line static-artifact list (~12–18 tokens) with **ZERO motion/direction verbs**: `cloned person, duplicated protagonist, heavy acne, severe breakouts, beauty filter, airbrushed plastic skin, poreless skin, flat lighting, oversaturated HDR, commercial ad style, slow motion, dialogue, speaking, narration, music, subtitles, watermarks`.

---

## Core Realism Rules (Always On)

### 1. Anti-AI-Face, Fine Pores & Restrained Natural Skin Imperfections (破 AI 模板脸 + 细致毛孔 + 克制自然皮肤瑕疵)
**Default hard rule on every human subject**: Never describe a face as merely "beautiful" or "realistic," and **never soften skin detail** with cosmetic/AI-polish words (`flawless`, `smooth`, `clean complexion`, `clear skin`, `4K`, `ultra-detailed`) in the positive prompt. Enforce raw human realism positively across **Premise**, **Close-Up beats**, and **Camera/Exposure**:
- **Shatter the AI symmetrical pretty-template face**: Anchor **ordinary, unglamorous bone structure** (`ordinary, unglamorous young East Asian woman with plain everyday facial features`, `slightly fuller natural cheeks`, `unshaped natural eyebrows`, `stray messy strands of straight black hair falling loosely across the cheek`).
- **Clean bare matte skin + fine pores + subtle natural skin imperfections (克制精准甜点区)**:
  - `completely bare, unretouched matte skin matching the dim ambient light`
  - `fine facial pores naturally visible across the cheeks, nose, and forehead`
  - `subtle natural skin imperfections (faint old acne marks, tiny natural moles or light freckles, slight natural uneven tone across the cheeks, subtle under-eye shadows and fine creases)`
  - `subtle natural cold pink flush on cheeks and nose tip` (or subtle natural sheen/perspiration under stage lights), `calm unpainted natural lips`, `natural blinking`, and `tiny involuntary facial muscle movements`.
- **HARD BAN on survival-horror / grime SFX overkill (严禁堆砌泥垢冻伤特效词)**: Never stack harsh grime/frostbite buzzwords (`gritty`, `wind-chapped`, `scuffed face`, `heavy frost/ice crust on eyelashes`, `dry cracked bleeding lips`, `muddy`) in the positive prompt—modern models (especially Muse 2) over-interpret these into grey muddy cheek blotches, thick fake white eyelash crust, and PS5 survival-game SFX makeup! Keep skin **clean and bare**, with only **subtle, restrained real-human imperfections** (faint old acne marks, tiny moles/freckles, pores, slight uneven tone, cold pink nose tip).
- **Lighting that preserves real skin relief (防“假正面补光”糊成瓷肌)**: In moody, overcast, outdoor, or transit scenes, deliberately underexpose with dim side ambient light (`Deliberately underexposed low-key natural overcast daylight`, `face half in dim cool ambient side light and half in deep natural shadow`, `rich crushed black shadows`) so real skin relief, subtle imperfections, and pore shadows stay crisp instead of getting washed out by AI auto-relighting. Only use bright utilitarian overhead lighting when the scene specifically calls for bright interiors (like fluorescent backstage corridors).
- **Single-box vs. Dual-box**: In single-box prompts (default), **never** paste `beauty filter / plastic skin / poreless skin` into a `Negative Prompt:` block (prevents single-box positive bleed!). Reserve negative skin-artifact tokens strictly for dual-box tools when requested.

### 2. Restrained, Unscripted Performance
- Favor quiet, authentic micro-expressions (exhaustion, focus, calm relief, subtle curiosity, understated amazement) over theatrical acting.
- **Direct eye-contact ("look at lens") beat**: When a subject turns to look at the camera, hold direct eye contact for ~2 seconds with natural blinking and no forced smile, then shift the gaze away naturally.
- For everyday slice-of-life scenes, treat the camera as an invisible observer—no posing for the lens.

### 3. Demographic & Identity Precision
- When the user specifies an Asian, Chinese, or Korean subject, describe the ordinary facial structure and features explicitly in the premise and close-ups (e.g., `ordinary, unglamorous young East Asian woman with plain everyday facial features, dark brown eyes, natural straight black hair`), and exclude mismatched traits (`Western facial features, Caucasian appearance`) in the optional Negative Prompt only when using a dual-box UI.

### 4. Consistent Walking Direction, Spatial Geography & Camera Axis Lock (方向、空间地理与轴线锁定)
Video models frequently scramble geography when subjects shift direction—for example, making them turn around mid-walk and hallucinating the exact same forward landmark (like an athletic field) behind them too. Enforce strict spatial and directional continuity in every walking clip:
- **Anchor distinct spatial geography (front / back / left / right)**: Explicitly fix where each landmark sits in space (e.g., `strictly ahead: open athletic field; strictly behind: shaded tree-lined brick walkway; to the right: brick classroom building / shopfronts`). Never let a forward landmark duplicate itself in the opposite direction.
- **Prefer front-three-quarter side tracking (前侧机位，非 90° 正侧机位) & lock one clear movement vector by default**: Default to a **front-three-quarter side observational tracking camera (约 45° 侧前方跟拍)** gliding smoothly ahead and slightly to one side of the subject as they walk continuously forward along one unwavering path (e.g., `diagonally forward from back-left toward front-right` or `steadily forward alongside the retreating front-three-quarter camera`). Avoid defaulting to a flat 90-degree pure side profile (which hides half the face and flattens emotion). Front-three-quarter tracking maximizes eye/micro-expression readability, directional rim-lit facial pore sharpness, spatial depth, and single-axis directional stability. Only use pure 90° side profile, dead-center head-on, or rear-following angles when explicitly requested by the user or required by a specific beat.
- **Keep one consistent camera orientation & 180° side for the entire 10s clip (NO mid-clip flips)**: Stay strictly on ONE side of the 180-degree axis for all 0–10s—never cross the axis and never swing the camera from front-facing to rear-following (or left side to right side) inside a single 10s clip. Mid-clip orientation flips are a primary trigger causing video models to make walking subjects abruptly spin around 180° and reverse direction. If a perspective shift is truly needed, place it cleanly at the cut boundary between two 10s parts.
- **Lock relative left/right positions for pairs**: When filming two people (e.g., a couple walking side by side), explicitly lock who is on the **left** and who is on the **right** throughout the clip and across all parts.
- **Pure positive directional stability (用纯正向轨迹锁方向，严禁写“别转向/别掉头”)**: Never write `turning around`, `reversing direction`, `U-turn`, `swapping left-right positions`, or `morphing scenery` anywhere in the positive prompt OR the Negative Prompt (models read those verbs literally and execute them!). Instead, reinforce steady motion purely positively (`walks steadily straight forward from left to right along the same continuous brick street while trees and shopfronts glide smoothly past in the background`). A story-motivated direction change is written only when actually desired as a concrete beat (`pauses calmly by the café doorway on the right and steps inside`).
- **One-way threshold crossing via positive settling (用正向内部停留稳住单向进出)**: Whenever a subject crosses a threshold (boarding a vehicle, stepping through a doorway, crossing a curtain), leave 2–3s firmly settled **inside** the new interior (anchored positively by interior visuals, forward continuation inside, and acoustic shift). Never write negative motion verbs like `stepping back out`, `bouncing backward`, or `retreating` in the prompt or Negative Prompt.

### 5. Single-Instance Character Integrity & Zero Cloning (人物唯一性锁，防分身复制)
When a protagonist moves from one spot to another (e.g., rising from a desk to walk to a chalkboard) or shares a room with background extras, video models frequently hallucinate a "residual clone" of the exact same person still seated/lying at the desk or copy the protagonist's face/outfit onto other people. Prevent character duplication structurally:
- **Explicitly declare exact headcount & empty furniture**: In solo scenes, explicitly state `Only ONE single person is present in the entire room; every other desk and chair is completely empty`. Whenever the subject leaves a seat/spot, explicitly write `leaving the chair and desk visibly empty behind them`.
- **Differentiate secondary characters visually**: When other people enter or appear in the same frame, give them clearly distinct age, build, hair, and clothing colors from the protagonist, and explicitly state `no other person resembles the protagonist or wears the same outfit`.
- **Dual-box reinforcement**: When using a dual-box UI with a Negative Prompt field, also include `duplicated protagonist, cloned person, two identical people, doppelganger, residual figure left at desk, multiple copies of the same person, cloned faces`.

---

## Specialized Craft Modules (Apply When Relevant)

For ready-to-paste control blocks, negative-prompt banks, and full worked examples across all four documentary archetypes, read [references/modules-and-templates.md](./references/modules-and-templates.md).

### A. Visual & Presence Contrast (反差感)
Use explicit contrast engineering whenever the prompt hinges on a dramatic shift:
- **Mundane-to-Extraordinary Reveal** (e.g., ordinary bedroom opening onto Earth & a satellite in outer space): Keep the opening segment completely ordinary, lived-in, even slightly boring (wrinkled sheets, slippers, bedside table, soft daylight). **Never foreshadow** the twist before the reveal moment (e.g., door opening).
- **Ordinary-to-Spotlight Presence Shift** (e.g., backstage girl → stadium headliner):
  - Before the threshold/curtain: explicitly lock ordinary posture—relaxed shoulders, natural arm swing, unhurried pace, casual understated demeanor; forbid model walking, posing, or early confidence.
  - Immediately after crossing the threshold: shift to upright posture, lifted head/chin, open shoulders, purposeful stride, composed charismatic gaze—effortless and believable, never theatrical.
  - Include a dedicated `Visual Contrast — Extremely Important` block summarizing the exact before vs. after body language.

### B. One-by-One Oncoming Sequential Interactions — Grounded *Chernobyl*-Style Corridor Send-Off (迎面逐个致意：安静鼓掌与沉稳拍肩)
When a walking protagonist advances down a corridor and receives wordless encouragement/solidarity from people along the way (such as backstage crew, colleagues, or teammates):
- **Lock ONE unbroken front-three-quarter side tracking camera for all 0–10s (默认前侧机位跟拍，非正侧机位)**: Track smoothly ahead and slightly to one side of the protagonist from a consistent ~45-degree front-three-quarter angle as she walks continuously straight forward along the corridor—keeping both eyes, facial pores, and forward path clearly visible without crossing the 180-degree axis or flipping front-to-rear mid-clip.
- **Oncoming forward-path spatial choreography (前面来的人逐个迎面擦肩)**: Every person interacting with the protagonist is positioned **ahead along her forward path**—in a left-to-right side-tracking shot, they enter strictly one at a time from the **right (forward) edge of the frame ahead of her** (NEVER popping up from behind on the left). As the protagonist walks steadily left-to-right past each oncoming person, that person passes smoothly behind her and exits completely out the **left (trailing) edge of the frame** before the next single person enters from ahead.
- **Solemn, grounded *Chernobyl*-style emotional gravity (切尔诺贝利式沉静庄严感)**: Avoid bubbly commercial cheeriness, theatrical high-fives, or synchronized cheering lines. Favor quiet, restrained, weighty wordless respect and human solidarity: each oncoming person either **stands/steps slightly aside ahead offering quiet, steady rhythmic applause (clapping respectfully with serious, warm eyes)** OR **meets her head-on along her stride to give a firm, steady, weighty reassuring pat on her shoulder (paired with a silent nod)** as she passes.
- Write out each person **individually in chronological order** (`First... After he passes completely behind her into the background... After a clear quiet interval... Next...`).
- Append a `CRITICAL INTERACTION RULE` block enforcing:
  - Only **ONE** oncoming person from ahead interacts at any given moment.
  - Each person completely passes behind the protagonist and exits frame before the next appears, leaving a clear quiet interval.
  - Never allow crowding, surrounding, approaching from behind, simultaneous approaches, simultaneous touching, or synchronized gestures.
  - The protagonist never stops or changes walking direction—continuing straight forward with only quiet nods, subtle composed eye contact, or a faint restrained smile.

### C. Multi-Part 10s Series Splitting & Seamless Handoff (多段 10s 拆分)
Whenever a story needs more than 10 seconds (or when splitting/continuing a series), always split it into linked **10-second** clips (`Part 1`, `Part 2`, `Part 3`... — never 15s or any other duration):
- **Identity, Outfit & Direction Lock**: State explicitly in every continuation prompt that facial identity, hairstyle, makeup, **outfit**, body proportions, venue, **walking direction**, and **left/right relative positions** (for couples/groups) remain identical; never let clothing change or walking direction flip between clips unless requested.
- **Cut-Boundary Handoff**: End `Part 1` right before a major spatial reveal or threshold (e.g., walking toward the black stage curtain from behind without showing the stadium yet); begin `Part 2` on that exact same motion and screen-direction crossing the threshold so edits stitch cleanly without position or direction jumps.
- **Handoff Table**: After the prompts, include a compact markdown table comparing `Part 1` and `Part 2` across: Subject (人物), Outfit (服装), Direction & Positioning (行进方向与左右站位), Camera (镜头), Setting (场景), and End/Start Handoff Frame (衔接帧).

### D. Reference Image Scene Translation (参考图场景提取)
When the user supplies a reference image (e.g., a stadium concert photo):
- Extract and describe **only the architectural scale, spatial layout, lighting, and crowd atmosphere** (e.g., `gigantic multi-tier 360-degree enclosed stadium with stacked curved seating, extended central runway, reflective black flooring, overhead lighting rigs, and an endless ocean of shimmering blue/purple/pink/white LED light sticks`).
- Do **not** copy people, outfits, choreography, text, or logos from the reference image unless the user explicitly asks to.
- Upgrade vague venue terms (like `massive arena`) to structurally specific descriptors and forbid `small venue, sparse crowd, empty upper tiers, flat stage` in the Negative Prompt.

### E. Authentic Handwriting & Causal Stroke Emergence (真实手写与落笔出字)
Whenever a subject writes on a chalkboard, whiteboard, or notebook, video models often render overly neat printed typography or pre-paint the text onto the surface before the hand reaches it. Enforce strict physical writing causality:
- **Blank surface before contact**: Explicitly state that the target writing area starts **completely blank** before the chalk/pen tip touches it.
- **Strict stroke-behind-tip causality**: Specify that every mark appears **only at and strictly behind the moving tip in real time**, stroke by stroke—never ahead of the hand and never pre-written before the tip passes over it.
- **Keep stroke volume physically realistic for the beat**: Within a 3–4s beat, write only a short symbol or final line (e.g., `P = NP`) rather than multiple long equations so the model does not shortcut by pre-rendering text.
- **Imperfect human handwriting (never typeset)**: Never describe handwriting as `clean`, `neat`, or `crisp`. Explicitly request `natural, slightly rushed, uneven human handwriting with varied chalk pressure, subtle slant, slight irregularities in size and line thickness, and rough matte chalk dust`—and exclude `printed font, computer typography, overly neat textbook handwriting, text appearing before the chalk tip touches the board, pre-written text being traced over, premature letters popping in ahead of the hand` in the Negative Prompt.

### F. Realistic Firearms, Ejection Physics, Aim-Impact Alignment & Tactical Optics (真实枪械抛壳、重武器与夜视物理)
For grounded military/tactical training documentary scenes involving firearms, mounted heavy weapons, or night-vision optics, prevent video-game clichés and broken ballistics:
- **Single-shot rifles & pistols — strict right-side single-casing ejection**: Standard rifles and semi-automatic pistols have their ejection port strictly on the **right side** (or top-right on pistol slides). Favor slow, distinct single shots (~1 shot/second) or brief 2–3 round controlled bursts, and explicitly state that on each shot **exactly ONE small empty spent brass casing** ejects strictly outward to the **right** (2–4 o'clock)—keeping the left half of the screen completely clear.
- **Heavy / high-rate-of-fire & helicopter mounted weapons — enclosed brass catcher (avoid "Pink Elephant" brass rain)**: For rotary miniguns (e.g., M134), machine guns, or helicopter door guns, **never** describe `"streams / cascades / showers of brass casings"` in the positive prompt (mentioning dense casings triggers models to scatter floating brass randomly across the whole frame). Instead, specify a real-world **fully enclosed canvas brass-catcher bag / sealed lower chute** (authentic aviation FOD safety gear) so **zero** loose brass falls visibly in frame, and ban `loose flying shell casings, falling brass shells, brass rain, scattered casings` in the Negative Prompt.
- **Invisible supersonic projectiles (never casings from the muzzle)**: Fired bullets travel supersonically and are completely **invisible** in flight; only a tiny brief wisp of pale grey propellant smoke (and subtle compact muzzle spark) exits forward from the muzzle—never whole brass cartridges or visible shell casings flying out of the barrel.
- **Active weapon swivel & strict 1:1 barrel-to-impact alignment**: For mounted/swiveling guns, explicitly describe the gunner's gloved hands **actively pushing/pulling the grips to swivel and pan the barrels across the target** (so the gun does not freeze rigidly in one direction). Explicitly bind impact dust/debris to erupt **exclusively at the exact single spot where the barrels point along a straight line of fire**, moving in synchronized lockstep with the swiveling muzzle. On rapid-fire mounted guns, realistic subtle **1-in-5 faint military tracer streaks** (not thick sci-fi laser beams) help anchor visual collinearity between muzzle and impact point.
- **Raw optical perspective (zero FPS HUD)**: Use a slightly offset real helmet-cam or shoulder optical angle—never a centered video-game crosshair, HUD, ammo counter, or cartoonish giant orange fireballs. When night vision is requested, specify authentic **White Phosphor NVG optics** (pale blue-white monochrome, soft circular optical vignette, fine photon grain, realistic near-field weapon softness, crisp IR laser beam) instead of flat neon-green game overlays.
- **Exclude broken ballistics & muddy audio in Negative Prompt**: `shell casings flying to the left, casings spraying across both left and right sides, loose flying shell casings, falling brass shells, brass rain, whole brass cartridges flying out of the muzzle, bullets turning into shell casings, static frozen gun barrel locked in one direction, misaligned dust impacts, dust erupting far away from where the barrel is pointing, giant cartoonish orange muzzle fireballs, thick sci-fi laser beams, video game HUD, crosshair, ammo counter, minimap, muffled gunfire, gunfire drowned out by wind noise, distorted microphone wind clipping`.

---

## Revision Discipline

- When the user gives a short follow-up tweak (e.g., `"英文"`, `"要求亚洲女生"`, `"分成2个10s"`, `"一个一个鼓励，不要一拥而上"`, `"出去前很平常，出去后自信反差"`), apply the change cleanly while keeping all previously established constraints intact.
- Never silently drop the **strict 10-second duration rule** (every prompt must be exactly 10s; auto-split into multiple 10s parts when a story exceeds 10s), **default front-three-quarter side tracking camera (~45° front-side, NOT flat 90° side profile, NOT dead-center head-on, consistent 180° camera side throughout with natural heel-to-toe micro-sway)**, **single-box pure-positive output (omit `Negative Prompt:` by default unless a dual-box UI is requested)**, **No Dialogue** audio rule, **35mm indie-film realism anchor (avoiding `4K / National Geographic / expedition camera` glossy/CG triggers)**, **deliberately underexposed low-key ambient lighting with rich crushed black shadows (blocking AI automatic warm front fill-light)**, **anti-AI-template ordinary bone structure + fine visible facial pores + restrained subtle natural skin imperfections (with zero grime/frostbite SFX overkill)**, **matte light-absorbing textiles**, **physically achievable cinema camera moves (editorial cut instead of impossible close-up-to-aerial pullback)**, **pure positive walking direction & spatial geography lock (zero motion verbs anywhere)**, **single-instance character integrity (no cloning)**, **authentic handwriting causality (when writing appears)**, or **outfit/identity continuity** during rewrites.
- End each major revision with a 1–2 sentence director's note highlighting the critical control point (and optionally a concise control-keyword line when helpful).
