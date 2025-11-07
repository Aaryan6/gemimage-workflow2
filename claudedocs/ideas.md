# Banana Flow - Project Ideas & Vision

## Project Vision

**Banana Flow** is a simplified visual workflow builder for AI-powered image generation and manipulation. Inspired by ComfyUI's workflow approach but focused on **simplicity and accessibility**, it uses **Nanobana** (Google's Gemini AI) under the hood to make advanced image generation accessible to everyone.

### Core Philosophy
- **Simplicity First**: ComfyUI's power with a fraction of the complexity
- **Visual Workflows**: Node-based interface for building image generation pipelines
- **AI-Powered**: Leverage cutting-edge Gemini models for image generation
- **Mobile-Friendly**: Works seamlessly on any device
- **Extensible**: Custom nodes and workflow sharing

---

## 🚀 The Breakthrough: Parameterized Workflow Templates

**The Problem with Current Tools:**
- ComfyUI: Powerful but static workflows - can't parameterize
- Midjourney/DALL-E: One-off generations, hard to maintain consistency
- Existing tools: No way to maintain character state across scenes

**Our Solution:**
Build workflows as **templates with parameters**, instantiate them as **elements** with state, then compose scenes using those elements with **parameter overrides**.

**Example:**
```
Template: "Character Workflow"
└─ Parameters: age, outfit, expression

Element: "Character 1: Alex"
└─ Base: age=12, outfit="tunic"

Scene 1: Alex(age=12, outfit="red cape")
Scene 2: Alex(age=15, outfit="blue armor")
Scene 3: Alex(age=25, outfit="royal robes")

→ Same character, controlled variations, perfect consistency
```

**This enables:**
- ✅ Character consistency across unlimited scenes
- ✅ Controlled state changes (aging, outfit changes, expression)
- ✅ Reusable workflows (build once, use forever)
- ✅ Story building with timeline progression
- ✅ Community templates and element libraries
- ✅ No re-prompting, just parameter tweaking

**This is what makes Banana Flow unique and revolutionary.**

---

## Main Ideas

### 1. Workflow-Based Image Generation ✅ *Implemented*
Build visual pipelines by connecting nodes together. Each node performs a specific task, and data flows through the connections.

**Current Implementation:**
- Drag-and-drop canvas powered by React Flow
- Connect nodes to create processing chains
- Real-time execution with visual feedback
- Mobile-optimized touch controls

### 2. Generic Image Generation ✅ *Implemented*
Create images from text prompts with optional reference images.

**Current Implementation:**
- Generate Image node with text prompt input
- Support for multiple reference images
- Automatic result node creation
- Download generated images

### 3. Context Building 🚧 *Partial*
Build rich context for image generation by accumulating inputs, references, and style guides across the workflow.

**MVP Needs:**
- Style reference library (save and reuse styles)
- Context accumulator node (combines multiple prompts/images)
- Workflow-level context storage

### 4. Image Blend ✅ *Implemented (via Edit Node)*
Combine multiple elements or images into a single cohesive output.

**Current Implementation:**
- Edit Image node accepts multiple input images
- AI blends images based on text instructions
- Visual grid showing all input images

**MVP Enhancement:**
- Dedicated blend mode with weight controls
- Layer-based blending visualization

### 5. Image Edit ✅ *Implemented*
Modify existing images with AI assistance.

**Current Implementation:**
- Edit Image node for modifications
- Support for removing/restoring input images
- Prompt-based editing instructions

### 6. Image Element Control 🎯 *MVP Priority*
Control specific elements within images (objects, characters, backgrounds).

**MVP Features:**
- Element extraction node (isolate objects from images)
- Element placement node (position elements in new contexts)
- Mask-based editing for precise control

### 7. Character Consistency 🎯 *MVP Priority*
Maintain consistent character appearance across multiple generated images.

