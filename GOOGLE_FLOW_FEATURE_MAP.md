# GOOGLE_FLOW_FEATURE_MAP.md

## Google Flow UI, Controls, Workflows & AI Visual Studio Implementation Map

**Document version:** 1.0\
**Research date:** 2026-12-06\
**Target project:** Khmer AI Studio --- AI Visual Studio\
**Reference product:** https://flow.google.com/\
**Document status:** Product research and implementation specification\
**Audience:** ChatGPT, AI coding agents, software architects, UI/UX
designers, and developers

------------------------------------------------------------------------

## 1. Purpose

This document maps the user-facing capabilities and workflows of Google
Flow to the planned Khmer AI Studio AI Visual Studio.

The objective is to reproduce the **core user experience and supported
filmmaking capabilities as closely as technically and legally
possible**, while creating an original, modern interface suitable for
Khmer AI Studio.

This is a functional reference and implementation specification. It is
not Google's source code, an official Google specification, or a claim
that every Flow feature is available through a public API.

### 1.1 Product design principles

1.  Study the real product UI and official Help Center before
    implementing a feature.
2.  Reproduce workflows and useful interaction patterns, not Google's
    proprietary source code, branding, or private assets.
3.  Use original Khmer AI Studio visual design, labels, icons, and
    components.
4.  Keep Story Writer and AI Visual Studio as separate applications.
5.  Build on existing `modules/ai_visual_studio/` code after inspecting
    it.
6.  A button is not complete until its action, state, validation,
    feedback, and error handling work.
7.  Distinguish documented Google Flow features from proposed Khmer AI
    Studio enhancements.
8.  Distinguish API-supported operations from UI-only or
    subscription/region-dependent capabilities.
9.  Never promise a feature when the selected model or provider does not
    support it.
10. Preserve originals and version history when editing generated media.

------------------------------------------------------------------------

## 2. Evidence and confidence labels

Use these labels throughout implementation:

  -----------------------------------------------------------------------
  Label                               Meaning
  ----------------------------------- -----------------------------------
  **DOCUMENTED**                      Described in current official
                                      Google Flow pages or Help Center

  **MODEL-DEPENDENT**                 Availability depends on selected
                                      model

  **PLAN/REGION-DEPENDENT**           Availability depends on
                                      subscription, country, platform, or
                                      rollout

  **PROPOSED**                        A useful Khmer AI Studio feature
                                      inspired by the product, not
                                      asserted as a Google Flow control

  **VERIFY IN LIVE UI**               Exact label, placement, or
                                      interaction must be checked in the
                                      live product before copying
  -----------------------------------------------------------------------

Google Flow changes frequently. The developer must re-check official
documentation and live UI before implementation and before claiming
parity.

------------------------------------------------------------------------

## 3. Google Flow product model

Google describes Flow around three broad stages:

1.  **Plan** --- develop ideas and work with the project-aware creative
    Agent.
2.  **Create** --- generate images and videos from text, images, frames,
    ingredients, and other supported inputs.
3.  **Refine** --- iteratively edit media and adjust assets using
    natural-language instructions and available controls.

The product currently references Google generative model families
including Veo, Gemini Omni, and Nano Banana. The available model names
and capabilities can change.

### 3.1 High-level user journey

``` text
Open Flow
  -> Create or open a project
  -> Plan ideas with Agent (optional)
  -> Add or generate assets
  -> Compose prompt
  -> Choose Image or Video
  -> Select model and generation settings
  -> Generate
  -> Review output
  -> Save / organize asset
  -> Refine, edit, or extend (if supported)
  -> Add clips to Scenebuilder
  -> Arrange and trim clips
  -> Preview sequence
  -> Download scene or media
```

------------------------------------------------------------------------

## 4. Workspace and project management map

### 4.1 Project entry and workspace

**DOCUMENTED / VERIFY IN LIVE UI**

Expected user tasks: - Start a new project. - Open an existing
project. - Work within a project containing generated and uploaded
media. - Use project assets as references in later generations. - Keep
generated versions and outputs associated with the project.

### 4.2 Required Khmer AI Studio project controls

