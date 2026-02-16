# ORT Cloud: Ontological Relational Taxonomy System

A comprehensive interactive visualization mapping the systems thinking relationships between emotions, values, cognitive frameworks, and linguistic-cultural contexts across multiple scales of human experience.

## 🌟 Overview

The ORT Cloud represents a cross-lingual affective ontology with semantic navigation, overlaying:
- **8 Primary Emotions** (Plutchik's wheel)
- **10 Core Values** (Schwartz values + moral foundations)
- **12 Cognitive Frameworks** (systems thinking, metacognition, dialectical reasoning)
- **7 System Levels** (individual → universal)
- **4 Linguistic Families** (Germanic, Slavic, Romance, Hellenic)

All connected through **120+ relationship mappings** including opposites, supports, conflicts, enables, shapes, and cultural colorings.

## 🎯 Key Features

### Multi-Layer Ontology
- **Emotions Layer**: Valence-arousal-dominance coordinates with intensity gradients
- **Values Layer**: Universal human values with conflict/support relationships
- **Cognition Layer**: Meta-cognitive frameworks that shape emotional experience
- **Systems Layer**: Scale-dependent context from individual to universal
- **Linguistic Layer**: Cross-cultural semantic variations

### Interactive Visualization
- Force-directed graph layout with physics simulation
- Real-time pan, zoom, and drag interactions
- Toggle layers on/off to focus analysis
- Click nodes for detailed relationship exploration
- Multi-language support (EN, PL, ES, FR, DE, EL)

### Relationship Types
- **Opposite**: Polar emotion pairs (joy-sadness)
- **Supports**: Emotion-value reinforcement (trust→benevolence)
- **Conflicts**: Value tensions (autonomy-conformity)
- **Enables**: Cognition-emotion pathways (metacognition→joy)
- **Shapes**: Cognition-value formation (systems thinking→universalism)
- **Contextualizes**: System-emotion framing
- **Culturally Colors**: Linguistic-emotion nuance

## 📁 Project Structure

```
ort-cloud-project/
├── affective-ontology-explorer.html  # Main emotion wheel visualization
├── ort-cloud-systems.html            # Systems thinking graph
├── README.md                          # This file
├── LICENSE                            # License information
├── docs/
│   ├── ARCHITECTURE.md               # Technical architecture
│   ├── DATA_MODEL.md                 # Ontology data structure
│   └── API_REFERENCE.md              # If adding backend
└── data/
    ├── ontology-schema.json          # JSON-LD schema
    └── relationships.json            # Edge mappings
```

## 🚀 Quick Start

### Option 1: Direct File Usage
1. Download the HTML files
2. Open `ort-cloud-systems.html` in a modern web browser
3. No server required - runs entirely client-side

### Option 2: Local Server (Recommended for Development)
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server -p 8000

# Then open: http://localhost:8000/ort-cloud-systems.html
```

### Option 3: Deploy to Static Hosting

#### GitHub Pages
```bash
# Create repository
git init
git add .
git commit -m "Initial commit: ORT Cloud System"
git branch -M main
git remote add origin https://github.com/konradpab/ort-cloud.git
git push -u origin main

# Enable GitHub Pages in repository settings
# Select: Settings → Pages → Source: main branch
# Site will be live at: https://konradpab.github.io/ort-cloud/
```

#### Netlify
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod

# Or drag-and-drop folder to: https://app.netlify.com/drop
```

#### Vercel
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

#### Cloudflare Pages
1. Push to GitHub
2. Connect repository at: https://pages.cloudflare.com/
3. Build settings: None (static HTML)
4. Deploy

## 📖 Usage Guide

### Navigation
- **🖱️ Click**: Select node to view relationships
- **⌘ Drag**: Pan around canvas
- **🔍 Scroll**: Zoom in/out
- **Drag nodes**: Reposition manually (physics will stabilize)

### Layer Controls
Toggle layers on/off to focus your analysis:
- 🔵 **Emotions**: Core affective states
- 🟣 **Values**: Human value systems
- 🔴 **Cognition**: Thinking frameworks
- 🟢 **Systems**: Scale levels
- 🟠 **Linguistic**: Language families

### Language Selection
Switch between 6 languages:
- 🇬🇧 English (Germanic)
- 🇵🇱 Polski (Slavic)
- 🇪🇸 Español (Romance)
- 🇫🇷 Français (Romance)
- 🇩🇪 Deutsch (Germanic)
- 🇬🇷 Ελληνικά (Hellenic)

### Dimension Views
Select primary dimension mapping:
- **Valence × Arousal**: Affective space (Russell's circumplex)
- **System × Complexity**: Scale-dependent emergence
- **Social × Temporal**: Orientation dimensions
- **Semantic Distance**: Conceptual similarity

## 🔬 Research Applications

### Psychology & Affective Science
- Cross-cultural emotion research
- Emotion regulation strategies
- Affective-cognitive interaction studies

### Linguistics & Semantics
- Semantic field theory
- Cross-linguistic emotion concepts
- Translation equivalence analysis

### Systems Science
- Multi-scale psychological phenomena
- Emergence in social systems
- Complexity in human experience

### Philosophy & Ethics
- Value-emotion relationships
- Moral psychology
- Cultural variation in normative frameworks

### Education & Training
- Emotional intelligence development
- Cross-cultural competence
- Systems thinking pedagogy

## 📊 Data Model

### Node Structure
```json
{
  "id": "emotion:joy",
  "type": "emotion",
  "layer": "emotions",
  "label": {
    "en": "Joy",
    "pl": "Radość",
    "es": "Alegría"
  },
  "coordinates": {
    "valence": 0.8,
    "arousal": 0.6,
    "dominance": 0.5
  },
  "systemLevel": "individual",
  "color": "#FFD700"
}
```

### Edge Structure
```json
{
  "source": "emotion:joy",
  "target": "value:hedonism",
  "weight": 0.9,
  "type": "supports",
  "bidirectional": false
}
```

## 🛠️ Customization

### Adding New Nodes
Edit the `ortData` object in the HTML file:

```javascript
ortData.emotions.gratitude = {
  id: "emotion:gratitude",
  type: "emotion",
  layer: "emotions",
  label: { en: "Gratitude", pl: "Wdzięczność", ... },
  coordinates: { valence: 0.7, arousal: 0.4, dominance: 0.3 },
  systemLevel: "interpersonal",
  color: "#FFB6C1"
};
```

### Adding New Relationships
Add to the `relationships` object:

```javascript
relationships.supports.push({
  source: "emotion:gratitude",
  target: "value:benevolence",
  weight: 0.8,
  type: "supports"
});
```

### Styling
Modify CSS variables in the `<style>` section:

```css
:root {
  --accent-emotion: #6366f1;  /* Change primary color */
  --bg-primary: #0a0e27;      /* Change background */
}
```

## 📚 Theoretical Foundations

### Emotion Theory
- **Plutchik's Wheel**: 8 primary emotions with intensity and opposites
- **Russell's Circumplex**: Valence-arousal dimensional model
- **Ekman's Basic Emotions**: Universal facial expressions

### Value Theory
- **Schwartz's Values**: 10 universal human values
- **Moral Foundations**: Care, fairness, loyalty, authority, sanctity

### Systems Theory
- **Bronfenbrenner's Ecology**: Nested system levels
- **Emergence**: Properties arising from interaction
- **Complexity Science**: Non-linear dynamics

### Linguistic Theory
- **Sapir-Whorf**: Language shapes thought
- **Semantic Fields**: Conceptual organization
- **Translation Theory**: Equivalence and cultural specificity

## 🤝 Contributing

Contributions welcome! Areas for development:

### Data Expansion
- [ ] Add more emotions (secondary, tertiary)
- [ ] Expand to more languages (Arabic, Mandarin, Hindi, etc.)
- [ ] Include cultural display rules
- [ ] Add temporal dynamics (how relationships change)

### Features
- [ ] Time-series animation of relationship strength
- [ ] Comparative cultural analysis tool
- [ ] Export to Cytoscape/Gephi format
- [ ] API backend for collaborative editing
- [ ] Machine learning for semantic distance

### Research Integration
- [ ] Connect to existing emotion databases (ANEW, EmoLex)
- [ ] Link to neuroscience findings
- [ ] Integrate with text corpora for frequency data
- [ ] Add citation system for claims

## 📄 Citation

If you use this in research, please cite:

```bibtex
@software{ort_cloud_2026,
  title = {ORT Cloud: Ontological Relational Taxonomy System},
  author = {[Konrad Pabianczyk]},
  year = {2026},
  url = {https://github.com/konradpab/ort-cloud},
  note = {Cross-lingual affective ontology visualization}
}
```

## 📜 License

This project is licensed under the MIT License - see LICENSE file for details.

## 🙏 Acknowledgments

### Theoretical Sources
- Robert Plutchik - Psychoevolutionary Theory of Emotion
- Shalom Schwartz - Theory of Basic Human Values
- James Russell - Circumplex Model of Affect
- Paul Ekman - Universal Emotions Research

### Technical Inspiration
- D3.js force-directed graph layouts
- Three.js for 3D potential
- Observable notebooks for interactive viz

## 📞 Contact

- **GitHub**: [https://github.com/konradpab]
- **Email**: [konradjpab@gmail.com]
- **Website**: [https://konradpab.github.io/]
- **Twitter**: [https://twitter.com/konradpab]

## 🗺️ Roadmap

### Phase 1 (Current)
- ✅ Core ontology with 5 layers
- ✅ Interactive force-directed visualization
- ✅ 6-language support
- ✅ Relationship type filtering

### Phase 2 (Next)
- [ ] Backend API (GraphQL/REST)
- [ ] User authentication
- [ ] Collaborative editing
- [ ] Version control for ontology
- [ ] Advanced search/filtering

### Phase 3 (Future)
- [ ] 3D immersive visualization (VR/AR)
- [ ] Machine learning integration
- [ ] Real-time corpus analysis
- [ ] Mobile app (React Native)
- [ ] Academic publication

## 🔗 Related Resources

- [Plutchik's Wheel](https://en.wikipedia.org/wiki/Robert_Plutchik#Plutchik's_wheel_of_emotions)
- [Schwartz Value Survey](https://www.midss.org/content/schwartz-value-survey-svs)
- [Affective Norms (ANEW)](https://csea.phhp.ufl.edu/media.html)
- [Systems Thinking Resources](https://thesystemsthinker.com/)
- [Semantic Web / JSON-LD](https://json-ld.org/)

---

**Built with**: Vanilla JavaScript, HTML5 Canvas, Physics Simulation, Love for Systems Thinking 💜

**Status**: Active Development | Version 1.0.0 | Last Updated: 2026-02-16