**MVP Features:**
- Character definition node (upload reference + description)
- Character library (save and reuse characters)
- Character injection into prompts (automatic reference inclusion)
- Face/style preservation settings

**Use Cases:**
- Comic book creation
- Storyboarding
- Brand mascot generation
- Tutorial illustrations

### 8. Story Building 🎯 *MVP Priority*
Create visual narratives with consistent characters, settings, and style.

**MVP Features:**
- Scene sequence node (chain multiple generations)
- Story template workflows (predefined story structures)
- Panel layout node (arrange images in comic/storyboard format)
- Narrative context sharing across scenes

**Use Cases:**
- Children's book illustration
- Comic strips
- Marketing storyboards
- Educational content

### 9. Video Generation 🔮 *Future*
Transform image sequences into video content.

**Future Features:**
- Frame interpolation between generated images
- Motion parameters (pan, zoom, transitions)
- Audio integration
- Export to video formats (MP4, GIF)

**Dependencies:**
- Requires story building foundation
- May need additional AI models for interpolation

### 10. Export/Import Workflows 🎯 *MVP Priority*
Save and share complete workflows with the community.

**MVP Features:**
- Export workflow to JSON file
- Import workflow from JSON file
- Workflow gallery/marketplace (browse community workflows)
- Workflow thumbnails and descriptions
- Version control for workflows

**Use Cases:**
- Share successful workflows
- Template library for common tasks
- Collaborate on complex pipelines
- Educational examples

### 11. Parameterized Workflow Templates 🎯 *MVP Priority - GAME CHANGER*
**This is the killer feature that sets Banana Flow apart!**

Create reusable workflow templates with parameters that can be instantiated with different values for each use. Build complex elements (characters, worlds, effects) as workflows, then use them as composable building blocks.

**Core Concept:**
- **Templates** = Workflows with parameter placeholders
- **Elements** = Instantiated templates with specific parameter values
- **Scenes** = Compositions of elements with state variations

**Example Use Case:**

```
📦 ELEMENT LIBRARY (Built from Templates)

Character Template: "Anime Character"
├─ Parameters: age, outfit, expression, hairstyle
└─ Workflow: Upload refs → Style setup → Generate → Refine

Character 1 Instance = Character Template(name="Alex")
World Template: "Fantasy Landscape"
├─ Parameters: weather, time_of_day, season, mood
└─ Workflow: Base generation → Lighting → Atmosphere → Details

World 1 Instance = World Template(name="Forest Kingdom")
Weather Template: "Atmospheric Effects"
├─ Parameters: intensity, type, visibility
└─ Workflow: Effect generation → Blend → Adjust

---

🎬 STORY SCENES (Using Element Instances)

Scene 1: "Alex's Childhood"
├─ Character 1(age=10, outfit="red cape", expression="happy")
├─ World 1(weather="snowing", time_of_day="morning")
└─ Composition → Generate → Post-process

Scene 2: "Five Years Later"
├─ Character 1(age=15, outfit="blue armor", expression="determined")
├─ World 1(weather="sunny", time_of_day="sunset")
└─ Composition → Generate → Post-process

Scene 3: "The Storm"
├─ Character 1(age=15, outfit="blue armor", expression="worried")
├─ World 1(weather="stormy", time_of_day="night")
└─ Composition → Generate → Post-process
```

**MVP Features:**

1. **Template Creation**
   - Mark a workflow as a template
   - Define parameters with types (number, text, enum, color, etc.)
   - Set default values and ranges
   - Add description and preview

2. **Parameter System**
   - Parameter injection nodes (replace placeholders in prompts)
   - Parameter UI with appropriate controls (sliders, dropdowns, text inputs)
   - Parameter validation and constraints
   - Parameter presets (save common combinations)

3. **Element Library**
   - Save workflow instances as named elements
   - Organize by type (characters, worlds, effects, styles)
   - Search and filter elements
   - Thumbnail previews with parameter info
   - Version history for elements