The following is the proposed implementation control map. Exact Google
menu labels and positions must be verified in the live UI.

  -----------------------------------------------------------------------
  Proposed control        Action                  Required behavior
  ----------------------- ----------------------- -----------------------
  `+ New Project`         Create project          Create persistent
                                                  project ID and
                                                  initialize workspace

  `Open Project`          Open project            Load project assets,
                                                  settings, scenes, and
                                                  history

  `Rename`                Rename project          Validate and persist
                                                  new title

  `Duplicate`             Duplicate project       Copy project structure
                                                  safely; define whether
                                                  media is referenced or
                                                  copied

  `Project Settings`      Configure project       Aspect ratio, defaults,
                                                  metadata, provider
                                                  preferences

  `Search Projects`       Find project            Search by title and
                                                  metadata

  `Collections`           Organize projects       Group projects

  `Delete Project`        Delete project          Confirmation, safe
                                                  deletion, retention
                                                  policy

  `Export Project`        Export package          Create validated
                                                  project
                                                  archive/manifest
  -----------------------------------------------------------------------

### 4.3 Project workspace layout

Recommended original UI:

-   Top bar: project name, save status, settings, help.
-   Main canvas: current generation, selected image/video, or scene
    preview.
-   Asset area: project media and reusable references.
-   Prompt composer: primary creation input.
-   Context panel: settings, selected asset details, or history.
-   Mobile layout: collapsible panels and compact controls.

Do not claim these exact panel positions are Google's fixed UI without
live verification.

------------------------------------------------------------------------

## 5. Prompt composer and generation controls

### 5.1 Standard prompt workflow

**DOCUMENTED**

The official create-video guide describes this workflow:

1.  Open or create a project.
2.  Enter a detailed prompt describing subject, action, environment,
    lighting, and style.
3.  Select a model.
4.  Choose Video when generating video.
5.  Optionally add ingredients or frames.
6.  Set aspect ratio, number of outputs, model, and generation length.
7.  Submit generation.

The Help Center's interface currently uses a generation action labelled
**Generate Image** in some flows, including video workflows. Do not
assume the button label is always `Generate Video`; verify current UI
and use a clear Khmer AI Studio label such as `Generate`.

### 5.2 Prompt composer control map

  -----------------------------------------------------------------------
  Control                 Purpose                 Khmer AI Studio
                                                  requirement
  ----------------------- ----------------------- -----------------------
  Prompt text area        Describe desired result Multiline prompt editor
                                                  with Khmer and English
                                                  support

  Add media               Add references          Open project assets or
                                                  upload

  Upload media            Import source files     Validate type, size,
                                                  duration, and ownership

  `@` asset reference     Refer to named assets   Autocomplete and
                                                  resolve stored IDs

  Agent toggle            Use project-aware Agent Separate agent mode and
                                                  standard mode

  Image / Video mode      Select output type      Show only compatible
                                                  settings

  Model selector          Choose generation model Capability-aware
                                                  selector

  Aspect ratio            Set orientation         Only supported ratios

  Output count            Number of candidates    Respect provider limits

  Duration                Clip length             Show model-specific
                                                  allowed values

  Resolution              Output quality          Show provider-supported
                                                  options

  Generate                Submit job              Validate, confirm cost
                                                  if applicable, queue
                                                  job

  Cancel                  Stop/cancel job         Only if provider/job
                                                  system supports
                                                  cancellation

  Retry                   Repeat failed           Reuse or edit request
                          generation              safely
  -----------------------------------------------------------------------

### 5.3 Prompt composition rules

Prompts should support structured guidance:

-   Subject and identity
-   Action and movement
-   Environment
-   Lighting
-   Camera and lens language
-   Visual style
-   Composition
-   Temporal progression
-   Audio direction, if supported
-   Explicit use of reference images/assets

Prompt enhancement is a **PROPOSED** Khmer AI Studio feature unless
confirmed in the relevant current Flow UI.

------------------------------------------------------------------------

## 6. Agent / Plan capability

**DOCUMENTED**

