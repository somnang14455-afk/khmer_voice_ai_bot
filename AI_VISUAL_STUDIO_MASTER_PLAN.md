# AI_VISUAL_STUDIO_MASTER_PLAN.md

## Khmer AI Studio --- AI Visual Studio Master Product & Engineering Plan

**Document version:** 1.0\
**Prepared:** 2026-12-06\
**Target repository:** `khmer_voice_ai_bot`\
**Target application:** Khmer AI Studio --- AI Visual Studio\
**Related reference:** `GOOGLE_FLOW_FEATURE_MAP.md`\
**Status:** Master product, architecture, integration, and
implementation plan\
**Audience:** Product owner, ChatGPT, AI coding agents, software
architects, UI/UX designers, and developers

------------------------------------------------------------------------

## 1. Executive Summary

AI Visual Studio is the dedicated visual creation and filmmaking
application inside Khmer AI Studio. Its central purpose is to turn
prompts, reference assets, characters, images, and scene instructions
into visual media---especially images and video clips---and then help
users organize, refine, assemble, and export those assets.

The product should follow the useful creative workflow patterns
documented in `GOOGLE_FLOW_FEATURE_MAP.md`, using Google Flow as a
functional reference. It must have its own original Khmer AI Studio
identity, interface, terminology, and implementation. It must not copy
Google's proprietary code, branding, private assets, or assume that
every Flow UI feature is available through a public API.

**The product boundary is strict:**

-   **Story Writer writes stories.** It develops concepts, plots,
    characters, dialogue, chapters, screenplays, scene descriptions, and
    production prompts. It manages and edits written story content. It
    does not generate images or videos as its core responsibility.
-   **AI Visual Studio creates visual media.** It imports prompts and
    production packages from Story Writer, manages visual references and
    character assets, generates images and videos through supported
    providers, refines supported media, assembles scenes, and exports
    visual results. It is not a second story-writing application.

The two applications may exchange structured data and selected assets,
but their core responsibilities remain separate.

The first engineering priority is **not to rewrite the existing
application**. The current `modules/ai_visual_studio/` implementation
must be inspected and tested as a whole. The team must map what already
works, identify gaps against this plan, and then prepare one
consolidated implementation package that preserves working features.

------------------------------------------------------------------------

## 2. Product Vision and Goals

### 2.1 Vision

Build a modern, capable, mobile-first AI filmmaking studio inside the
existing Khmer AI Studio Telegram bot. A user should be able to bring a
production prompt or story package, create consistent visual assets,
generate shots, refine supported clips, organize a sequence, and export
the result through a coherent workflow.

### 2.2 Primary goals

1.  Provide a reliable project-based workspace for image and video
    creation.
2.  Support text-to-image and image editing when a configured provider
    supports them.
3.  Support text-to-video, image-to-video, and frame-guided video when a
    configured provider supports them.
4.  Create reusable character, location, environment, and object
    references.
5.  Help preserve character and visual continuity across scenes through
    reference assets and explicit continuity notes.
6.  Provide scene, shot, storyboard, and clip organization.
7.  Support video refinement, extension, and variation only when the
    selected provider/model exposes the required capability.
8.  Keep prompts, settings, references, jobs, outputs, and versions
    traceable.
9.  Integrate with Story Writer through a documented, versioned
    production-package contract.
10. Provide a Telegram-native interface that works well on Android and
    does not unexpectedly replace the existing bot UI with a Web App.
11. Keep provider-specific behavior behind adapters and a capability
    registry.
12. Make every visible control perform a real, tested action.

### 2.3 Non-goals

AI Visual Studio is not intended to:

-   Replace or duplicate Story Writer's story editor.
-   Become a general-purpose chatbot unrelated to visual production.
-   Promise perfect character identity consistency from generative
    models.
-   Show unsupported controls for models that cannot perform the
    operation.
-   Pretend that a mock provider response is a real generated image or
    video.
-   Claim Google Flow UI parity through a public API without verifying
    API support.
-   Introduce a separate web editor or Web App without explicit
    approval.
-   Integrate credit deductions piecemeal while the feature set is still
    changing.

------------------------------------------------------------------------

## 3. Product Responsibility Boundary

This section is mandatory and takes precedence over ambiguous feature
requests.

### 3.1 Story Writer --- source of written production intent

Story Writer owns:

-   Story concepts and loglines.
-   Plot, structure, themes, and moral lessons.
-   Character biographies, relationships, and written descriptions.
-   Dialogue and narration scripts.
-   Chapters, scenes, screenplays, and story revisions.
-   Scene-by-scene visual descriptions.
-   Image prompts and video prompts derived from the story.
-   Production notes such as sound effects, voice-over instructions, and
    continuity notes.
-   Story project organization and versioning.