4. **State Management**
   - Elements maintain base state
   - Override parameters per usage (non-destructive)
   - State inheritance (base character + variations)
   - State history (track changes across scenes)

5. **Scene Composer Node**
   - Drag and drop elements from library
   - Set parameters for each element instance
   - Visual composition preview
   - Layer ordering and blending
   - Export scene configuration

**Advanced Features (Post-MVP):**
- Parameter interpolation (smooth age transition)
- Conditional parameters (if weather=rain then add umbrella)
- Parameter expressions (age_in_years = scene_number * 5)
- Template marketplace (share and sell templates)
- Multi-variant generation (generate N variations with parameter ranges)

**Technical Architecture:**

```typescript
// Template Definition
interface WorkflowTemplate {
  id: string;
  name: string;
  description: string;
  workflow: Workflow; // The actual node graph
  parameters: Parameter[];
  preview_image?: string;
  category: 'character' | 'world' | 'effect' | 'style';
}

interface Parameter {
  name: string;
  type: 'number' | 'text' | 'enum' | 'color' | 'image';
  default_value: any;
  min?: number;
  max?: number;
  options?: string[]; // for enum type
  description: string;
}

// Element Instance
interface Element {
  id: string;
  name: string; // e.g., "Character 1", "Forest World"
  template_id: string;
  base_parameters: Record<string, any>; // Default state
  generated_images: string[]; // Reference images from generation
  created_at: Date;
}

// Scene Configuration
interface Scene {
  id: string;
  name: string;
  elements: SceneElement[];
  composition_prompt?: string;
  generated_image?: string;
}

interface SceneElement {
  element_id: string;
  parameter_overrides: Record<string, any>; // State for this scene
  position?: { x: number; y: number };
  layer: number;
}
```

**User Flow:**

1. **Create Character Template**
   - Build a workflow for generating consistent characters
   - Add parameters: age (10-80), outfit (dropdown), expression (text)
   - Save as "Anime Character Template"

2. **Instantiate Character**
   - Create "Character 1: Alex" from template
   - Set base parameters (age=10, default_outfit="red cape")
   - Generate reference images
   - Save to Character Library

3. **Build Story Scenes**
   - Create Scene 1 node
   - Add "Character 1: Alex" to scene
   - Override: age=10, outfit="red cape"
   - Add "Forest World" with weather="snowing"
   - Generate scene composition

4. **Next Scene with Changes**
   - Create Scene 2 node
   - Add same "Character 1: Alex"
   - Override: age=15, outfit="blue armor"
   - Same "Forest World" but weather="sunny"
   - System maintains character consistency while applying changes

**Benefits:**

✅ **Consistency**: Same character across scenes with controlled variations
✅ **Reusability**: Build once, use many times with different parameters
✅ **Organization**: Element library keeps everything structured
✅ **Flexibility**: Change parameters without rebuilding workflows
✅ **Scalability**: Build complex stories with many elements efficiently
✅ **Collaboration**: Share templates and elements with team
✅ **Version Control**: Track how elements evolve

**Use Cases:**
- **Comic Books**: Maintain character consistency across panels with outfit/expression changes
- **Children's Books**: Character aging across story timeline
- **Marketing**: Brand character in different seasons/contexts
- **Game Design**: Character in different states (injured, powered-up, different outfits)
- **Animation**: Consistent characters across frames with pose/expression variations
- **World Building**: Reuse locations with different weather/time/atmosphere

---

### 12. Custom Nodes 🔮 *Future*
Allow users to create their own node types with custom logic.

**Future Features:**
- Node SDK for developers
- JavaScript-based custom node logic
- Custom UI components for nodes
- Package and share custom nodes
- Node marketplace

**Initial Custom Node Ideas:**
- Text overlay node
- Filter/effect node (vintage, cinematic, etc.)
- Batch processing node
- Social media format node (resize for Instagram, Twitter, etc.)
- Watermark node

