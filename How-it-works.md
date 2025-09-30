# Pipeline Overview Documentation

## Introduction

The Pipeliner system provides a collection of LLM-powered pipelines that orchestrate conversations between AI agents in various configurations. Each pipeline type serves a specific purpose and creates unique conversational dynamics, from simple single-agent interactions to complex multi-agent panels with moderation.

## Architecture Overview

All pipelines share a common architecture:

1. **Agent Loading**: Agents are loaded dynamically from the `agents/` directory using the `agentLoader.service.js`
2. **API Communication**: All LLM calls go through the Everest API service (`everest.service.js`)
3. **Pipeline Data Management**: Each pipeline creates and manages structured data about execution (`pipelineData.js`)
4. **Cost Tracking**: API costs are tracked and reported (`pipelineCost.js`)
5. **File Generation**: Results are saved to timestamped directories in `output/`

## Pipeline Types

### 1. Simple Chat Pipeline (`simpleChatPipeline.js`)

**Purpose**: Basic single-agent conversation for simple requests

**Configuration**:
- **Agents**: 1 conversation agent
- **Interactions**: Single request-response
- **Use Case**: Quick content generation, simple queries

**Parameters**:
- `customMessage` (optional): Custom message to send (defaults to requesting a penguin poem)

**Output**: Single response from the agent

**Example Use**:
```javascript
simpleChatPipeline("Write a haiku about coding")
```

---

### 2. Dialogue Pipeline (`dialoguePipeline.js`)

**Purpose**: Two-agent dialogue exploring a topic through iterative conversation

**Configuration**:
- **Agents**: 2 dialogue agents + 1 summary agent
- **Interactions**: Configurable iterations (default: 3)
- **Use Case**: Exploring topics from multiple perspectives, generating debates

**Parameters**:
- `sourceText` (required): Source material for discussion
- `discussionPrompt` (required): Prompt to guide the discussion
- `iterations` (optional): Number of dialogue rounds (1-10, default: 3)
- `summaryFocus` (optional): Focus for the summary generation

**Conversation Flow**:
1. Agent 1 initial response to source + prompt
2. Agent 2 responds
3. Agent 1 follow-up
4. (Repeat for specified iterations)
5. Summary agent synthesizes the conversation

**Output Structure**:
```
output/dialogue/YY_MM_DD_HH_MM_SS_ID/
├── conversation.md    # Full conversation transcript
├── summary.md         # Summary of key points
└── data.json         # Raw data and metadata
```

---

### 3. Facilitated Dialogue Pipeline (`facilitatedDialoguePipeline.js`)

**Purpose**: Enhanced dialogue with optional facilitator intervention to prevent agreement bias and improve discussion quality

**Configuration**:
- **Agents**: 2 dialogue agents + 1 facilitator + 1 summary agent
- **Interactions**: Configurable iterations (default: 4, should be even when facilitator enabled)
- **Use Case**: Deep explorations requiring moderation, preventing echo chambers

**Parameters**:
- `sourceText` (required): Source material for discussion
- `discussionPrompt` (required): Prompt to guide the discussion
- `iterations` (optional): Number of dialogue rounds (1-10, default: 4)
- `summaryFocus` (optional): Focus for the summary generation
- `facilitatorEnabled` (optional): Enable facilitator interventions (default: false)

**Facilitator Logic**:
- Intervenes at even iterations (2, 4, 6, etc.)
- Provides guidance to improve discussion quality
- Challenges assumptions and prevents agreement bias
- Encourages exploration of different viewpoints

**Output Structure**:
```
output/dialogue/YY_MM_DD_HH_MM_SS_ID_facilitated/
├── conversation.md    # Full conversation with facilitator notes
├── summary.md         # Enhanced summary
└── data.json         # Includes facilitator intervention data
```

---

### 4. Moderated Panel Pipeline (`moderatedPanelPipeline.js`)