Story Writer may prepare a structured production package for AI Visual
Studio. It should not directly generate the final images or videos as
part of its core workflow.

### 3.2 AI Visual Studio --- visual production and filmmaking

AI Visual Studio owns:

-   Visual project workspace.
-   Visual character asset creation and reference management.
-   Environment, location, and object reference creation.
-   Image generation and supported image editing.
-   Video generation from prompts, images, frames, or references where
    supported.
-   Shot and scene asset generation.
-   Visual continuity review and reference reuse.
-   Supported video editing, extension, and variations.
-   Storyboard and scene sequence organization.
-   Clip ordering, trimming, preview, and export within Telegram's
    technical limits.
-   Media asset library, job tracking, and version history.
-   Provider/model selection based on real capability declarations.

AI Visual Studio may display imported story text and prompts for
context. It must not become the authoritative editor for the story
itself.

### 3.3 Data hand-off

The intended flow is:

``` text
Story Writer
  ├─ story and script
  ├─ character descriptions
  ├─ scene breakdown
  ├─ image prompts
  ├─ video prompts
  ├─ dialogue / voice-over scripts
  └─ continuity and sound notes
          |
          v
Versioned Production Package
          |
          v
AI Visual Studio
  ├─ validate and preview package
  ├─ match / create visual assets
  ├─ generate images
  ├─ generate video shots
  ├─ review and refine supported outputs
  ├─ assemble scenes
  └─ export media
```

The hand-off should preserve the originating Story Writer project and
scene identifiers so generated assets can be traced back to their
source.

------------------------------------------------------------------------

## 4. Core User Journey

### 4.1 Main workflow

1.  Open AI Visual Studio from the existing Khmer AI Studio menu.
2.  Create a new visual project or open an existing project.
3.  Start with a blank project or import a package from Story Writer.
4.  Review the imported story context, characters, locations, objects,
    scenes, and prompts.
5.  Validate the package and resolve missing or ambiguous references.
6.  Create or match visual character references.
7.  Create or match environment, location, and object references.
8.  Generate scene images or keyframes.
9.  Generate video clips from text, images, frames, or ingredients
    according to provider capability.
10. Review results and save selected outputs as project assets.
11. Refine, extend, or create variations only where supported.
12. Add selected clips to a scene sequence.
13. Arrange and trim clips using Telegram-compatible controls.
14. Preview the sequence where technically feasible.
15. Export selected assets or a rendered sequence.
16. Preserve project history, prompts, settings, and output
    relationships.

### 4.2 Two creation entry points

**A. Direct creation:** User opens AI Visual Studio and enters an image
or video prompt manually.

**B. Story-based production:** User imports a production package from
Story Writer and uses its scene prompts and references to produce
visuals.

Both entry points use the same project, asset, provider, job, and
history systems.

------------------------------------------------------------------------

## 5. Main Navigation and Screen Map

The following is a proposed Khmer AI Studio navigation structure, not a
claim that these are exact Google Flow labels.

### 5.1 Main menu

-   Projects
-   Create
-   Characters
-   References / Ingredients
-   Image Studio
-   Video Studio
-   Storyboard
-   Scene Builder
-   Asset Library
-   History / Jobs
-   Export Studio
-   Settings

### 5.2 Screen responsibilities

  -----------------------------------------------------------------------
  Screen                              Responsibility
  ----------------------------------- -----------------------------------
  Projects                            Create, open, rename, duplicate,
                                      search, archive/delete, and export
                                      project metadata

  Create                              Unified prompt composer and mode
                                      selection

  Characters                          Create and manage visual character
                                      references

  References / Ingredients            Manage reusable images and other
                                      supported references

  Image Studio                        Image generation and supported
                                      image editing

  Video Studio                        Video generation, supported
                                      editing, extension, and variations

  Storyboard                          Organize story scenes and visual
                                      shot plans without rewriting the
                                      story

  Scene Builder                       Arrange and trim generated clips
                                      into a sequence

  Asset Library                       Browse and reuse generated/uploaded
                                      project assets

  History / Jobs                      Track requests, progress, errors,
                                      prompts, and versions

  Export Studio                       Validate and export assets or scene
                                      sequences

  Settings                            Provider configuration status,
                                      defaults, and project preferences
  -----------------------------------------------------------------------

### 5.3 Telegram navigation rules

These rules are mandatory:

-   **Back** returns to the immediate parent screen or feature from
    which the user arrived.
-   **Home** returns to the existing Main Menu.
-   The existing bottom `☰ Menu` behavior must be preserved.
-   Existing working buttons, callback routes, and menu sections must
    not be removed as part of unrelated Visual Studio work.
-   Do not clear all user state when a feature only needs to return one
    level.
-   Keep the established two-column Khmer + emoji menu style where
    appropriate.