---

## MVP Feature Prioritization

### Phase 1: Core Workflow (✅ Mostly Complete)
- [x] Workflow canvas with drag-and-drop
- [x] Basic node types (Upload, Generate, Edit, Result)
- [x] Node connections and data flow
- [x] Image generation with Gemini
- [x] Image editing and blending
- [x] Mobile optimization
- [ ] Better error handling and validation
- [ ] Workflow execution history

### Phase 2: Parameterized Workflow Templates (🎯 MVP Priority - CORE FEATURE)
- [ ] Template system architecture
  - [ ] Mark workflow as template
  - [ ] Define parameters (name, type, default, constraints)
  - [ ] Parameter injection into nodes/prompts
- [ ] Element Library
  - [ ] Create element instances from templates
  - [ ] Organize by category (character, world, effect, style)
  - [ ] Save with preview images and metadata
  - [ ] Search and filter elements
- [ ] Parameter UI
  - [ ] Dynamic parameter controls (sliders, dropdowns, text)
  - [ ] Parameter validation
  - [ ] Parameter overrides per usage
- [ ] Scene Composer Node
  - [ ] Add elements from library
  - [ ] Set parameter overrides for each element
  - [ ] Visual composition interface
  - [ ] Generate scenes with consistent elements

### Phase 3: Character Consistency & Context (🎯 MVP Priority)
- [ ] Character-specific templates
  - [ ] Character definition with parameters (age, outfit, expression)
  - [ ] Character reference image generation
  - [ ] Character state management across scenes
- [ ] Style reference library
- [ ] Context accumulator node
- [ ] Workflow-level settings (global style, quality, etc.)

### Phase 4: Story Building (🎯 MVP Priority)
- [ ] Scene sequence workflow
  - [ ] Chain multiple scene compositions
  - [ ] Timeline view of story progression
  - [ ] Parameter inheritance across scenes
- [ ] Story templates (pre-built scene sequences)
- [ ] Panel layout node (arrange scenes in grid/comic format)
- [ ] Narrative flow visualization
- [ ] Export story to PDF/image grid

### Phase 5: Sharing & Collaboration (🎯 MVP Priority)
- [ ] Export workflow to JSON (including templates)
- [ ] Import workflow from JSON
- [ ] Export element library
- [ ] Workflow gallery UI
- [ ] Workflow search and filtering
- [ ] Community workflow sharing
- [ ] Template marketplace (share/download templates)

### Phase 6: Advanced Control (🔮 Future)
- [ ] Element extraction and control
- [ ] Mask-based editing
- [ ] Advanced blending controls
- [ ] Batch processing
- [ ] A/B testing node (generate variants)
- [ ] Parameter interpolation (animate parameters between values)

### Phase 7: Video & Animation (🔮 Future)
- [ ] Frame interpolation
- [ ] Video export using scene sequences
- [ ] Motion controls
- [ ] Timeline editor
- [ ] Parameter animation (age: 10→80 across N frames)

### Phase 8: Extensibility (🔮 Future)
- [ ] Custom node SDK
- [ ] Node marketplace
- [ ] Plugin system
- [ ] API for external integrations
- [ ] Custom parameter types

---

## Use Cases

### 1. Content Creators
**Problem:** Need consistent visuals for brand/channel
**Solution:** Character consistency + workflow templates

**Workflow Example:**
```
Character Library → Generate Scene → Edit Details → Export for Social Media
```

### 2. Indie Comic Artists
**Problem:** Time-consuming illustration process
**Solution:** Story building + character consistency + panel layouts

**Workflow Example:**
```
Character Refs → Scene Sequence → Panel Layout → Export to PDF
```

### 3. Marketing Teams
**Problem:** Need multiple ad variations quickly
**Solution:** Template workflows + batch generation

**Workflow Example:**
```
Product Image → Generate Ad Backgrounds → Text Overlay → Export Variants
```