**Purpose**: Multi-agent panel discussion with active moderation and speaker selection

**Configuration**:
- **Agents**: 1 moderator + 3 panel members + 1 summary agent
- **Interactions**: Configurable (2-15, default: 4)
- **Use Case**: Expert panels, diverse perspectives, structured discussions

**Parameters**:
- `sourceText` (required): Source material for discussion
- `discussionSubject` (required): Subject of the panel discussion
- `panelInteractions` (optional): Number of panel member interactions (2-15, default: 4)
- `summaryFocus` (optional): Focus for the summary generation
- `panelType` (optional): Type of panel (discussion/security/techreview, default: discussion)

**Panel Types & Roles**:

**Discussion Panel** (default):
- **Challenger**: Questions assumptions, plays devil's advocate
- **Analyst**: Provides data-driven insights, systematic analysis
- **Explorer**: Creative solutions, out-of-box thinking

**Security Panel**:
- **Offensive**: Attack vectors, vulnerability assessment
- **Defensive**: Protection strategies, mitigation
- **Risk**: Risk assessment, compliance considerations

**Tech Review Panel**:
- **Architect**: System design, scalability
- **Performance**: Optimization, efficiency
- **Innovation**: Emerging technologies, future-proofing

**Moderator Responsibilities**:
- Selects next speaker strategically
- Provides speaking prompts
- Ensures balanced participation
- Guides discussion flow
- Makes transitions between speakers