-   Provide progress messages for long-running operations.
-   Show friendly Khmer error messages; do not expose stack traces,
    secrets, internal URLs, or raw provider responses to ordinary users.
-   Register feature-specific handlers before broad callback routers and
    ensure callback patterns do not collide.
-   Do not add a Web App replacement for Telegram navigation without
    explicit user approval.

------------------------------------------------------------------------

## 6. Project Workspace and Project Management

Each visual project should have a persistent ID and own its assets,
scenes, prompts, jobs, settings, and history.

### 6.1 Project controls

-   New Project
-   Open Project
-   Rename
-   Duplicate
-   Search
-   Project Settings
-   Archive or Delete with confirmation
-   Export Project Manifest
-   View Project Activity

### 6.2 Project metadata

Recommended fields:

``` text
project_id
title
description
origin_type                 # blank | story_writer_import | other
source_story_project_id
schema_version
default_aspect_ratio
default_provider_id
default_model_id
created_at
updated_at
status
```

Use stable IDs and database constraints. Do not use a display title as
the identity key.

### 6.3 Project integrity

-   Deleting a project must not silently delete shared assets used
    elsewhere.
-   Duplicate behavior must explicitly define whether media is copied or
    referenced.
-   Project export should include a manifest and only include media when
    selected and supported.
-   Save status and job status must be distinguishable.
-   Database migrations must preserve existing records.

------------------------------------------------------------------------

## 7. Unified Creation Composer

The composer is the primary entry point for image and video generation.

### 7.1 Required inputs

-   Prompt text area supporting Khmer and English.
-   Add/upload media.
-   Select existing project assets.
-   Optional `@AssetName` reference resolution.
-   Image or Video mode.
-   Provider and model selector.
-   Aspect ratio.
-   Duration (video only, where supported).
-   Resolution (where supported).
-   Output count (within provider limits).
-   Reference/ingredient attachments.
-   Generate, cancel (only if supported), retry, and save actions.

### 7.2 Prompt structure

Support optional prompt guidance fields:

-   Subject and identity.
-   Action and movement.
-   Environment and time of day.
-   Lighting.
-   Camera framing and movement.
-   Lens / depth-of-field language.
-   Visual style and realism.
-   Composition and aspect ratio.
-   Temporal progression.
-   Audio direction, if supported.
-   Reference asset instructions.
-   Negative constraints, only where the selected provider accepts them.

The interface may provide a simple prompt field first and an expandable
advanced panel. Do not force users to complete every field.

### 7.3 Validation

Before creating a job:

1.  Ensure the prompt is not empty unless the selected operation
    legitimately uses media-only input.
2.  Check file type, dimensions, size, and duration.
3.  Check model compatibility with the selected inputs.
4.  Check required provider credentials and configuration.
5.  Check provider-specific limits.
6.  Explain unavailable options in Khmer.
7.  Estimate or confirm cost only when reliable pricing information is
    configured.
8.  Create a durable job record before or as the provider request is
    submitted.

------------------------------------------------------------------------

## 8. Character Studio and Visual Continuity

Character consistency is a key product requirement. The system should
improve consistency using reusable references and structured
descriptions, but must never promise perfect identity preservation.

### 8.1 Character asset workflow

1.  Create character record.
2.  Enter or import the written character description.
3.  Add reference image(s) or generate an initial portrait through a
    supported image provider.
4.  Review and select a canonical reference.
5.  Optionally create front, side, back, full-body, expression, and
    costume references.
6.  Save the approved references to the project.
7.  Attach the character to relevant scenes and generation prompts.
8.  Review outputs for continuity and replace references when needed.

### 8.2 Character record

``` text
character_id
project_id
source_story_character_id
display_name
aliases
visual_description
face_description
hair_description
costume_description
accessories
voice_reference_id          # optional; voice generation is not assumed here
continuity_notes
canonical_asset_id
created_at
updated_at
```

Do not infer sensitive personal traits from reference images. When using
a real person's likeness or voice, require appropriate user rights and
consent safeguards.

### 8.3 Continuity controls

-   Select Character.
-   Attach Character Reference.
-   View Reference.
-   Add Costume Reference.
-   Add Expression Reference.
-   Mark Canonical Reference.
-   Add Continuity Notes.
-   Review Scene Consistency.
-   Replace or detach reference.

A continuity review may flag mismatches for the user; it should not
claim automated verification is infallible.

------------------------------------------------------------------------

## 9. Locations, Environments, and Objects

The system should support reusable visual references for:

-   Locations and sets.
-   Indoor and outdoor environments.
-   Props and objects.
-   Vehicles and products where relevant.
-   Costume and accessory references.

Each asset should have a stable ID, display name, description, reference
media, project association, and continuity notes.

A scene may attach multiple reference assets. The provider adapter must
validate whether the selected model supports the number and type of
references supplied.

------------------------------------------------------------------------