### 4. Educators
**Problem:** Need custom illustrations for teaching materials
**Solution:** Story building + consistent style

**Workflow Example:**
```
Concept Prompt → Educational Scene → Character Consistency → Export to Slides
```

### 5. Game Designers
**Problem:** Need concept art and asset variations
**Solution:** Element control + batch processing

**Workflow Example:**
```
Base Character → Generate Variations → Extract Elements → Asset Library
```

### 6. Social Media Managers
**Problem:** Need daily content in consistent style
**Solution:** Template workflows + quick generation

**Workflow Example:**
```
Style Library → Daily Prompt → Auto-format for Platform → Schedule Post
```

---

## Detailed Story Building Example

Let's walk through building a short comic story using parameterized templates:

### Setup Phase: Create Templates

**1. Character Template: "Fantasy Hero"**
```
Parameters:
├─ age: number (range 8-80, default 12)
├─ outfit: enum ["tunic", "armor", "royal_robes", "casual"]
├─ expression: text (default "neutral")
├─ pose: enum ["standing", "action", "sitting", "portrait"]
└─ accessories: text (default "none")

Workflow:
Upload base refs → Style prompt → Character generation → Face refinement
```

**2. World Template: "Medieval Kingdom"**
```
Parameters:
├─ location: enum ["castle", "forest", "village", "mountain"]
├─ weather: enum ["clear", "rain", "snow", "fog", "storm"]
├─ time_of_day: enum ["dawn", "day", "sunset", "night"]
├─ season: enum ["spring", "summer", "autumn", "winter"]
└─ atmosphere: text (default "peaceful")

Workflow:
Base landscape → Lighting → Weather effects → Atmospheric details
```

**3. Composition Template: "Scene Builder"**
```
Parameters:
├─ shot_type: enum ["wide", "medium", "closeup", "establishing"]
├─ focus: enum ["character", "environment", "balanced"]
└─ mood: text

Workflow:
Element arrangement → Composition rules → Blending → Final touches
```

---

### Story Phase: "The Hero's Journey"

**Create Elements:**
- Character 1: "Elena" from Fantasy Hero template
  - Base state: age=12, outfit="tunic"
- World 1: "Kingdom of Light" from Medieval Kingdom template
  - Base state: location="castle", weather="clear"

---

**Scene 1: "Innocent Beginning"**
```yaml
Title: "A Peaceful Day"
Elements:
  - Elena(age=12, outfit="tunic", expression="happy, playful", pose="standing")
  - Kingdom(location="village", weather="clear", time="day", season="spring")
Composition:
  - shot_type: wide
  - focus: balanced
  - mood: "peaceful village life, golden hour warmth"
```

**Scene 2: "The Call to Adventure"**
```yaml
Title: "Dark Clouds Gather"
Elements:
  - Elena(age=12, outfit="tunic", expression="worried, looking up", pose="standing")
  - Kingdom(location="village", weather="storm", time="day", season="spring")
Composition:
  - shot_type: medium
  - focus: character
  - mood: "ominous, danger approaching"
```

**Scene 3: "Five Years of Training"**
```yaml
Title: "The Warrior"
Elements:
  - Elena(age=17, outfit="armor", expression="determined, strong", pose="action", accessories="sword and shield")
  - Kingdom(location="mountain", weather="clear", time="sunset", season="autumn")
Composition:
  - shot_type: closeup
  - focus: character
  - mood: "epic, powerful, ready for battle"
```

**Scene 4: "The Final Battle"**
```yaml
Title: "Storm the Castle"
Elements:
  - Elena(age=17, outfit="armor", expression="fierce, battle-ready", pose="action", accessories="glowing sword")
  - Kingdom(location="castle", weather="storm", time="night", season="winter")
Composition:
  - shot_type: wide
  - focus: balanced
  - mood: "epic fantasy battle, lightning and magic"
```