Google Flow describes a project-aware Agent that can help explore and
iterate on ideas. The official create guide documents enabling Agent in
the prompt box, describing a scene, optionally adding ingredients, and
asking for multiple variations.

### 6.1 Required Khmer AI Studio Agent capabilities

  -----------------------------------------------------------------------
  Proposed control                    Function
  ----------------------------------- -----------------------------------
  `Agent` toggle                      Switch between direct generation
                                      and assisted workflow

  `Ask Agent`                         Ask about the current project

  `Generate Variations`               Request alternative outputs

  `Improve Prompt`                    Rewrite prompt while preserving
                                      intent

  `Plan Scenes`                       Suggest scene sequence

  `Review Continuity`                 Check character, location, and prop
                                      consistency

  `Apply Changes`                     Require user confirmation before
                                      applying changes

  `Agent History`                     View previous instructions and
                                      outcomes
  -----------------------------------------------------------------------

### 6.2 Agent safety and project integrity

-   Agent must use only assets and project context available to the
    user.
-   Agent must not silently delete or overwrite media.
-   Destructive actions require confirmation.
-   Show which assets and prompts the Agent intends to change.
-   Store Agent instructions and resulting versions in history.
-   Clearly label suggestions versus executed operations.

------------------------------------------------------------------------

## 7. References, Ingredients, and Characters

### 7.1 Ingredients / visual references

**DOCUMENTED**

Flow supports adding visual references, including uploaded media and
assets from the current project. Users can refer to project assets by
typing `@` followed by the asset name. Ingredients can guide consistent
use of characters, objects, and environments across clips.

Official guidance recommends clean, clear reference images and avoiding
contradictory text instructions.

### 7.2 Required reference manager controls

  Control               Action
  --------------------- ---------------------------------------
  `Add Image`           Select an existing image or upload
  `Upload Media`        Import a supported reference
  `Add Ingredient`      Attach selected reference to prompt
  `Remove Reference`    Detach reference from current request
  `Preview Reference`   Inspect selected item
  `@AssetName`          Resolve named project asset
  `Save as Asset`       Store generated result for reuse

### 7.3 Characters

**DOCUMENTED at product level; exact UI and model support must be
verified**

Flow advertises Characters and supports character references in prompts.
Official guidance describes typing `@` followed by a character name and
describing how the character should be used as a reference.

### 7.4 Character Studio implementation

Required controls:

-   `Create Character`
-   `Upload Reference`
-   `Generate Portrait`
-   `Generate Variations`
-   `Front View`
-   `Side View`
-   `Back View`
-   `Full Body`
-   `Expressions`
-   `Costume Reference`
-   `Save Character`
-   `Edit Character`
-   `Delete Character`

Each character record should contain:

-   Stable Character ID
-   Display name and aliases
-   Description
-   Face and hair description
-   Approximate age range
-   Costume and accessories
-   Voice reference, if available
-   Reference images
-   Project association
-   Continuity notes
-   Generation history

Do not promise perfect identity consistency. Reuse reference assets and
compatible models, then provide review and correction workflows.

### 7.5 Avatars and personal likeness

Flow advertises Avatars in its product feature overview. Availability,
onboarding, consent, and region restrictions must be verified. Khmer AI
Studio must implement consent and ownership checks before processing a
real person's likeness or voice.

------------------------------------------------------------------------

## 8. Frames to Video

**DOCUMENTED / MODEL-DEPENDENT**

Flow supports adding a start frame and, where supported, an end frame.
The prompt describes the action or transition between them.

### 8.1 UI controls

-   `Frames` mode
-   `Add Start Frame`
-   `Add End Frame`
-   `Replace Frame`
-   `Remove Frame`
-   `Preview Frame`
-   Prompt input
-   Model and video settings
-   `Generate`

### 8.2 Expected workflow

``` text
Select Video
  -> Select Frames mode
  -> Add Start Frame
  -> Optionally Add End Frame
  -> Describe movement / transition
  -> Choose compatible model and settings
  -> Generate
  -> Review result
  -> Save to project
```

### 8.3 Implementation requirements

-   Validate that selected model supports first-frame and/or
    first-and-last-frame input.