## 10. Image Studio

### 10.1 Core capabilities

-   Text-to-image where supported.
-   Image variation where supported.
-   Image editing / inpainting / outpainting only when provider
    capability is available.
-   Reference-guided image generation where supported.
-   Aspect ratio and resolution controls within provider limits.
-   Multiple candidates within provider limits.
-   Save output as project asset.
-   Reuse output as character, location, object, start-frame, or
    ingredient reference.

### 10.2 Image workflow

``` text
Choose Image
  -> Enter prompt
  -> Add optional references
  -> Select compatible provider/model
  -> Validate inputs and settings
  -> Submit job
  -> Track progress/result
  -> Preview candidates
  -> Save selected image/version
  -> Reuse as reference or scene asset
```

Image generation must be routed through provider adapters. A mock result
must be explicitly labeled as a test/mock result and must never be
presented as a real generated image.

------------------------------------------------------------------------

## 11. Video Studio

### 11.1 Video creation modes

Show only modes supported by the selected provider/model:

1.  Text to Video.
2.  Image to Video.
3.  Frames to Video (start frame and optional end frame).
4.  Ingredients / References to Video.
5.  Video to Video or video editing.
6.  Video Extension.
7.  Variations / continuation, where supported.

### 11.2 Video settings

-   Provider and model.
-   Aspect ratio / orientation.
-   Duration.
-   Resolution.
-   Output count.
-   Start frame.
-   End frame.
-   Reference ingredients.
-   Audio generation, only if native audio is supported.
-   Job status and cancellation, only if supported.

### 11.3 Frames-to-video workflow

``` text
Choose Video
  -> Choose Frames mode
  -> Add start frame
  -> Add end frame if supported
  -> Describe transition and motion
  -> Select compatible model
  -> Validate
  -> Generate
  -> Review and save output
```

### 11.4 Video refinement and extension

-   Never overwrite the original clip.
-   Each edit or extension creates a new version linked to its source.
-   Record prompt, settings, model, provider, and reference assets.
-   Validate source duration and file limits using current provider
    documentation.
-   Hide unsupported actions rather than allowing a request that is
    known to fail.
-   Preserve a path back to the original asset.

------------------------------------------------------------------------

## 12. Storyboard, Scenes, and Shots

AI Visual Studio manages visual production structure. Story Writer
remains the authoritative source for written story content.

### 12.1 Visual storyboard responsibilities

-   Display imported scenes and scene order.
-   Display scene purpose and source scene ID.
-   Display assigned characters, locations, and objects.
-   Display image prompts and video prompts from Story Writer.
-   Allow visual-production status tracking.
-   Attach generated keyframes and clips to scenes.
-   Allow the user to add production-only notes without silently
    changing the original story.

### 12.2 Suggested scene fields

``` text
scene_id
project_id
source_story_scene_id
scene_number
scene_title
scene_summary_read_only
location_asset_ids
character_ids
object_asset_ids
image_prompt
video_prompt
dialogue_reference
audio_notes
continuity_notes
production_status
created_at
updated_at
```

If the user edits story dialogue or narrative content, route that edit
to Story Writer or clearly mark it as a local production note. Do not
silently overwrite Story Writer's source content.

### 12.3 Shot planning

A scene may contain one or more shots:

-   Shot number.
-   Shot type / framing.
-   Camera movement.
-   Duration target.
-   Characters and reference assets.
-   Image prompt.
-   Video prompt.
-   Source keyframe.
-   Generated clip.
-   Continuity notes.

Shot fields are production metadata; they do not replace the original
screenplay.

------------------------------------------------------------------------

## 13. Scene Builder and Timeline

### 13.1 Telegram-native baseline

The first implementation should support reliable Telegram-native
operations:

-   Add clip to scene.
-   Remove clip from scene without deleting the asset.
-   Move clip earlier/later.
-   Set trim start and end where media tooling supports it.
-   Save sequence.
-   Preview sequence where feasible.
-   Export sequence where feasible.

### 13.2 Advanced features (later / proposed)

-   Multi-track timeline.
-   Audio tracks.
-   Subtitle tracks.
-   Transitions.
-   Scene markers.
-   Track locking.
-   Undo/redo.
-   Timeline zoom.
-   Frame-accurate trimming.
-   Drag-and-drop editing.

Do not assume a full desktop-style timeline is practical inside Telegram
chat. A separate web-based editor requires explicit approval before
implementation.

### 13.3 Export integrity

-   Validate media files before assembly.
-   Preserve source clips.
-   Record clip order and trim values.
-   Use FFmpeg only when installed and compatible with the current
    environment.
-   Report missing codecs or tools in friendly language.
-   Do not claim an export succeeded until the output file exists and
    passes validation.

------------------------------------------------------------------------

## 14. Asset Library and Version History

### 14.1 Asset types

