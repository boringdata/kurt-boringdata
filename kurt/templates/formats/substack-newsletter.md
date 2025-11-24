# Substack Newsletter Template

## Overview
- **Purpose:** Publish newsletters to Substack - thought leadership, updates, essays, curated content
- **Length:** 800-2500 words (Substack readers expect substantial content)
- **Platform:** Substack (supports free, paid, and founding member tiers)
- **Success metrics:** Open rate, read rate, subscriber growth, comments, shares

---

## Style Guidelines

**[CUSTOMIZATION NEEDED - Complete this section once using instructions at bottom]**

**Subject Line:**
- Pattern: [direct / curiosity / question / list]
- Examples: "[subject 1]", "[subject 2]"

**Opening:**
- Style: [hook / personal anecdote / bold statement / question]
- Example: "[paste actual opening]"

**Structure:**
- Format: [essay / sections / numbered list / Q&A]
- Paragraph length: [short / medium / long]
- Use of subheadings: [frequent / minimal / none]

**Tone:**
- Formality: [1-10 scale]
- Voice: [first person / we / you-focused]
- Personality: [authoritative / conversational / provocative / warm]

**DO/DON'T Examples (from their actual newsletters):**

**DO:** "[Copy 2-3 sentences that exemplify their style]"

**DON'T:** "[Contrasting example of what they avoid]"
- Reason: [why they avoid this]

**DO:** "[Another good example]"

**DON'T:** "[Another contrasting example]"
- Reason: [why they avoid this]

**Visual Elements:**
- Images: [frequent / occasional / none]
- Pull quotes: [yes / no]
- Embedded media: [videos / podcasts / tweets]

**CTAs:**
- Subscribe prompt style: "[their actual CTA]"
- Share prompt style: "[their actual CTA]"
- Paid tier upsell: [yes / no] - "[their approach]"

**Closing:**
- Style: [summary / call to action / teaser / personal sign-off]
- Example: "[copy closing]"

---

## Research Requirements

**Types of information needed for Substack newsletters:**

1. **Core topic research** - Primary subject matter
   - Find: `kurt content search "[topic]"`
   - Search Perplexity: `kurt integrations research search --query "[topic] insights trends"`
   - Or provide: Notes, research, articles on the topic

2. **Supporting data/examples** - Statistics, case studies, examples
   - Find: `kurt content list --with-entity "Topic:[topic]"`
   - Or provide: Reports, studies, real-world examples

3. **Audience context** - What subscribers care about
   - Find: Previous newsletter comments and engagement
   - Or provide: Subscriber feedback, common questions

**For advanced discovery/analysis**, see `.claude/instructions/find-sources.md`

---

## Source Requirements

**Before writing, gather these sources (documented in frontmatter):**

**Topic research:**
```bash
# Search for relevant content
kurt content search "[topic-keyword]"

# Check existing newsletters for continuity
kurt content list --platform substack
```

**Previous newsletters (for style consistency):**
```bash
# Get recent newsletters
kurt content list --platform substack --limit 5
```

**If insufficient sources: Ask user for topic details, key points, or reference materials**

---

## Structure

```markdown
---
project: project-name
document: newsletter-YYYY-MM-DD
format_template: /kurt/templates/formats/substack-newsletter.md
created: YYYY-MM-DD
status: outline
platform: substack
audience: everyone | paid | founding

sources:
  - path: /sources/research/topic-research.md
    purpose: "core topic information"
  - path: /sources/substack/previous-newsletter.md
    purpose: "style reference and continuity"

outline:
  opening:
    sources: []
    purpose: "hook and context"
  section-1:
    sources: [/sources/research/topic-research.md]
    purpose: "main argument or insight"
  section-2:
    sources: [/sources/research/supporting-data.md]
    purpose: "evidence and examples"
  closing:
    sources: []
    purpose: "synthesis and call to action"
---

# [Compelling headline that delivers on subject line promise]

[Opening hook - 1-2 paragraphs that pull reader in]

[Context or setup - why this matters now]

---

## [Section 1: Core Insight]

[Main argument, idea, or observation]

[Supporting detail or example]

[Development of the idea]

---

## [Section 2: Evidence/Examples]

[Data, case studies, or real-world examples]

[Analysis of what this means]

[Connect back to main thesis]

---

## [Section 3: Implications/Applications]

[What readers should do with this information]

[Practical takeaways]

[Forward-looking perspective]

---

## [Closing]

[Synthesis of key points]

[Call to action or thought-provoking question]

[Personal sign-off matching newsletter style]

---

[Optional: Subscriber CTA]
*If you found this valuable, consider sharing with a friend or colleague.*

[Optional: Paid tier upsell if applicable]
```