-   Validate image formats and dimensions.
-   Preserve frame asset IDs.
-   Display the role of each frame clearly.
-   Do not expose End Frame when unsupported.
-   Provide a fallback to Image-to-Video when only a first frame is
    supported.

------------------------------------------------------------------------

## 9. Video generation modes and settings

### 9.1 Documented creation inputs

Google's official help describes video creation from: - Text prompts -
Ingredients / visual references - Frames - Other videos through
supported editing workflows

### 9.2 Mode selector

Proposed Khmer AI Studio modes:

1.  Text to Video
2.  Image to Video
3.  Frames to Video
4.  Ingredients to Video
5.  Video to Video
6.  Extend Video

The mode selector must dynamically filter available models and settings.

### 9.3 Settings controls

  Setting                      Requirement
  ---------------------------- ----------------------------------
  Model                        Show model name and capabilities
  Aspect ratio / orientation   Show supported ratios
  Output count                 Respect provider limit
  Duration                     Show allowed durations
  Resolution                   Show available resolutions
  References                   Show compatible reference inputs
  Audio                        Show only if model supports it
  Generate                     Submit validated job

------------------------------------------------------------------------

## 10. Video editing and refinement

### 10.1 Natural-language video editing

**DOCUMENTED / MODEL-DEPENDENT / REGION-DEPENDENT**

Current Google Help describes editing uploaded or generated videos using
a compatible Gemini Omni model. The documented flow includes uploading
or selecting a video, trimming a segment, entering a prompt describing
the change, optionally adding ingredients, generating an edit, and
continuing with follow-up prompts in supported workflows.

The current Help Center documents limits such as upload duration/file
size and editable segment length. These values can change; read the live
official page before implementing hard limits.

### 10.2 Editing controls

  -----------------------------------------------------------------------
  Control                 Purpose                 Implementation
  ----------------------- ----------------------- -----------------------
  `Upload Video`          Import source           Validate size, format,
                                                  duration

  `Select Video`          Choose project asset    Resolve asset ID

  `Trim Segment`          Choose editable range   Timeline or start/end
                                                  controls

  `Edit Prompt`           Describe requested      Preserve source context
                          change                  

  `Add Ingredients`       Add references          Check model
                                                  compatibility

  `Generate Edit`         Submit edit             Create new version

  `Follow-up Prompt`      Refine result           Retain context only if
                                                  supported

  `Compare`               Compare versions        Side-by-side or toggle

  `Save Version`          Save result             Preserve original
  -----------------------------------------------------------------------

### 10.3 Original preservation

Editing must never silently overwrite the source video. Each edit
creates a new version linked to the original asset and records its
prompt and settings.

------------------------------------------------------------------------

## 11. Video Extension

**DOCUMENTED / MODEL-DEPENDENT / PLAN-DEPENDENT**

Flow documents an Extend workflow for compatible models and plans. The
user selects an existing clip, chooses Extend, selects an extension
duration, describes how the action should continue, optionally adds a
limited number of image references, and generates the continuation.

### 11.1 Controls

-   `Extend`
-   Extension duration selector
-   Continuation prompt
-   Add reference images
-   `Generate Extension`
-   Preview continuation
-   Save as new version

### 11.2 Continuity requirements

-   Keep character references consistent.
-   Keep location and lighting consistent.
-   Preserve action direction and screen geography.
-   Record the source clip and continuation prompt.
-   Validate the selected model supports extension.
-   Do not show other edit modes on extended outputs if the provider
    does not support them.

------------------------------------------------------------------------

## 12. Scenebuilder

**DOCUMENTED**

Google Flow Scenebuilder supports: - Adding clips to a sequence. -
Rearranging clip order. - Trimming the beginning and end of clips with
handles. - Previewing the full sequence. - Downloading a scene.

### 12.1 Documented workflow

``` text
Open project
  -> Select a clip
  -> More menu
  -> Add to Scene
  -> Open Scenebuilder
  -> Arrange clips
  -> Trim clip beginnings / endings
  -> Preview sequence
  -> Download scene
```