-   Generated images.
-   Uploaded images.
-   Generated videos.
-   Uploaded videos.
-   Character references.
-   Location/environment references.
-   Object/prop references.
-   Keyframes.
-   Scene sequences.
-   Exported files.
-   Production package imports.

### 14.2 Asset metadata

``` text
asset_id
project_id
asset_type
source_type                 # upload | generated | imported | derived
source_asset_id
source_story_id
source_scene_id
provider_id
model_id
file_path_or_storage_key
mime_type
file_size
width
height
duration_seconds
prompt
settings_json
status
created_at
```

### 14.3 Version history

Every generated or edited result should record:

-   Asset ID and version ID.
-   Parent/source version ID.
-   Prompt and settings.
-   Provider and model.
-   Reference assets.
-   Job ID.
-   Output path/storage key.
-   Creation time.
-   Status and error summary.

The user must be able to inspect previous versions and create a new copy
from an earlier version. Do not silently overwrite media.

------------------------------------------------------------------------

## 15. Provider Architecture and Capability Registry

### 15.1 Provider adapter boundary

All provider requests should go through a consistent adapter interface.
UI handlers must not contain provider-specific HTTP logic.

A provider adapter should define:

-   Credential/configuration validation.
-   Supported operations.
-   Input validation.
-   Request construction.
-   Submission and job polling.
-   Output retrieval.
-   Error normalization.
-   Cancellation support, if any.
-   Usage/cost metadata, if available.
-   Documentation and verification timestamp.

### 15.2 Capability registry

Each model must declare actual, verified capabilities, for example:

``` text
provider_id
model_id
display_name
api_available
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
max_reference_count
regional_availability
billing_requirements
documentation_url
last_verified_at
```

The UI must derive available controls from this registry. Unknown
capabilities should be treated as unavailable until verified.

### 15.3 Model and product distinction

Google Flow UI features do not automatically imply public API
availability. For every operation, separately verify:

1.  It exists in the Flow user interface.
2.  It is supported by the selected model.
3.  It is exposed through an official API or an approved integration.
4.  The user's project, region, billing, and credentials permit its use.

Do not hardcode a model snapshot as permanent truth. Re-check official
provider documentation before implementation and before making
availability claims.

### 15.4 Provider configuration

Keep API keys in `.env` or a secure secret store. Never commit
credentials, bot tokens, service-account private keys, or user secrets
to GitHub. Provide a configuration status screen that reports whether a
provider is configured without displaying secret values.

------------------------------------------------------------------------

## 16. Story Writer Production Package Contract

The interchange format must be versioned and validated. This is the main
integration boundary between the two applications.

### 16.1 Package requirements

The package may include:

-   Schema version.
-   Source Story Writer project ID.
-   Story title and language.
-   Visual style.
-   Character descriptions.
-   Location descriptions.
-   Object descriptions.
-   Scenes and shots.
-   Image prompts.
-   Video prompts.
-   Dialogue and narration references.
-   Sound-effect notes.
-   Music instructions, if any.
-   Continuity notes.
-   Optional source asset references.

### 16.2 Example JSON shape

``` json
{
  "schema_version": "1.0",
  "source": {
    "application": "story_writer",
    "project_id": "story-project-id"
  },
  "project": {
    "title": "Example Production",
    "language": "km",
    "visual_style": "live-action cinematic"
  },
  "characters": [
    {
      "character_id": "character-001",
      "name": "Character Name",
      "description": "Written character and visual description",
      "visual_reference_prompts": []
    }
  ],
  "locations": [],
  "objects": [],
  "scenes": [
    {
      "scene_id": "scene-001",
      "scene_number": 1,
      "title": "Scene title",
      "summary": "Read-only story context",
      "characters": ["character-001"],
      "location_id": null,
      "image_prompt": "Prompt for a scene image",
      "video_prompt": "Prompt for a video shot",
      "shots": [],
      "dialogue": [],
      "audio_notes": [],
      "continuity_notes": []
    }
  ]
}
```

This is a proposed contract shape, not a claim that the current Story
Writer already exports these exact fields. The implementation team must
inspect the actual Story Writer data model and map existing fields
before finalizing the schema.

### 16.3 Import workflow

1.  Receive package.
2.  Validate schema version and required fields.
3.  Preview title, style, characters, locations, objects, and scenes.
4.  Detect duplicate or unresolved IDs.
5.  Match imported characters and references to existing project assets.
6.  Let the user choose import all or selected scenes/assets.
7.  Create AI Visual Studio project records.
8.  Preserve source IDs and source package metadata.
9.  Report imported, skipped, and invalid items.
10. Never execute imported strings as code or shell commands.

### 16.4 Import safety