**Scene 5: "Peace Returns"**
```yaml
Title: "The New Queen"
Elements:
  - Elena(age=25, outfit="royal_robes", expression="wise, peaceful", pose="portrait", accessories="crown")
  - Kingdom(location="castle", weather="clear", time="day", season="spring")
Composition:
  - shot_type: medium
  - focus: character
  - mood: "regal, hopeful, new era dawns"
```

---

### Workflow Execution

**Step 1:** Create all templates (one-time setup)
**Step 2:** Instantiate elements (Elena, Kingdom)
**Step 3:** For each scene:
1. Add Scene Composer Node
2. Drag Elena from Element Library
3. Set parameter overrides for this scene
4. Drag Kingdom from Element Library
5. Set parameter overrides for this scene
6. Configure composition parameters
7. Generate scene image

**Step 4:** Arrange in Panel Layout Node
```
[Scene 1] [Scene 2]
[Scene 3] [Scene 4]
    [Scene 5]
```

**Step 5:** Export to PDF as complete comic

---

### Benefits of This Approach

✅ **Consistency**: Elena looks like Elena across all scenes
✅ **Variation**: Age, outfit, expression change appropriately
✅ **Reusability**: Same templates can create infinite stories
✅ **Efficiency**: Change a parameter instead of re-prompting everything
✅ **Iteration**: Tweak Scene 3's mood without affecting others
✅ **Collaboration**: Share Elena template for community stories
✅ **Scalability**: Add 50 more scenes without losing consistency

---

### Advanced: Parameter Inheritance

For even more power, scenes can inherit from previous scenes:

**Scene 6 inherits from Scene 5:**
```yaml
Title: "Ten Years Later"
Inherits: Scene 5
Parameter Changes:
  - Elena.age: 35 (was 25)
  - Elena.expression: "mature, contemplative"
  - Kingdom.season: autumn (was spring)
```

This allows for:
- Timeline progression
- Minimal re-configuration
- Clear narrative continuity
- Easy timeline visualization

---

## MVP Feature Breakdown

### Must-Have for Launch (Phase 1-2)
1. **Parameterized Workflow Templates** - THE killer feature, unique differentiator
   - Template creation and parameter definition
   - Element library with categories
   - Parameter UI and overrides
   - Scene composer node
2. **Basic Character Consistency** - Core use case enabler
   - Character templates with parameters
   - Character state across scenes
3. **Workflow Export/Import** - Essential for templates and sharing
4. **Better Error Handling** - Professional user experience

### Should-Have for Launch (Phase 3-4)
1. **Story Sequence Building** - Chaining scenes together
2. **Panel Layout** - Arrange scenes in comic/storyboard format
3. **Workflow Gallery** - Community templates (can start with curated examples)
4. **Template Marketplace** - Share and discover templates

### Nice-to-Have for Launch (Phase 5)
1. **Style Library** - Reusable style templates
2. **Element Control** - Advanced editing
3. **Batch Processing** - Generate multiple scenes at once

### Post-Launch (Phase 6-8)
1. **Parameter Interpolation** - Smooth transitions between states
2. **Video Generation** - Major feature expansion
3. **Custom Nodes SDK** - Developer ecosystem
4. **Marketplace Monetization** - Revenue opportunity

---

## Technical Considerations

### Current Stack Strengths
- React Flow provides excellent node graph foundation
- Gemini 2.5 Flash is fast and cost-effective
- Zustand is lightweight and scalable
- Next.js enables easy API routes and deployment

### MVP Technical Needs
1. **Character Storage:** localStorage → Database (Supabase/Firebase)
2. **Workflow Storage:** JSON export → Cloud sync
3. **Image Storage:** Base64 → Cloud storage (Cloudflare R2/S3)
4. **User Accounts:** Optional for MVP, required for cloud features