### 12.2 Required Khmer AI Studio controls

  Control               Function
  --------------------- --------------------------------------
  `Add to Scene`        Add selected clip to active sequence
  `Remove from Scene`   Remove clip from sequence only
  `Move Earlier`        Change clip order
  `Move Later`          Change clip order
  `Trim Start`          Set clip in-point
  `Trim End`            Set clip out-point
  `Preview Scene`       Play sequence
  `Save Scene`          Persist sequence
  `Download Scene`      Export rendered sequence

### 12.3 Proposed advanced timeline features

These are **PROPOSED enhancements**, not claims about exact Google Flow
controls:

-   Multi-track timeline
-   Audio tracks
-   Subtitle tracks
-   Transitions
-   Scene markers
-   Clip labels
-   Track locking
-   Drag-and-drop on supported UI
-   Undo / redo
-   Timeline zoom
-   Frame-accurate trim where technically feasible

Telegram Bot UI may not support a full desktop-style drag-and-drop
timeline. Implement the best Telegram-native clip ordering and trimming
workflow, or request explicit approval before adding a separate
web-based editor.

------------------------------------------------------------------------

## 13. History, versions, and saving

**DOCUMENTED**

Flow's video editing help describes a History panel containing previous
versions and prompts. It also describes saving a selected prior version
to the project and saving video frames as images for later use as
ingredients or frames.

### 13.1 Required controls

-   `History`
-   `View Prompt`
-   `Preview Version`
-   `Compare Versions`
-   `Save to Project`
-   `Save Frame`
-   `Use as Ingredient`
-   `Use as Start Frame`
-   `Use as End Frame`
-   `Restore / Create Copy`
-   `Delete Version` with confirmation

### 13.2 Required history record

-   Asset ID
-   Version ID
-   Parent version ID
-   Prompt
-   Provider
-   Model
-   Settings
-   Reference assets
-   Creation time
-   Job ID
-   Output file
-   Status

------------------------------------------------------------------------

## 14. Google Flow Tools and custom creative tools

**DOCUMENTED at product level; availability and tool creation may depend
on plan and rollout**

Google Flow advertises tools that can be created using natural language
and used or shared within Flow. Examples shown on the product page
include:

-   Type Overlays
-   Video Resizer
-   Image Editor
-   Storyboard Studio
-   Shader Effects
-   Mockup
-   Ribbit
-   Converge
-   Character X-ray
-   Other community or Google-created tools

The names and catalog can change.

### 14.1 Khmer AI Studio equivalent

Create a modular **Creative Tools Library**:

-   Text Overlay Tool
-   Video Resizer
-   Image Editor
-   Color / Shader Effects
-   Storyboard Assistant
-   Mockup Tool
-   Character Reference Builder
-   Thumbnail Maker
-   Prompt Presets
-   Reusable production templates

Each tool must have a defined input/output contract, compatibility list,
and test.

Do not build a custom tool marketplace until core generation and project
workflows are stable.

------------------------------------------------------------------------

## 15. Model capability matrix

Model support changes over time. The following is a snapshot from
official Flow help pages consulted on **2026-12-06**. It is a reference
for UI behavior, not a guarantee that the same features are exposed
through a public API.

  ---------------------------------------------------------------------------
  Capability              Gemini Omni Flash 1.2 (Flow Veo 3.1 Lite (Flow Help
                          Help snapshot)              snapshot)
  ----------------------- --------------------------- -----------------------
  Text to Video           Yes                         Yes

  Frames to Video         Yes                         First frame; first +
                                                      last frame

  Ingredients /           Yes                         Yes, documented 8s mode
  References to Video                                 

  Video-to-Video editing  Yes                         No

  Video Extension         Yes,                        No
                          subscription/availability   
                          conditions                  

  Duration                3--10s without              4s, 6s, 8s
                          subscription; up to 15s     
                          with eligible subscription, 
                          per help page               

  Aspect ratio            Both supported orientations Both supported
                                                      orientations

  Upscaling               Subscription-dependent; up  Not established by this
                          to 1080p or 4K for eligible table
                          Ultra users in cited help   
  ---------------------------------------------------------------------------

**Important:** These are Google Flow UI capabilities. Public API
capabilities, model IDs, locations, billing and request schemas must be
checked independently in official developer documentation.