-   Treat package contents as untrusted data.
-   Validate file references and paths.
-   Reject path traversal and unsafe file types.
-   Enforce size and count limits.
-   Do not automatically fetch arbitrary URLs embedded in a package.
-   Require explicit user action before replacing existing assets.

------------------------------------------------------------------------

## 17. Data Model and Persistence

The exact schema must be reconciled with the existing database before
migrations are written.

Recommended logical entities:

  Entity                 Purpose
  ---------------------- -------------------------------------
  projects               Visual projects and metadata
  assets                 Uploaded and generated media
  asset_versions         Original and derived versions
  characters             Visual character records
  character_references   Character reference assets
  locations              Reusable environments and locations
  objects                Reusable props and objects
  scenes                 Project scene records
  shots                  Visual shot plan per scene
  scene_clips            Ordered clips and trim metadata
  prompts                Saved prompts and prompt versions
  generation_jobs        Provider job lifecycle
  provider_models        Capability registry
  imports                Story Writer package import records
  exports                Export manifests and output records

Implementation rules:

-   Inspect the current `database.py` and actual database before adding
    tables.
-   Prefer additive, reversible migrations.
-   Preserve existing rows and IDs.
-   Use foreign keys and indexes where appropriate.
-   Define deletion/cascade behavior explicitly.
-   Do not assume the proposed table names match existing tables.
-   Back up the production database before schema changes.

------------------------------------------------------------------------

## 18. Existing Codebase Audit --- Mandatory Before Coding

Known historical location:

`/storage/emulated/0/khmer_voice_ai_bot/modules/ai_visual_studio/`

Previously identified files include:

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

The main bot file has historically been:

`main.pynew_FINAL`

These paths and filenames are historical context. They must be verified
against the current repository before any edit.

### 18.1 Required audit scope

Inspect:

1.  Main bot startup and handler registration.
2.  Visual Studio callback patterns and text-input routing.
3.  Main menu integration and navigation helpers.
4.  Back, Home, and bottom Menu behavior.
5.  Every Visual Studio module and provider adapter.
6.  Existing database schema and migrations.
7.  File storage paths and cleanup behavior.
8.  Existing Story Writer module and its data model.
9.  Existing prompt templates and production-package-like structures.
10. `.env` variable names without printing secret values.
11. Existing tests, mock providers, and test fixtures.
12. Existing working features and known failures.

### 18.2 Audit deliverables

Before code changes, produce:

-   File inventory.
-   Current feature matrix: working / partial / missing / broken /
    unverified.
-   Callback and navigation map.
-   Database schema map.
-   Provider capability and configuration map.
-   Story Writer integration map.
-   Risks and dependency list.
-   Consolidated implementation plan with exact files to change.

### 18.3 No blind rewrite

Do not replace the existing Visual Studio with a new skeleton. Do not
remove existing working features to make the new architecture easier. Do
not rename modules or refactor unrelated parts unless required and
approved.

------------------------------------------------------------------------

## 19. Implementation Roadmap

Implementation should proceed in controlled phases after the audit.
These phases are planning boundaries, not permission to make unrelated
edits in separate repetitive rounds.

### Phase 0 --- Audit and baseline

-   Inspect the current code and repository.
-   Run existing syntax and tests.
-   Verify Telegram handler registration.
-   Verify navigation behavior.
-   Record existing working behavior.
-   Back up production files and database.

**Exit criteria:** Baseline and gap matrix are documented.

### Phase 1 --- Stabilize foundation

-   Resolve callback conflicts.
-   Confirm project CRUD.
-   Confirm database integrity.
-   Confirm asset storage and metadata.
-   Confirm navigation and input-state handling.
-   Normalize error handling and job status reporting.

**Exit criteria:** Existing project workflows work without regressions.

### Phase 2 --- Provider capability foundation

-   Audit current provider adapters.
-   Add/normalize capability declarations.
-   Validate credentials without exposing secrets.
-   Normalize provider errors and job states.
-   Add mock tests for all supported operations.
-   Verify live operations only where credentials, billing, region, and
    provider access are available.

**Exit criteria:** UI shows only operations supported by configured
providers.

### Phase 3 --- Story Writer package integration

-   Inspect the real Story Writer model and output.
-   Finalize a versioned package contract.
-   Implement export/import validation.
-   Preserve source project, character, and scene IDs.
-   Add preview and selective import.
-   Test malformed, partial, and duplicate packages.

**Exit criteria:** A real Story Writer package can be imported without
altering the source story.

### Phase 4 --- Visual assets and continuity

-   Complete character reference workflow.
-   Complete location/environment/object references.
-   Attach references to scenes and prompts.
-   Add continuity notes and review workflow.
-   Verify asset reuse across scenes.

**Exit criteria:** Users can reuse saved visual references across
multiple generations.

### Phase 5 --- Image and video creation

-   Complete image creation workflows supported by configured providers.
-   Complete text/image/frame/reference-to-video workflows supported by
    configured providers.
