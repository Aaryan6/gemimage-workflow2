# Banana Flow - Workflow System Documentation

## Table of Contents
1. [Overview](#overview)
2. [Core Concepts](#core-concepts)
3. [Workflow Presets & Variants](#workflow-presets--variants)
4. [Character States & Pose Library](#character-states--pose-library)
5. [Cross-Workflow Composition](#cross-workflow-composition)
6. [Multi-Character Scenes](#multi-character-scenes)
7. [Element Control & Blending](#element-control--blending)
8. [Practical Examples](#practical-examples)
9. [Technical Implementation](#technical-implementation)

---

## Overview

Banana Flow's workflow system is built around **composable, reusable, and stateful workflows**. Unlike traditional image generation tools, workflows in Banana Flow can be:

- **Parameterized**: Define variables that change behavior
- **Preset-based**: Save specific configurations as reusable presets
- **Stateful**: Maintain character/element state across scenes
- **Composable**: Combine results from multiple workflows
- **Shareable**: Export and import complete workflow configurations

### Key Innovation: Workflow Presets

A single workflow can have **multiple saved presets**, each representing a different configuration:

```
Character Workflow: "Hero Character"
├─ Preset 1: "Childhood" (age=10, outfit="tunic", pose="standing")
├─ Preset 2: "Teenager" (age=15, outfit="armor", pose="action")
├─ Preset 3: "Adult" (age=25, outfit="royal robes", pose="portrait")
└─ Preset 4: "Battle Ready" (age=25, outfit="armor", pose="action", effect="glowing")
```

Each preset **saves the generated result** along with the parameters, creating a library of states.

---

## Core Concepts

### 1. Workflows
A **workflow** is a connected graph of nodes that processes inputs and produces outputs.

```
Input → Process → Process → Output
```

**Example: Character Generation Workflow**
```
Upload Reference → Style Setup → Generate Character → Face Refinement → Result
```

### 2. Templates
A **template** is a workflow with **defined parameters** that can be customized.

```typescript
interface WorkflowTemplate {
  workflow: NodeGraph;
  parameters: Parameter[];
  category: 'character' | 'world' | 'effect' | 'style';
}
```

### 3. Presets
A **preset** is a **saved configuration** of a template with specific parameter values AND the generated result.

```typescript
interface WorkflowPreset {
  template_id: string;
  name: string; // "Childhood", "Battle Ready", etc.
  parameters: Record<string, any>;
  generated_result: string; // Reference image
  metadata: {
    created_at: Date;
    tags: string[];
    description: string;
  };
}
```

### 4. Elements
An **element** is a reusable asset created from a workflow, with multiple presets/states.

```typescript
interface Element {
  id: string;
  name: string; // "Character 1: Elena"
  template_id: string;
  presets: WorkflowPreset[]; // Multiple saved states
  default_preset_id: string;
}
```

### 5. Scenes
A **scene** composes multiple elements (with specific preset selections) into a final image.

```typescript
interface Scene {
  id: string;
  name: string;
  elements: {
    element_id: string;
    preset_id: string; // Which state to use
    position?: { x: number; y: number };
    layer: number;
  }[];
  composition_settings: {
    prompt: string;
    style: string;
  };
}
```

---

## Workflow Presets & Variants

### Creating Presets

**Step 1: Build Base Workflow**
```
1. Create a "Character Generation" workflow
2. Add parameters: age, outfit, expression, pose
3. Save as template
```

**Step 2: Generate Variants**
```
1. Set parameters: age=10, outfit="tunic", pose="standing"
2. Generate image
3. Save as preset: "Childhood"

1. Set parameters: age=15, outfit="armor", pose="action"
2. Generate image
3. Save as preset: "Teenage Warrior"

1. Set parameters: age=25, outfit="royal robes", pose="portrait"
2. Generate image
3. Save as preset: "Queen Portrait"
```

**Result: Element with 3 Presets**
```
Element: "Character 1: Elena"
├─ Preset: "Childhood" → [reference_image_1.png]
├─ Preset: "Teenage Warrior" → [reference_image_2.png]
└─ Preset: "Queen Portrait" → [reference_image_3.png]
```

### Using Presets in Scenes

When composing a scene, select which preset to use:

```
Scene 1: "Village Life"
└─ Elena (using preset: "Childhood")

Scene 2: "Training Montage"
└─ Elena (using preset: "Teenage Warrior")

Scene 3: "Coronation"
└─ Elena (using preset: "Queen Portrait")
```

### Preset Categories

**Character Presets:**
- Age variations (child, teen, adult, elderly)
- Outfit changes (casual, formal, battle armor)
- Expression presets (happy, sad, angry, determined)
- Pose library (standing, action, sitting, portrait)

**World Presets:**
- Weather states (clear, rainy, snowy, stormy)
- Time of day (dawn, day, sunset, night)
- Seasonal variations (spring, summer, autumn, winter)
- Mood variations (peaceful, ominous, epic, cozy)

**Effect Presets:**
- Lighting styles (dramatic, soft, neon, natural)
- Atmosphere (foggy, clear, magical, gritty)
- Color grades (warm, cool, monochrome, vibrant)

---

## Character States & Pose Library

### Character State System

A character can have multiple **states**, each representing a snapshot in time or context:

```
Character 1: "Elena"

States:
├─ "Childhood" (age=10)
│  ├─ Pose: "Playing" → [image_1.png]
│  ├─ Pose: "Reading" → [image_2.png]
│  └─ Pose: "Portrait" → [image_3.png]
│
├─ "Teenage Warrior" (age=15)
│  ├─ Pose: "Standing Guard" → [image_4.png]
│  ├─ Pose: "Sword Fighting" → [image_5.png]
│  ├─ Pose: "Training" → [image_6.png]
│  └─ Pose: "Portrait" → [image_7.png]
│
└─ "Queen" (age=25)
   ├─ Pose: "Sitting on Throne" → [image_8.png]
   ├─ Pose: "Addressing Court" → [image_9.png]
   └─ Pose: "Portrait" → [image_10.png]
```

### Pose Library Structure

**Organization:**
```
Character Element
└─ State (age/outfit combination)
   └─ Pose Library
      ├─ Standing poses
      ├─ Action poses
      ├─ Sitting poses
      ├─ Portrait poses
      └─ Custom poses
```

**Example: Creating a Pose Library**

**Step 1: Define Character State**
- Character: "Elena"
- State: "Teenage Warrior"
- Base parameters: age=15, outfit="armor"

**Step 2: Generate Pose Variations**
```
Pose 1: "Standing Guard"
├─ Parameters: pose="standing", expression="alert", accessories="spear"
└─ Result: [saved_image_1.png]

Pose 2: "Sword Fighting"
├─ Parameters: pose="action", expression="fierce", accessories="sword raised"
└─ Result: [saved_image_2.png]

Pose 3: "Resting"
├─ Parameters: pose="sitting", expression="tired", accessories="sword beside"
└─ Result: [saved_image_3.png]
```

**Step 3: Reuse in Scenes**
```
Scene 5: "Before the Battle"
└─ Elena [State: "Teenage Warrior", Pose: "Standing Guard"]

Scene 6: "The Battle"
└─ Elena [State: "Teenage Warrior", Pose: "Sword Fighting"]

Scene 7: "After the Battle"
└─ Elena [State: "Teenage Warrior", Pose: "Resting"]
```

### Benefits of Pose Library

✅ **Consistency**: Same character, same state, different poses
✅ **Efficiency**: Generate once, reuse many times
✅ **Flexibility**: Mix and match states and poses
✅ **Organization**: Easy to find the right pose for each scene
✅ **Quality**: Curated poses you've already approved

---

## Cross-Workflow Composition

### Concept: Workflows as Building Blocks

Results from one workflow can be **inputs to another workflow**, enabling complex compositions.

**Example Flow:**
```
Workflow 1: Character Generation
└─ Output: Character 1 portrait

Workflow 2: World Generation
└─ Output: Background landscape

Workflow 3: Scene Composition
├─ Input 1: Character 1 (from Workflow 1)
├─ Input 2: Background (from Workflow 2)
└─ Output: Character in world scene
```

### Multi-Workflow Scene Building

**Scenario: Create a scene with 2 characters in a custom world**

**Step 1: Create Character 1**
```
Workflow: "Character Generator"
├─ Parameters: age=10, outfit="red cape"
└─ Save preset: "Character 1 - Childhood"
   └─ Result: [char1_child.png]
```

**Step 2: Create Character 2**
```
Workflow: "Character Generator"
├─ Parameters: age=12, outfit="blue tunic"
└─ Save preset: "Character 2 - Childhood"
   └─ Result: [char2_child.png]
```

**Step 3: Create World**
```
Workflow: "World Generator"
├─ Parameters: location="forest", weather="snowing", time="morning"
└─ Save preset: "Forest World - Winter Morning"
   └─ Result: [world_forest_winter.png]
```

**Step 4: Compose Scene**
```
Workflow: "Scene Composer"
├─ Input 1: Character 1 [preset: "Childhood"] → char1_child.png
├─ Input 2: Character 2 [preset: "Childhood"] → char2_child.png
├─ Input 3: World [preset: "Forest World - Winter Morning"] → world_forest_winter.png
├─ Composition: "Two children playing in snowy forest, morning light"
└─ Output: Final scene with both characters in world
```

### Cross-Workflow Data Flow

```
┌─────────────────┐
│  Character WF 1 │ ──────┐
└─────────────────┘       │
                          ├──→ ┌──────────────────┐
┌─────────────────┐       │    │  Scene Composer  │ ──→ Final Image
│  Character WF 2 │ ──────┤    └──────────────────┘
└─────────────────┘       │
                          │
┌─────────────────┐       │
│    World WF     │ ──────┘
└─────────────────┘
```

### Reusing Results Across Workflows

**Pattern: Element Library as Shared Resource**

All workflow results are saved to the **Element Library**, making them available to any other workflow:

```
Element Library
├─ Characters
│  ├─ Character 1: Elena (10 presets/poses)
│  ├─ Character 2: Marcus (8 presets/poses)
│  └─ Character 3: Dragon (5 presets/poses)
│
├─ Worlds
│  ├─ Forest Kingdom (6 weather/time variants)
│  ├─ Castle Interior (4 lighting variants)
│  └─ Mountain Peak (3 season variants)
│
└─ Effects
   ├─ Magic Aura (5 color variants)
   ├─ Weather Effects (10 types)
   └─ Lighting Presets (8 styles)
```

**Any scene composition can pull from any element:**

```
Scene A: "Forest Adventure"
├─ Character 1 [preset: "Childhood - Playing"]
├─ Character 2 [preset: "Childhood - Running"]
└─ World: Forest [preset: "Summer Day"]

Scene B: "Castle Training"
├─ Character 1 [preset: "Teenager - Training"]
├─ Character 2 [preset: "Teenager - Fighting"]
└─ World: Castle [preset: "Morning Light"]

Scene C: "Epic Battle"
├─ Character 1 [preset: "Adult - Battle Ready"]
├─ Character 2 [preset: "Adult - Defensive"]
├─ Character 3: Dragon [preset: "Flying Attack"]
├─ World: Mountain [preset: "Stormy"]
└─ Effect: Magic Aura [preset: "Blue Glow"]
```

---

## Multi-Character Scenes

### Composing Multiple Characters

**Scenario:** Create a scene with Character 1 (childhood) and Character 2 (from another workflow)

**Workflow Inputs:**
```
Character 1: "Elena"
├─ From: "Hero Character" workflow
├─ State: "Childhood"
└─ Preset: "Playing pose"

Character 2: "Marcus"
├─ From: "Companion Character" workflow
├─ State: "Childhood"
└─ Preset: "Reading pose"

World: "Library"
├─ From: "Interior World" workflow
└─ Preset: "Cozy afternoon lighting"
```

**Scene Composer Node:**
```yaml
Scene: "Reading Together"
Elements:
  - element: Character 1 (Elena)
    preset: "Childhood - Playing pose"
    position: { x: 200, y: 300 }
    layer: 2

  - element: Character 2 (Marcus)
    preset: "Childhood - Reading pose"
    position: { x: 600, y: 300 }
    layer: 2

  - element: World (Library)
    preset: "Cozy afternoon"
    position: { x: 0, y: 0 }
    layer: 1

Composition:
  prompt: "Two children in a cozy library, one playing, one reading, warm afternoon light, friends spending time together"
  style: "storybook illustration, warm colors"

Output: final_scene.png
```

### Character Interaction Control

**Layer System:**
- Layer 1: Background (world/environment)
- Layer 2: Characters
- Layer 3: Foreground elements
- Layer 4: Effects (lighting, magic, etc.)

**Positioning:**
- Manual positioning (x, y coordinates)
- Automatic composition (AI-based placement)
- Relative positioning (character A is left of character B)

**Interaction Prompts:**
```
Composition Prompt: "Elena (left) handing a book to Marcus (right),
both smiling, in a cozy library, warm afternoon light filtering through windows"
```

### Multi-Character State Combinations

**Example: Different Life Stages Together**

```
Scene: "Time Travel Encounter"

Elements:
├─ Character 1 (Elena) [State: "Childhood", Pose: "Surprised"]
└─ Character 1 (Elena) [State: "Adult Queen", Pose: "Wise smile"]

Composition: "Young Elena meeting her future self, magical time portal between them"
```

**Example: Different Characters at Same Stage**

```
Scene: "Training Together"

Elements:
├─ Character 1 (Elena) [State: "Teenage Warrior", Pose: "Sword Fighting"]
├─ Character 2 (Marcus) [State: "Teenage Mage", Pose: "Casting Spell"]
└─ World: Training Grounds [Preset: "Morning"]

Composition: "Two teenagers training together, warrior with sword, mage with magic, friendly sparring session"
```

---

## Element Control & Blending

### Element-Level Control

Each element in a scene can be individually controlled:

**Control Options:**
```yaml
Element Configuration:
  element_id: "character_1"
  preset_id: "childhood_playing"

  # Positioning
  position: { x: 300, y: 400 }
  scale: 1.2  # 120% size
  rotation: 0  # degrees

  # Layering
  layer: 2
  z_index: 10

  # Blending
  opacity: 1.0  # 100%
  blend_mode: "normal"

  # Overrides (adjust preset parameters)
  parameter_overrides:
    expression: "slightly worried"
    lighting: "dramatic side light"
```

### Blending Multiple Elements

**AI-Powered Blending:**

When elements are combined, the Scene Composer uses AI to:
1. **Understand context** from all elements
2. **Adjust lighting** to match across elements
3. **Harmonize styles** between different sources
4. **Ensure physical coherence** (shadows, perspective, scale)

**Blending Workflow:**
```
Input Elements:
├─ Character 1 (from Workflow A)
├─ Character 2 (from Workflow B)
└─ World (from Workflow C)

Blending Process:
1. Analyze lighting from World element
2. Adjust Character 1 lighting to match
3. Adjust Character 2 lighting to match
4. Ensure shadows align with light source
5. Harmonize color palette
6. Blend edges for seamless integration
7. Apply composition rules

Output: Cohesive scene with all elements
```

### Advanced Blending: Element Masking

**Use Case:** Blend specific parts of elements

```yaml
Scene: "Character Behind Tree"

Elements:
  - World: Forest
    layer: 1

  - Character 1: Elena
    layer: 2
    mask: "character silhouette"

  - World: Forest (foreground tree)
    layer: 3
    mask: "tree trunk only"

Composition: "Character partially hidden behind tree trunk, depth effect"
```

### Blend Weights

Control how much each element influences the final composition:

```yaml
Scene: "Dream Sequence"

Elements:
  - World: Castle Interior
    blend_weight: 0.7  # 70% influence

  - World: Fantasy Clouds
    blend_weight: 0.3  # 30% influence (overlay)

  - Character 1: Elena
    blend_weight: 1.0  # 100% (full presence)

Composition: "Character in castle with dreamy cloud overlay, ethereal atmosphere"
```

---

## Practical Examples

### Example 1: Comic Book with Consistent Characters

**Setup: Create Character Elements**

```
Character 1: "Hero"
├─ Workflow: "Superhero Character Generator"
└─ States & Presets:
   ├─ Civilian Form
   │  ├─ Standing
   │  ├─ Walking
   │  └─ Talking
   └─ Hero Form
      ├─ Flying
      ├─ Fighting
      ├─ Landing
      └─ Portrait

Character 2: "Villain"
├─ Workflow: "Villain Character Generator"
└─ States & Presets:
   └─ Villain Form
      ├─ Menacing pose
      ├─ Attacking
      └─ Defeated
```

**Create Comic Scenes:**

```
Panel 1: "Peaceful Day"
└─ Hero [Civilian Form - Walking]

Panel 2: "Trouble!"
├─ Hero [Civilian Form - Talking]
└─ Villain [Menacing pose] (in background)

Panel 3: "Transformation"
└─ Hero [Hero Form - Standing] (transformation effect)

Panel 4: "Fight"
├─ Hero [Hero Form - Fighting]
└─ Villain [Attacking]

Panel 5: "Victory"
├─ Hero [Hero Form - Landing]
└─ Villain [Defeated]
```

**Benefits:**
- ✅ Same characters across all panels
- ✅ Multiple poses pre-generated
- ✅ Quick scene composition
- ✅ Consistent art style

---

### Example 2: Character Aging Timeline

**Setup: Create Age Progression**

```
Character: "Protagonist"
Workflow: "Character Age Progression"

States (Age-based):
├─ Age 8: "Young Child"
│  └─ Presets: [Playing, School, Portrait]
│
├─ Age 15: "Teenager"
│  └─ Presets: [School, Sports, Party, Portrait]
│
├─ Age 25: "Young Adult"
│  └─ Presets: [Work, Date, Travel, Portrait]
│
├─ Age 40: "Adult"
│  └─ Presets: [Office, Family, Portrait]
│
└─ Age 65: "Senior"
   └─ Presets: [Retired, Grandparent, Portrait]
```

**Create Story Timeline:**

```
Scene 1: "Childhood"
└─ Character [Age 8 - Playing]

Scene 2: "First Day of High School"
└─ Character [Age 15 - School]

Scene 3: "College Graduation"
└─ Character [Age 25 - Portrait]

Scene 4: "Career Success"
└─ Character [Age 40 - Office]

Scene 5: "Retirement Party"
└─ Character [Age 65 - Grandparent]
```

---

### Example 3: Multi-Character Story

**Setup: Create Multiple Characters**

```
Element Library:
├─ Character 1: "Alice"
│  ├─ Childhood (age 10)
│  └─ Adult (age 30)
│
├─ Character 2: "Bob"
│  ├─ Childhood (age 10)
│  └─ Adult (age 30)
│
└─ Character 3: "Mentor"
   └─ Elder (age 60)

World Library:
├─ School
├─ Forest
├─ Castle
└─ City
```

**Create Story:**

```
Scene 1: "Meeting"
├─ Alice [Childhood - Standing]
├─ Bob [Childhood - Waving]
└─ World: School

Scene 2: "Adventure Begins"
├─ Alice [Childhood - Excited]
├─ Bob [Childhood - Pointing]
├─ Mentor [Elder - Leading]
└─ World: Forest

Scene 3: "The Challenge"
├─ Alice [Childhood - Worried]
├─ Bob [Childhood - Brave]
├─ Mentor [Elder - Wise]
└─ World: Castle

Scene 4: "Years Later - Reunion"
├─ Alice [Adult - Happy]
├─ Bob [Adult - Smiling]
└─ World: City
```

**Cross-workflow Blending:**
- Characters from different workflows
- Worlds from different workflows
- Consistent composition style
- Full control over each element

---

## Technical Implementation

### Data Structures

**Workflow Template:**
```typescript
interface WorkflowTemplate {
  id: string;
  name: string;
  description: string;
  category: 'character' | 'world' | 'effect' | 'style' | 'composition';

  // Node graph
  nodes: Node[];
  edges: Edge[];

  // Parameters
  parameters: Parameter[];

  // Metadata
  created_at: Date;
  updated_at: Date;
  version: number;
}
```

**Workflow Preset:**
```typescript
interface WorkflowPreset {
  id: string;
  name: string;
  template_id: string;

  // Parameter values for this preset
  parameter_values: Record<string, any>;

  // Generated result
  result_image: string; // base64 or URL
  result_metadata: {
    resolution: { width: number; height: number };
    created_at: Date;
    generation_params: any;
  };

  // Organization
  tags: string[];
  description: string;
  is_favorite: boolean;
}
```

**Element (Collection of Presets):**
```typescript
interface Element {
  id: string;
  name: string; // "Character 1: Elena"
  template_id: string;

  // States (groups of presets)
  states: {
    state_id: string;
    state_name: string; // "Childhood", "Adult", etc.
    presets: WorkflowPreset[];
  }[];

  // Default state and preset
  default_state_id: string;
  default_preset_id: string;

  // Metadata
  category: 'character' | 'world' | 'effect' | 'style';
  tags: string[];
  created_at: Date;
}
```

**Scene Composition:**
```typescript
interface Scene {
  id: string;
  name: string;

  // Elements used in scene
  elements: {
    element_id: string;
    state_id: string;
    preset_id: string;

    // Transform
    position: { x: number; y: number };
    scale: number;
    rotation: number;

    // Rendering
    layer: number;
    z_index: number;
    opacity: number;
    blend_mode: string;

    // Parameter overrides
    parameter_overrides?: Record<string, any>;
  }[];

  // Composition settings
  composition: {
    prompt: string;
    style: string;
    lighting: string;
    mood: string;
  };

  // Result
  generated_image?: string;
  created_at: Date;
}
```

### Workflow Execution Flow

```
1. User creates workflow template
   └─> Define parameters

2. User generates first variant
   └─> Set parameter values
   └─> Execute workflow
   └─> Save as Preset 1

3. User generates more variants
   └─> Adjust parameters
   └─> Execute workflow
   └─> Save as Preset 2, 3, 4...

4. User organizes presets into Element
   └─> Group by states (Childhood, Adult, etc.)
   └─> Tag and categorize

5. User creates scene
   └─> Select Element 1, Preset A
   └─> Select Element 2, Preset B
   └─> Select World, Preset C
   └─> Configure composition
   └─> Generate final scene

6. Repeat step 5 for multiple scenes
   └─> Use same elements with different presets
   └─> Build complete story/sequence
```

### Storage Strategy

**LocalStorage (MVP):**
```javascript
// Store templates
localStorage.setItem('workflow_templates', JSON.stringify(templates));

// Store presets
localStorage.setItem('workflow_presets', JSON.stringify(presets));

// Store elements
localStorage.setItem('elements_library', JSON.stringify(elements));

// Store scenes
localStorage.setItem('scenes', JSON.stringify(scenes));
```

**Cloud Storage (Post-MVP):**
```
Database Tables:
├─ workflow_templates
├─ workflow_presets
├─ elements
├─ scenes
└─ user_data

Cloud Storage:
├─ reference_images/
├─ generated_images/
└─ scene_outputs/
```

### API Endpoints Needed

```typescript
// Template Management
POST   /api/templates/create
GET    /api/templates/:id
PUT    /api/templates/:id
DELETE /api/templates/:id
GET    /api/templates/list

// Preset Management
POST   /api/presets/create
GET    /api/presets/:id
PUT    /api/presets/:id
DELETE /api/presets/:id
GET    /api/presets/by-template/:template_id

// Element Library
POST   /api/elements/create
GET    /api/elements/:id
PUT    /api/elements/:id
DELETE /api/elements/:id
GET    /api/elements/list
GET    /api/elements/by-category/:category

// Scene Composition
POST   /api/scenes/compose  // Generate scene from elements
GET    /api/scenes/:id
PUT    /api/scenes/:id
DELETE /api/scenes/:id
GET    /api/scenes/list

// Workflow Execution
POST   /api/workflow/execute  // Execute template with parameters
POST   /api/workflow/generate-preset  // Generate and save preset
```

---

## Summary

Banana Flow's workflow system enables:

✅ **Reusable Templates** - Build once, customize forever
✅ **Preset Library** - Save multiple configurations per workflow
✅ **Character States** - Manage age, outfits, poses systematically
✅ **Cross-Workflow Composition** - Combine results from different workflows
✅ **Multi-Character Scenes** - Full control over multiple elements
✅ **Element Blending** - AI-powered harmonization of different sources
✅ **Story Building** - Consistent characters across unlimited scenes

**Key Innovation:**
> Workflows aren't just generation pipelines - they're **stateful, reusable, composable building blocks** for creating consistent visual narratives.

---

*Last Updated: 2025-11-07*
*Document Type: Technical Specification*
*Status: Draft - MVP Design Phase*