### 15.1 Capability registry required in Khmer AI Studio

Every provider/model adapter must declare:

``` text
provider_id
model_id
display_name
text_to_image
image_edit
text_to_video
image_to_video
first_frame
last_frame
ingredients_to_video
video_to_video
video_extension
native_audio
voice_reference
supported_aspect_ratios
supported_durations
supported_resolutions
max_output_count
regional_availability
api_availability
billing_requirements
documentation_url
last_verified_at
```

The UI must read this registry. Do not hardcode one universal set of
controls for every model.

------------------------------------------------------------------------

## 16. UI inventory for Khmer AI Studio

The following is the recommended implementation inventory. These are
Khmer AI Studio labels and do not claim to be exact Google button
labels.

### 16.1 Main navigation

-   Projects
-   Create
-   Characters
-   Ingredients
-   Images
-   Videos
-   Storyboard
-   Scene Builder
-   Audio Studio
-   Asset Library
-   History
-   Export Studio
-   Settings

### 16.2 Creation panel

-   Prompt
-   Agent
-   Add Media
-   Upload
-   Select Character
-   Select Ingredient
-   Image / Video
-   Model
-   Aspect Ratio
-   Duration
-   Resolution
-   Output Count
-   Generate
-   Cancel
-   Retry

### 16.3 Asset actions

-   Preview
-   Open
-   Rename
-   Duplicate
-   Add to Scene
-   Use as Ingredient
-   Use as Start Frame
-   Use as End Frame
-   Save Frame
-   View History
-   Download
-   Delete

### 16.4 Video actions

-   Edit
-   Extend
-   Trim
-   Generate Variation
-   Continue
-   Compare
-   Save Version
-   Add to Scene
-   Download

Only show actions compatible with the selected asset and model.

------------------------------------------------------------------------

## 17. Story Writer integration

Story Writer and AI Visual Studio remain separate applications.

### 17.1 Story Writer responsibilities

-   Write story concepts and full scripts.
-   Develop characters and relationships.
-   Write scenes and Khmer dialogue.
-   Generate character reference descriptions.
-   Generate image prompts and video prompts.
-   Produce structured production packages.

### 17.2 AI Visual Studio responsibilities

-   Import production package.
-   Create and manage visual character references.
-   Generate environments and objects.
-   Generate scene images and video clips.
-   Edit and extend supported video clips.
-   Add audio and subtitles.
-   Assemble scenes.
-   Export the final movie.

### 17.3 Import controls

-   `Import from Story Writer`
-   `Preview Package`
-   `Validate Package`
-   `Match Characters`
-   `Match Locations`
-   `Review Scenes`
-   `Import Selected`
-   `Import All`

### 17.4 Suggested interchange package

Use versioned JSON internally, with fields such as:

``` json
{
  "schema_version": "1.0",
  "project": {},
  "visual_style": {},
  "characters": [],
  "locations": [],
  "objects": [],
  "scenes": [],
  "dialogue": [],
  "audio_notes": [],
  "continuity_notes": []
}
```

Validate all imported fields and never execute imported content as code.

------------------------------------------------------------------------

## 18. Technical implementation map

### 18.1 Existing module to inspect first

Known directory:

`modules/ai_visual_studio/`

Known files:

-   `__init__.py`
-   `database.py`
-   `director_studio.py`
-   `environment_object_studio.py`
-   `handlers.py`
-   `image_studio.py`
-   `production_pipeline.py`
-   `prompts.py`
-   `storyboard_studio.py`
-   `video_studio.py`
-   `providers/`

Also inspect: - `main.pynew_FINAL` - Existing navigation helpers -
Existing Story Writer implementation - Existing provider clients -
Existing database and asset paths - Existing tests and configuration

These filenames are historical context. Verify current contents and
status before changing anything.