-   Add job tracking, progress, retry, and output saving.
-   Preserve prompts, settings, and provider metadata.

**Exit criteria:** Supported generation jobs produce validated,
retrievable assets.

### Phase 6 --- Refinement and scene assembly

-   Implement supported edit/extend/variation operations.
-   Preserve original media and versions.
-   Add clip ordering and trimming.
-   Preview and export sequences where technically supported.
-   Verify FFmpeg availability and error handling.

**Exit criteria:** Users can assemble and export a validated sequence
without losing source clips.

### Phase 7 --- Final quality and release

-   Full regression testing.
-   Android/Termux operational testing.
-   Telegram navigation testing.
-   Provider mock and live tests as available.
-   Storage and failure-recovery tests.
-   User acceptance test.
-   Update documentation and release notes.

**Exit criteria:** All release-critical acceptance criteria pass or are
explicitly documented as unavailable.

------------------------------------------------------------------------

## 20. Testing and Acceptance Criteria

A feature is not complete because a menu button appears. It is complete
only when the action, validation, state changes, persistence, feedback,
and failure handling work.

### 20.1 Navigation tests

-   Open AI Visual Studio from the existing main menu.
-   Open every submenu.
-   Back returns to the immediate parent.
-   Home returns to the Main Menu.
-   Bottom `☰ Menu` works.
-   Existing unrelated menus still work.
-   No callback pattern steals Visual Studio callbacks.
-   Text input is consumed only by the active Visual Studio state.

### 20.2 Project and database tests

-   Create, open, rename, duplicate, and delete project.
-   Verify confirmation before destructive actions.
-   Verify foreign keys and cascade behavior.
-   Verify existing database records remain intact after migration.
-   Verify duplicate project asset behavior.
-   Verify project export manifest integrity.

### 20.3 Prompt and provider tests

-   Khmer and English prompt handling.
-   Empty prompt validation.
-   Unsupported input rejection.
-   Model capability filtering.
-   Missing credential handling.
-   Provider timeout and rate-limit handling.
-   Retry without duplicate unintended jobs.
-   Mock responses clearly labeled as mock.
-   Live generation confirmed only with a real provider result.

### 20.4 Asset and continuity tests

-   Upload and validate image/video.
-   Save and reuse character references.
-   Attach references to multiple scenes.
-   Preserve canonical reference IDs.
-   Reject missing or deleted asset references gracefully.
-   Ensure deleting a scene does not accidentally delete shared
    references.

### 20.5 Story Writer import tests

-   Valid package import.
-   Unsupported schema version.
-   Missing required fields.
-   Khmer Unicode content.
-   Duplicate source IDs.
-   Partial scene selection.
-   Existing character matching.
-   Invalid file references.
-   Unsafe path and arbitrary URL rejection.
-   Verify Story Writer source remains unchanged.

### 20.6 Video and export tests

-   Unsupported mode hidden or rejected before submission.
-   Start/end frame validation.
-   Duration and size limits.
-   Source clip preserved after edit/extend.
-   Clip order persistence.
-   Trim values validated.
-   FFmpeg missing or failed.
-   Output file existence, media probe, and nonzero size.
-   Export manifest consistency.

### 20.7 Release checklist

-   [ ] Existing features preserved.
-   [ ] No syntax or import errors.
-   [ ] Database backup created before migrations.
-   [ ] Navigation tests pass.
-   [ ] Callback collision checks pass.
-   [ ] Provider mock tests pass.
-   [ ] Live provider results accurately distinguished from mocks.
-   [ ] Story Writer import contract tested.
-   [ ] Media outputs validated.
-   [ ] Friendly Khmer errors verified.
-   [ ] No secrets committed to GitHub.
-   [ ] Documentation updated.

------------------------------------------------------------------------

## 21. Security, Privacy, and Reliability

-   Keep API keys, bot tokens, service-account files, and passwords out
    of source control.
-   Use environment variables or secure secret storage.
-   Never log full secrets or authorization headers.
-   Treat uploaded files and imported packages as untrusted.
-   Validate file extensions, MIME types, sizes, durations, and paths.
-   Prevent path traversal.
-   Avoid arbitrary URL fetching from imported data.
-   Use explicit confirmation for destructive actions.
-   Preserve originals and maintain version history.
-   Provide clear job states: queued, submitting, processing, succeeded,
    failed, cancelled, or unknown as appropriate.
-   Do not report success until output retrieval and validation are
    complete.
-   Clean up temporary files safely without deleting project assets.
-   Make retries idempotent where possible.

------------------------------------------------------------------------

## 22. Credits and Usage Accounting

Credit integration is intentionally deferred until the Visual Studio
feature set and provider workflows are complete.

When the time comes, perform one coordinated audit and integration
across all applicable features rather than adding credit checks
repeatedly during development.