**Conversation Flow**:
1. Moderator setup and first speaker selection
2. For each interaction:
   - Panel member speaks (counts toward limit)
   - Moderator selects next speaker (doesn't count)
3. Summary generation

**Output Structure**:
```
output/panel/YY_MM_DD_HH_MM_SS_panelType_ID/
├── conversation.md    # Full panel discussion
├── summary.md         # Panel summary
├── moderator_decisions.json  # Speaker selection log
└── data.json         # Complete metadata
```

---

### 5. Content Waterfall Pipeline (`contentWaterfallPipeline.js`)

**Purpose**: Progressive content transformation from analysis to multiple content formats

**Configuration**:
- **Agents**: 1 content analyzer + 1 LinkedIn creator + 1 Reels creator + 1 summary agent
- **Interactions**: Sequential waterfall (3 stages)
- **Use Case**: Content repurposing, multi-platform content creation

**Parameters**:
- `sourceText` (required): Source material to transform
- `customFocus` (optional): Specific focus for content creation
- `outputFormat` (optional): Output format preferences

**Waterfall Stages**:
1. **Analysis Stage**: Extract key topics, insights, and angles
2. **LinkedIn Stage**: Create professional posts from topics
3. **Reels Stage**: Transform posts into video concepts

**Content Flow**:
```
Source Material
    ↓
Topic Extraction (3-5 topics)
    ↓
LinkedIn Posts (1 per topic)
    ↓
Reels Concepts (1 per post)
    ↓
Comprehensive Summary
```

**Output Structure**:
```
output/waterfall/YY_MM_DD_HH_MM_SS_ID/
├── topic_extractions.md      # Analyzed topics and insights
├── linkedin_posts/           # Individual LinkedIn posts
│   ├── post_1_[topic].md
│   ├── post_2_[topic].md
│   └── ...
├── reels_concepts/          # Reels/Shorts concepts
│   ├── concept_1_[type].md
│   ├── concept_2_[type].md
│   └── ...
├── summary.md               # Complete content summary
└── data.json               # Technical metadata
```

**LinkedIn Post Structure**:
- Title and approach
- Main content with hook
- Hashtags and CTA
- Target audience
- Engagement strategy

**Reels Concept Structure**:
- Hook (first 3 seconds)
- Script with timing
- Visual suggestions
- Text overlays
- Production notes

---

## Pipeline Selection Guide

### When to Use Each Pipeline

| Pipeline | Best For | Not Ideal For |
|----------|----------|---------------|
| **Simple Chat** | Quick generations, single responses | Complex discussions, multiple viewpoints |
| **Dialogue** | Exploring topics, debates, contrasts | Single perspective content, quick answers |
| **Facilitated Dialogue** | Deep analysis, preventing bias | Quick explorations, simple topics |
| **Moderated Panel** | Expert discussions, diverse views | Simple topics, quick content |
| **Content Waterfall** | Content repurposing, multi-platform | Single-format content, discussions |

### Complexity vs Output

```
Simple Chat      ●────────────── Low complexity, single output
Dialogue         ●●●──────────── Medium complexity, conversation + summary
Facilitated      ●●●●─────────── High complexity, enhanced dialogue
Moderated Panel  ●●●●●────────── Very high complexity, structured discussion
Content Waterfall ●●●●────────── High complexity, multiple formats
```

## Common Configuration Patterns

### Basic Discussion
```javascript
{
  sourceText: "Your content here",
  discussionPrompt: "Explore the implications of...",
  iterations: 3
}
```

### Deep Analysis with Facilitation
```javascript
{
  sourceText: "Complex topic material",
  discussionPrompt: "Analyze from multiple angles...",
  iterations: 6,
  facilitatorEnabled: true,
  summaryFocus: "Key disagreements and consensus points"
}
```

### Expert Panel Discussion
```javascript
{
  sourceText: "Technical documentation",
  discussionSubject: "System architecture review",
  panelType: "techreview",
  panelInteractions: 8,
  summaryFocus: "Recommendations and action items"
}
```

### Content Creation Pipeline
```javascript
{
  sourceText: "Blog post or article",
  customFocus: "Professional insights for tech leaders",
  outputFormat: "linkedin-optimized"
}
```

## Cost Considerations

Each pipeline has different cost implications based on:
- Number of agents involved
- Number of interactions/iterations
- Length of generated content

Approximate API calls per pipeline:
- **Simple Chat**: 1 call
- **Dialogue**: 2×iterations + 1 summary
- **Facilitated Dialogue**: 2×iterations + facilitator interventions + 1 summary
- **Moderated Panel**: 2×interactions + 1 summary
- **Content Waterfall**: 4 calls (analyze + linkedin + reels + summary)

## NostrMQ Integration (Soon to be deprecated for Context VM)

Pipelines can be executed via NostrMQ for distributed processing:

### Supported Pipelines
- ✅ Dialogue Pipeline
- ✅ Facilitated Dialogue Pipeline
- ✅ Moderated Panel Pipeline
- ✅ Content Waterfall Pipeline

### NostrMQ Execution Interface
Each NostrMQ-enabled pipeline exports:
- `executeViaNostrMQ(parameters, jobLogger)`: Execution function
- `pipelineInfo`: Metadata about parameters and capabilities

## File Output Structure

All pipelines generate timestamped output directories:

```
output/
├── dialogue/          # Dialogue pipelines
├── panel/            # Panel discussions
├── waterfall/        # Content waterfall
└── simple/           # Simple chat outputs
```

Each output includes:
- **Markdown files**: Human-readable content
- **JSON files**: Structured data and metadata
- **Cost summaries**: API usage and costs
- **Timestamps**: Full execution tracking

## Performance Monitoring

The system includes performance monitoring for:
- Agent loading times
- API call durations
- Pipeline execution times
- Panel-type specific metrics

Access via `performanceMonitor` service for optimization insights.

## Best Practices

1. **Choose the Right Pipeline**: Match complexity to your needs
2. **Configure Iterations Wisely**: More isn't always better
3. **Use Facilitators for Deep Dives**: Prevents echo chambers
4. **Leverage Panel Types**: Match expertise to content
5. **Monitor Costs**: Track API usage via cost summaries
6. **Review Output Structure**: Understand where files are saved
7. **Customize Prompts**: Tailor discussion prompts for better results
8. **Use Summary Focus**: Guide final synthesis direction