### 18.2 Suggested component mapping

  -----------------------------------------------------------------------
  Product capability                  Existing / target module
  ----------------------------------- -----------------------------------
  Telegram navigation and callbacks   `handlers.py` + main registration

  Projects and persistence            `database.py`

  Prompt composer                     `prompts.py` and prompt UI handlers

  Character and reference management  Extend existing studio modules
                                      after inspection

  Image generation                    `image_studio.py`

  Video generation and editing        `video_studio.py`

  Scene and storyboard                `storyboard_studio.py`

  Director / Agent workflows          `director_studio.py`

  Environment and objects             `environment_object_studio.py`

  Pipeline and export                 `production_pipeline.py`

  Provider adapters                   `providers/`
  -----------------------------------------------------------------------

Do not force this mapping if the current code has a better established
architecture.

### 18.3 Provider architecture

Use adapters for providers such as Google Veo, Gemini, OpenAI image
generation, and KiriTTS where official APIs and user credentials permit.

Each adapter must support only documented operations and expose its
capability metadata.

Never invent: - API endpoints - Model IDs - Request fields - Region
support - Output duration - Billing access - Authentication behavior

### 18.4 Long-running jobs

Generation jobs must not block the Telegram event loop.

Track: - Pending - Submitted - Processing - Completed - Failed -
Cancelled

Persist provider job IDs, timestamps, prompts, model settings, errors
and output asset references.

### 18.5 Media processing

Use FFmpeg for supported local operations such as: - Concatenation -
Trimming - Audio mixing - Subtitle rendering - Format conversion -
Export validation

Check codec compatibility and verify output files are playable.

------------------------------------------------------------------------

## 19. Telegram UI and navigation rules

The project remains a Telegram Bot.

-   Preserve existing menus and callback conventions.
-   Back returns to the immediate parent screen.
-   Home returns to Main Menu.
-   Menu opens the appropriate navigation menu.
-   Do not clear unrelated project state.
-   Do not let broad callback routers capture feature-specific
    callbacks.
-   Every visible button must have a real action.
-   Show progress for long-running operations.
-   Show friendly Khmer error messages.
-   Never show stack traces, secret values, or raw provider credentials
    to users.

For controls that Telegram cannot support well, document the limitation
and implement a suitable Telegram-native alternative. Do not silently
replace Telegram with a Web App.

------------------------------------------------------------------------

## 20. Development gap-analysis template

Before implementation, fill this table from the actual source code.

  ---------------------------------------------------------------------------------------------
  Feature          Google Flow reference        Existing    Evidence /  Gap         Priority
                                                Khmer AI    file                    
                                                Studio                              
                                                status                              
  ---------------- ---------------------------- ----------- ----------- ----------- -----------
  Project          Documented                   Not yet                             P0
  Workspace                                     audited                             

  Prompt Composer  Documented                   Not yet                             P0
                                                audited                             

  Model Selector   Documented                   Not yet                             P0
                                                audited                             

  Ingredients      Documented                   Not yet                             P0
                                                audited                             

  Characters       Documented                   Not yet                             P0
                                                audited                             

  Frames to Video  Documented/model-dependent   Not yet                             P0
                                                audited                             

  Text to Video    Documented                   Not yet                             P0
                                                audited                             

  Image to Video   Documented                   Not yet                             P0
                                                audited                             

  Video-to-Video   Model-dependent              Not yet                             P1
                                                audited                             

  Video Extension  Model-dependent              Not yet                             P1
                                                audited                             

  History /        Documented                   Not yet                             P1
  Versions                                      audited                             

  Scenebuilder     Documented                   Not yet                             P0
                                                audited                             

  Agent            Documented                   Not yet                             P1
                                                audited                             

  Creative Tools   Documented at product level  Not yet                             P2
                                                audited                             

  Audio / Voice    Model/provider-dependent     Not yet                             P1
                                                audited                             

  Export           Documented scene download    Not yet                             P0
                                                audited                             
  ---------------------------------------------------------------------------------------------

Priority: - P0 = required for core product workflow - P1 = important
refinement capability - P2 = advanced or extensible capability

Do not mark "Complete" based only on a menu or button existing. Require
working end-to-end evidence.

------------------------------------------------------------------------

## 21. Test and acceptance checklist

### Project and assets