At that stage:

-   Inspect the existing credit modules and usage-control rules.
-   Define which operations consume credits.
-   Define provider cost mapping and rounding rules.
-   Prevent duplicate charges on retries.
-   Record job ID, user ID, operation, provider, model, usage, and
    credit transaction.
-   Refund or reconcile failed jobs according to an explicit policy.
-   Test concurrent requests and duplicate callbacks.
-   Preserve existing credit balances and transaction history.

Do not invent a credit price before provider costs and business rules
are confirmed.

------------------------------------------------------------------------

## 23. User Experience and Localization

-   Khmer is the primary user-facing language, with English
    model/provider names where useful.
-   Prompts must support Khmer and English.
-   Explain technical limitations in friendly Khmer.
-   Show model capability and unavailable-operation reasons clearly.
-   Use progress messages for long operations.
-   Keep controls concise and avoid overwhelming mobile screens.
-   Offer advanced settings progressively rather than displaying every
    setting at once.
-   Make destructive actions explicit and reversible where possible.
-   Keep error messages actionable and avoid exposing implementation
    details.

------------------------------------------------------------------------

## 24. Definition of Done

AI Visual Studio is ready for a release milestone only when:

1.  Its responsibilities are clearly separate from Story Writer.
2.  It imports a validated production package from Story Writer.
3.  Project and asset records persist correctly.
4.  Character and reference assets can be reused across scenes.
5.  The creation UI filters controls by verified provider/model
    capabilities.
6.  Supported image/video jobs can be submitted and their results
    validated.
7.  Prompts, settings, jobs, and versions are traceable.
8.  Original media is preserved during refinement.
9.  Scene/clip organization and supported export workflows work.
10. Telegram navigation and existing bot features pass regression tests.
11. Secrets are excluded from GitHub.
12. Documentation accurately distinguishes implemented, mocked,
    unavailable, and unverified capabilities.

A feature that is planned but not implemented must be labeled
**PLANNED**. A provider path tested only with mocks must be labeled
**MOCK-TESTED**. A live provider operation must be labeled
**LIVE-TESTED** only after a real request and output have been verified.

------------------------------------------------------------------------

## 25. AI Coding Agent Instructions

Any AI agent or developer working in this repository must follow these
rules:

1.  Read this master plan and `GOOGLE_FLOW_FEATURE_MAP.md` before
    modifying AI Visual Studio.
2.  Inspect the current repository and relevant source files; do not
    assume historical file paths or structures are unchanged.
3.  Inspect Story Writer separately before designing the integration
    contract.
4.  Produce an audit and gap matrix before implementation.
5.  Preserve all existing working features, callbacks, menus, and
    navigation.
6.  Back up production source files and the database before edits or
    migrations.
7.  Prefer one consolidated implementation package after the audit
    rather than repeated small, overlapping patches.
8.  Do not perform unrelated refactors.
9.  Do not invent provider capabilities, API endpoints, model IDs,
    pricing, or successful test results.
10. Keep provider logic in adapters and use a capability registry.
11. Do not make Story Writer responsible for image/video generation.
12. Do not make AI Visual Studio responsible for authoring the canonical
    story.
13. Do not integrate credits until the feature set is complete and the
    coordinated credit phase is approved.
14. Run syntax, import, database, mock-provider, navigation, and
    regression tests after changes.
15. Report exactly which files changed, what was tested, what passed,
    what failed, and what remains unverified.
16. If a requested operation cannot be completed in the current
    environment, state the limitation and provide the exact next
    action---do not claim completion.

------------------------------------------------------------------------

## 26. Relationship to the Google Flow Feature Map

`GOOGLE_FLOW_FEATURE_MAP.md` is the detailed functional reference for
Google Flow workflows, controls, model capability considerations, and
feature-by-feature comparisons.

This master plan defines the Khmer AI Studio product boundary,
architecture, Story Writer integration, implementation priorities, data
responsibilities, testing, and development rules.

Use both documents together:

-   Use the **Feature Map** to understand the reference workflows and
    feature inventory.
-   Use the **Master Plan** to decide what Khmer AI Studio should build,
    how components relate, and how to implement safely.
-   Where a Flow feature is UI-only, model-dependent,
    subscription/region-dependent, or not exposed through an API, label
    it accordingly and do not promise unsupported behavior.
-   Where the current code already provides a working implementation,
    preserve and extend it rather than replacing it.

------------------------------------------------------------------------

## 27. Final Product Principle

**Story Writer creates the story and production prompts. AI Visual
Studio turns those prompts into visual assets and video production.**

The objective is a cohesive filmmaking workflow across two separate
applications---not one application with duplicated responsibilities.

Build on the existing Khmer AI Studio codebase, verify every capability,
preserve working functionality, and release only what has been tested.