### Performance Optimizations
- Lazy load node components
- Virtual scrolling for large workflows
- Image compression before API calls
- Caching for repeated generations
- Background processing for batch operations

---

## Competitive Advantages

### vs. ComfyUI
- **Simpler:** No installation, runs in browser
- **Mobile-Friendly:** Works on phones/tablets
- **Modern UI:** Clean, intuitive interface
- **Faster:** Gemini is faster than Stable Diffusion for most tasks
- **Parameterized Templates:** ⭐ ComfyUI doesn't have this - workflows are static, not parameterizable
- **Element Library:** ⭐ Organized reusable components with state management

### vs. Midjourney/DALL-E
- **Workflows:** Repeatable processes, not one-off generations
- **Control:** Precise control over multi-step processes
- **Character Consistency:** ⭐ Maintain same character across 100s of scenes with variations
- **Parameterization:** ⭐ Change age, outfit, weather without re-prompting
- **Story Building:** ⭐ Built for sequential narrative, not single images
- **Ownership:** Self-hostable, use your own API keys

### vs. Canva/Figma
- **AI-Native:** Built for AI generation workflows, not templates
- **Automation:** Batch processing and dynamic parameters
- **Flexibility:** Create anything, not constrained to pre-made templates
- **Developer-Friendly:** Can extend with code
- **Stateful Elements:** ⭐ Elements evolve across scenes (character aging, world changes)

### vs. RunwayML/Pika
- **Workflow-Based:** ⭐ Systematic approach to content creation
- **Reusability:** ⭐ Templates and elements, not one-off generations
- **Character Control:** ⭐ Precise parameter control vs. prompt engineering
- **Story Focus:** ⭐ Built for sequential storytelling from the ground up
- **Cost-Effective:** Use your own Gemini API key, much cheaper

### The Unique Value Proposition

**Banana Flow is the only tool that combines:**
1. ✅ Workflow-based approach (like ComfyUI)
2. ✅ Parameterized templates (unique to Banana Flow)
3. ✅ Element library with state management (unique)
4. ✅ Story/sequence building (unique focus)
5. ✅ Browser-based, no installation (like Midjourney)
6. ✅ Mobile-friendly (unlike ComfyUI)
7. ✅ Character consistency across scenes (unique approach)

---

## Success Metrics

### MVP Launch Goals
- 1,000 workflows created in first month
- 100 workflows shared/exported
- 500 active users
- Average session time: 10+ minutes
- <5% error rate on image generation

### Growth Metrics
- Monthly active users (MAU)
- Workflows created per user
- Average workflow complexity (nodes per workflow)
- Community workflow imports
- User retention (7-day, 30-day)

### Engagement Metrics
- Popular node types
- Average workflow length
- Export/share rate
- Template creation rate
- Element library size per user
- Template reuse rate (elements created from templates)
- Scene generation rate (scenes using parameterized elements)
- Parameter override frequency (how often users customize parameters)
- Story length (average scenes per story sequence)

---

## Next Steps

### Immediate Priorities (This Week)
1. **Design parameterized template system architecture** ⭐ CRITICAL
   - Data structures for templates, parameters, elements
   - Parameter injection mechanism
   - State override system
2. Prototype basic template creation UI
3. Design element library structure
4. Create example template (simple character with 2-3 parameters)

### Short-term (This Month)
1. **Implement template system core features**
   - Template creation and editing
   - Parameter definition UI
   - Element instantiation
   - Parameter override mechanism
2. **Build element library UI**
   - Library sidebar/panel
   - Category organization
   - Search and filter
   - Drag-and-drop to canvas
3. **Create scene composer node**
   - Accept elements from library
   - Show parameter overrides
   - Generate with composed elements
4. Workflow export/import with template support

### Medium-term (Next 3 Months)
1. **Polish template system**
   - Advanced parameter types (color, image refs)
   - Parameter presets
   - Template versioning
2. **Story sequence features**
   - Scene chaining
   - Timeline view
   - Parameter inheritance