-   [ ] Create, open, rename and delete projects safely.
-   [ ] Persist project data across bot restarts.
-   [ ] Upload and validate supported media.
-   [ ] Search and reuse assets.
-   [ ] Resolve `@AssetName` references to stored asset IDs.

### Prompt and generation

-   [ ] Prompt input supports Khmer and English.
-   [ ] Model selector reflects current capabilities.
-   [ ] Unsupported settings are hidden or disabled with explanation.
-   [ ] Generation jobs are persisted and tracked.
-   [ ] Provider failures produce friendly errors.
-   [ ] Results are saved and verified.

### Characters and references

-   [ ] Character records persist.
-   [ ] Reference images can be reused.
-   [ ] Scene generation links to correct character references.
-   [ ] Consistency is reviewed rather than falsely guaranteed.

### Video editing

-   [ ] Video upload validation works.
-   [ ] Editing creates a new version.
-   [ ] Extension only appears for compatible models.
-   [ ] Original source remains intact.
-   [ ] History records prompts and outputs.

### Scenebuilder and export

-   [ ] Add, remove and reorder clips.
-   [ ] Trim start and end.
-   [ ] Preview sequence.
-   [ ] Add audio/subtitles where implemented.
-   [ ] Export file exists and is playable.

### Telegram

-   [ ] Every button has a working callback.
-   [ ] Back returns to the correct parent.
-   [ ] Home returns to Main Menu.
-   [ ] No callback collision.
-   [ ] No duplicate handler registration.
-   [ ] Existing bot features pass regression tests.

### Testing labels

Always report separately: - Syntax tests - Unit tests - Integration
tests - Mock provider tests - Live API tests - Telegram UI tests -
Regression tests

A passing mock test is not evidence of live API success.

------------------------------------------------------------------------

## 22. Required developer workflow

For each major implementation:

1.  Inspect all relevant code and current repository state.
2.  Read current official Google Flow and provider documentation.
3.  Build a complete gap analysis.
4.  Prepare one consolidated implementation plan.
5.  Back up production files and preserve data.
6.  Implement related changes together.
7.  Run syntax, import, database, callback, provider-mock and regression
    tests.
8.  Run live API tests only when credentials, billing and access are
    verified.
9.  Verify the user-facing Telegram workflow.
10. Report exact files changed, backup paths, test results, limitations
    and next step.

Do not ask the owner to repeat diagnostics that are already available
and still current.

------------------------------------------------------------------------

## 23. Credit-system policy

Do not integrate or audit credit deductions during the current
feature-completion phase.

After the required feature set is implemented and tested, integrate
applicable credits across the system in one coordinated batch.

Do not interrupt current feature development with partial credit wiring.

------------------------------------------------------------------------

## 24. Official references

The following official Google pages were consulted for this document.
Re-check them because Flow features, UI, plans, model availability, and
regional support change over time.

1.  Google Flow product page\
    https://labs.google/fx/tools/flow

2.  Create videos in Google Flow\
    https://support.google.com/flow/answer/16353334

3.  Learn about Google Flow models and supported features\
    https://support.google.com/flow/answer/16352836

4.  Edit videos and build scenes in Google Flow\
    https://support.google.com/labs/answer/16935718

5.  Google Flow Help Center\
    https://support.google.com/flow/

### Source interpretation

-   Product pages describe advertised product capabilities.
-   Help Center pages describe user workflows and limitations.
-   Neither page automatically proves that an equivalent public API
    exists.
-   API integration must be based on official developer documentation
    for the selected provider/model.

------------------------------------------------------------------------

## 25. Final directive

The target is a professional AI filmmaking platform inside Khmer AI
Studio.

It should feel familiar to users of Google Flow because it supports
comparable project organization, prompt composition, reference-driven
generation, characters, frames, video creation, refinement, history,
scene assembly and export.

It must have a more modern original Khmer AI Studio interface.

It must remain: - Telegram-first - Modular - Provider-aware -
Capability-driven - Persistent - Secure - Testable - Backward-compatible
with existing working features

**Do not begin major code changes until the existing implementation has
been inspected and this feature map has been compared against it.**

**END OF GOOGLE_FLOW_FEATURE_MAP.md**