---

## Workflow: Outline to Draft

**Create:** `projects/<project>/drafts/newsletter-YYYY-MM-DD.md`

**Step 1: YAML frontmatter + outline**
- Define topic and angle
- Map sources to sections
- Set audience tier (everyone/paid/founding)
- Set status: `outline`

**Step 2: Write newsletter below frontmatter**
- Update status to `draft`
- Focus on one clear idea or argument
- Write in the publication's established voice
- Keep paragraphs scannable
- Reference sources: `<!-- Source: /path -->`

**Step 3: Add Substack-specific elements**
- Subscriber CTAs where appropriate
- Share prompts
- Paid tier upsells (if applicable)
- Preview text for email (first ~100 chars matter)

**Step 4: Review**
- Read aloud for flow
- Check subject line is compelling
- Verify opening hooks within first 2 sentences
- Confirm consistent with previous newsletters

---

## Publishing to Substack

**After draft is complete:**

```bash
# Publish as draft to Substack
kurt integrations cms publish \
  --file projects/<project>/drafts/newsletter-YYYY-MM-DD.md \
  --platform substack \
  --content-type newsletter

# With audience restriction
kurt integrations cms publish \
  --file projects/<project>/drafts/newsletter-YYYY-MM-DD.md \
  --platform substack \
  --content-type newsletter \
  --audience paid
```

**IMPORTANT:** This creates a draft in Substack. You must:
1. Review in Substack editor
2. Add images, embeds, or formatting as needed
3. Preview email version
4. Schedule or publish manually

---

## Customizing This Template (One-Time Setup)

**When to customize:** First time writing for this Substack publication

**Goal:** Fill in "[CUSTOMIZATION NEEDED]" section with publication's style

### Step 1: Find Publication's Past Newsletters

**Import from Substack:**
```bash
# Check if Substack is configured
kurt integrations cms status --platform substack

# If not configured
kurt integrations cms onboard --platform substack

# Import newsletters
kurt content map cms --platform substack --instance {publication-slug}
kurt content fetch --with-status NOT_FETCHED --limit 10
```

**Or ask user:**
"I need 3-5 example newsletters from your Substack. Can you:
- Provide the publication URL (e.g., yourname.substack.com)
- Forward recent newsletters
- Paste newsletter content directly"

### Step 2: Select 3-5 Examples

**From imported content:**
```bash
kurt content list --platform substack --limit 5
```

**Analyze the most engaged posts (highest comments, shares)**

**Maximum: 5 examples**

### Step 3: Analyze Examples

**For each newsletter, note:**

**Subject lines:**
- What pattern? (direct, curiosity gap, question, list)
- Copy 3-5 actual subject lines
- Note open rates if available

**Opening:**
- How do they hook? (anecdote, bold claim, question, scene)
- How personal vs. topical?
- Copy 2-3 openings

**Structure:**
- Essay style or sectioned?
- How long are paragraphs?
- Do they use subheadings?
- How do they transition?

**Tone:**
- Formality 1-10
- First person "I" or more detached?
- Authoritative, conversational, provocative, warm?

**DO/DON'T Examples:**
- Copy 2-3 sentences showing best writing
- Write contrasting examples
- Note why they avoid certain patterns

**Visual elements:**
- Do they use images? How often?
- Pull quotes, blockquotes?
- Embedded tweets, videos, podcasts?

**CTAs:**
- How do they ask for shares?
- How do they prompt subscriptions?
- Do they upsell paid tier? How?

**Closing:**
- Summary, CTA, teaser, or personal?
- Copy closing style

### Step 4: Update Style Guidelines Section

**Edit this template file and replace "[CUSTOMIZATION NEEDED]" with findings**

**Save the updated template file**

### Troubleshooting

**Can't access Substack?**
- Ask user: "I need your Substack publication URL to import newsletters"
- Or: "Can you paste 3-5 recent newsletters?"

**New publication with few posts?**
- Analyze what exists
- Ask user: "What style do you want? I can suggest based on similar publications"

**Multiple writers with different styles?**
- Ask user: "Whose voice should we match?"
- Or: "Which posts best represent the target voice?"

---

## Substack-Specific Features

**Audience Tiers:**
- `everyone` - All subscribers (free + paid)
- `paid` - Paid subscribers only
- `founding` - Founding members only

**Content Types:**
- `newsletter` - Standard email post
- `podcast_note` - Companion to podcast episode
- `thread` - Short-form, Twitter-like posts

**Email Preview:**
- First ~100 characters appear in inbox preview
- Make opening compelling and clear

**Web vs. Email:**
- Some readers view on web, others in email
- Test both views before publishing
- Images may display differently