3. **Template marketplace MVP**
   - Browse community templates
   - Template import/export
   - Rating and reviews
4. Launch public beta with template system
5. Create showcase stories using templates
6. Gather user feedback on template UX

---

## Open Questions

### Technical Architecture
1. **Parameter Storage:** How to store parameter definitions and overrides?
   - JSON in workflow file?
   - Separate parameter store?
   - Version control for parameter changes?

2. **Element Reference Images:** How to maintain character consistency?
   - Store reference images in element?
   - Re-generate references on parameter change?
   - Use image embeddings for consistency?

3. **Template Versioning:** How to handle template updates?
   - Break existing elements?
   - Migration system?
   - Pin to template version?

### Product & Business
4. **Pricing Model:**
   - Free tier with API key (current model)
   - Include API costs in subscription
   - Hybrid (free for BYO key, paid for included credits)

5. **Cloud Storage:**
   - Required for element library or localStorage for MVP?
   - When to introduce cloud sync?
   - Storage limits per user?

6. **User Accounts:**
   - Required from day 1 for element library?
   - Optional for MVP (localStorage only)?
   - Social login vs email?

7. **Template Marketplace:**
   - Free sharing only or paid templates?
   - Revenue split for paid templates?
   - Curation vs open submission?

8. **Monetization Strategy:**
   - SaaS subscription tiers
   - Template marketplace fees (e.g., 30% cut)
   - Enterprise licensing for private deployment
   - API hosting (avoid BYO key requirement)

### UX & Features
9. **Parameter UI Complexity:**
   - How many parameters is too many?
   - Nested parameter groups?
   - Parameter presets for quick switching?

10. **Scene Composition:**
    - How to blend elements visually?
    - Manual positioning or AI-based composition?
    - Layer system or automatic?

11. **Character Consistency:**
    - Pure prompt-based or use Gemini image features?
    - Need for face detection/embedding?
    - How strict should consistency be?

12. **Story Export Formats:**
    - PDF, image grid, HTML, video?
    - What formats for MVP?
    - Interactive story viewer?

---

## Inspiration & References

- **ComfyUI:** Workflow-based approach, node system
- **Blender Geometry Nodes:** Visual programming for 3D
- **Notion:** Clean UI, template sharing
- **Figma:** Collaborative design, plugin ecosystem
- **Runway ML:** AI video generation
- **Character.ai:** Character consistency and personality
- **Midjourney:** Quality and aesthetic

---

## Brand Positioning

**Tagline Ideas:**
- "Build Stories, Not Prompts" ⭐ (emphasizes story focus)
- "Parameterized Workflows for AI Storytelling" ⭐ (unique feature)
- "Your Characters, Your Worlds, Infinite Stories" ⭐ (element library)
- "Visual Workflows for AI Image Generation"
- "ComfyUI Simplicity Meets Gemini Power"
- "Workflow-Driven Creative AI"
- "Template Once, Generate Forever"
- "Consistent Characters, Dynamic Stories"

**Target Audience:**
- Content creators needing consistent visuals
- Indie comic artists and illustrators
- Marketing teams creating ad variations
- Game designers prototyping assets
- Educators creating custom teaching materials
- Social media managers producing daily content

**Key Messaging:**
- **Parameterize, Don't Re-prompt**: Build templates once, customize forever
- **Stateful Storytelling**: Characters age, worlds change, stories evolve
- **Library-First**: Build your element library, compose infinite scenes
- **Simple Yet Powerful**: ComfyUI's power without the complexity
- **Mobile Storytelling**: Create comics on your phone
- **Community Templates**: Download templates, share your creations
- **No Installation**: Browser-based, works everywhere
- **Own Your Work**: Your API key, your images, your IP

---

*Last Updated: 2025-11-07*
*Document Owner: Project Lead*
*Status: Living Document - MVP Planning Phase*
