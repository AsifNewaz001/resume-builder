# Dynamic Resume & Cover Letter Builder - Technical Specification

## 1. Overview

Transform the static resume and cover letter templates into dynamic, user-configurable applications that accept JSON input and generate customized, PDF-ready documents with the same premium glassmorphism design.

## 2. Project Goals

- **User Input**: Accept structured data via JSON configuration
- **Dynamic Rendering**: Generate resume/cover letter based on input data
- **Live Preview**: Real-time preview as users edit configuration
- **PDF Export**: Download customized documents as A4 PDFs
- **Reusability**: Save and load configurations for different applications
- **Consistency**: Maintain premium dark glassmorphism design
- **Simplicity**: Zero build tools, pure HTML/CSS/JavaScript

## 3. Architecture

### 3.1 Project Structure

```
resume-cover-letter-builder/
├── index.html                  # Landing page with project selector
├── resume/
│   ├── builder.html           # Resume builder with editor + preview
│   ├── template.html          # Resume template (iframe preview)
│   └── data-schema.json       # JSON schema for resume data
├── cover-letter/
│   ├── builder.html           # Cover letter builder with editor + preview
│   ├── template.html          # Cover letter template (iframe preview)
│   └── data-schema.json       # JSON schema for cover letter data
├── shared/
│   ├── styles.css             # Shared glassmorphism styles
│   ├── editor.js              # JSON editor component
│   ├── renderer.js            # Template rendering engine
│   └── pdf-export.js          # PDF generation logic
├── configs/
│   ├── default-resume.json    # Default resume configuration
│   └── default-cover.json     # Default cover letter configuration
├── examples/
│   ├── resume-example-1.json  # Example resume (Tech PM)
│   ├── resume-example-2.json  # Example resume (Software Engineer)
│   └── cover-example-1.json   # Example cover letter
├── SPEC.md                     # This file
└── README.md                   # User documentation
```

### 3.2 Technology Stack

- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Editor**: CodeMirror or Monaco Editor (CDN)
- **Validation**: JSON Schema validation
- **PDF**: Browser's native print-to-PDF
- **Storage**: LocalStorage for saving configurations
- **No Build Tools**: Everything runs in the browser

## 4. Data Model

### 4.1 Resume Data Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["personal", "experience"],
  "properties": {
    "personal": {
      "type": "object",
      "required": ["name", "title", "email"],
      "properties": {
        "name": { "type": "string" },
        "title": { "type": "string" },
        "email": { "type": "string", "format": "email" },
        "phone": { "type": "string" },
        "location": { "type": "string" },
        "linkedin": { "type": "string", "format": "uri" },
        "summary": { "type": "string" }
      }
    },
    "skills": {
      "type": "object",
      "properties": {
        "proficient": {
          "type": "array",
          "items": { "type": "string" }
        },
        "familiar": {
          "type": "array",
          "items": { "type": "string" }
        },
        "familiarDisclaimer": { "type": "string" }
      }
    },
    "strengths": {
      "type": "array",
      "items": { "type": "string" }
    },
    "domain": {
      "type": "array",
      "items": { "type": "string" }
    },
    "experience": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["title", "company", "startDate", "bullets"],
        "properties": {
          "title": { "type": "string" },
          "company": { "type": "string" },
          "startDate": { "type": "string" },
          "endDate": { "type": "string" },
          "bullets": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["label", "description"],
              "properties": {
                "label": { "type": "string" },
                "description": { "type": "string" }
              }
            }
          }
        }
      }
    },
    "education": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["institution", "degree"],
        "properties": {
          "institution": { "type": "string" },
          "degree": { "type": "string" },
          "details": { "type": "string" },
          "year": { "type": "string" }
        }
      }
    },
    "theme": {
      "type": "object",
      "properties": {
        "accentColor": { "type": "string", "pattern": "^#[0-9A-Fa-f]{6}$" },
        "fontFamily": { "type": "string" }
      }
    }
  }
}
```

### 4.2 Cover Letter Data Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["personal", "recipient", "body"],
  "properties": {
    "personal": {
      "type": "object",
      "required": ["name", "title", "email"],
      "properties": {
        "name": { "type": "string" },
        "title": { "type": "string" },
        "email": { "type": "string", "format": "email" },
        "phone": { "type": "string" },
        "linkedin": { "type": "string", "format": "uri" }
      }
    },
    "date": { "type": "string" },
    "location": { "type": "string" },
    "recipient": {
      "type": "object",
      "required": ["name"],
      "properties": {
        "name": { "type": "string" },
        "title": { "type": "string" },
        "company": { "type": "string" },
        "address": { "type": "string" }
      }
    },
    "salutation": { "type": "string" },
    "body": {
      "type": "object",
      "required": ["paragraphs"],
      "properties": {
        "paragraphs": {
          "type": "array",
          "items": { "type": "string" }
        }
      }
    },
    "closing": {
      "type": "object",
      "properties": {
        "phrase": { "type": "string" },
        "signature": { "type": "string" }
      }
    },
    "theme": {
      "type": "object",
      "properties": {
        "accentColor": { "type": "string", "pattern": "^#[0-9A-Fa-f]{6}$" },
        "fontFamily": { "type": "string" }
      }
    }
  }
}
```

## 5. User Interface Design

### 5.1 Landing Page (index.html)

**Layout**: Split-screen hero section

**Left Side**:
- Project title and description
- "Create Resume" button
- "Create Cover Letter" button
- "Load Configuration" button
- Feature highlights

**Right Side**:
- Animated preview showcase
- Example configurations
- Quick start guide

### 5.2 Builder Interface (Split View)

**Layout**: Two-column responsive layout

```
┌─────────────────────────────────────────────────────┐
│  Header: [Logo] [Save] [Load] [Export PDF] [Help]  │
├──────────────────┬──────────────────────────────────┤
│                  │                                  │
│   JSON EDITOR    │       LIVE PREVIEW              │
│   (Left 40%)     │       (Right 60%)               │
│                  │                                  │
│  - Line numbers  │   - Real-time rendering         │
│  - Syntax        │   - Exact PDF appearance        │
│    highlighting  │   - Glassmorphism preview       │
│  - Auto-complete │   - Scroll sync                 │
│  - Validation    │                                  │
│  - Error markers │                                  │
│                  │                                  │
│  [Schema Docs]   │   [Download PDF]                │
│  [Examples ▼]    │                                  │
│                  │                                  │
└──────────────────┴──────────────────────────────────┘
```

**Features**:
- Resizable split pane
- Tab switching between Resume/Cover Letter
- Mobile: Stacked layout with toggle

### 5.3 Editor Features

**JSON Editor (Left Panel)**:
- Syntax highlighting (JSON)
- Line numbers
- Auto-indentation
- Bracket matching
- Real-time validation
- Error annotations
- Auto-save to localStorage
- Import/Export JSON files

**Toolbar Actions**:
```
[Examples ▼] - Load example configurations
[Schema] - View data structure documentation
[Validate] - Check JSON validity
[Format] - Auto-format JSON
[Clear] - Reset to default
```

**Preview (Right Panel)**:
- Live iframe rendering
- Matches exact PDF output
- Responsive preview scaling
- Zoom controls (75%, 100%, 125%)
- Print preview mode toggle

## 6. Key Features

### 6.1 Configuration Management

**Save Configuration**:
```javascript
// Save to localStorage
localStorage.setItem('resume-config', JSON.stringify(data));

// Download as JSON file
const blob = new Blob([JSON.stringify(data, null, 2)],
  { type: 'application/json' });
const url = URL.createObjectURL(blob);
```

**Load Configuration**:
- From localStorage (auto-restore last edit)
- From JSON file upload
- From example templates
- From URL query parameter

**Configuration History**:
- Keep last 5 configurations in localStorage
- Quick access dropdown
- Timestamp and preview

### 6.2 Validation & Error Handling

**Real-time Validation**:
```javascript
function validateData(data, schema) {
  // Using Ajv JSON Schema validator
  const ajv = new Ajv();
  const validate = ajv.compile(schema);
  const valid = validate(data);

  if (!valid) {
    return {
      valid: false,
      errors: validate.errors.map(err => ({
        path: err.instancePath,
        message: err.message,
        line: getLineNumber(err.instancePath, jsonText)
      }))
    };
  }

  return { valid: true };
}
```

**Error Display**:
- Inline error markers in editor
- Error panel at bottom
- Contextual help messages
- Suggested fixes

### 6.3 Template Rendering Engine

**Core Rendering Logic**:
```javascript
class TemplateRenderer {
  constructor(template, data) {
    this.template = template;
    this.data = data;
  }

  render() {
    // Parse template
    const parser = new DOMParser();
    const doc = parser.parseFromString(this.template, 'text/html');

    // Bind data to template
    this.bindPersonalInfo(doc);
    this.bindSkills(doc);
    this.bindExperience(doc);
    this.bindEducation(doc);
    this.applyTheme(doc);

    return doc.documentElement.outerHTML;
  }

  bindPersonalInfo(doc) {
    doc.querySelector('[data-name]').textContent = this.data.personal.name;
    doc.querySelector('[data-title]').textContent = this.data.personal.title;
    // ... etc
  }

  bindExperience(doc) {
    const container = doc.querySelector('[data-experience-list]');
    const template = doc.querySelector('[data-experience-template]');

    this.data.experience.forEach(job => {
      const clone = template.cloneNode(true);
      clone.querySelector('[data-job-title]').textContent = job.title;
      clone.querySelector('[data-company]').textContent = job.company;
      // ... bind bullets, dates, etc
      container.appendChild(clone);
    });

    template.remove();
  }

  applyTheme(doc) {
    if (this.data.theme?.accentColor) {
      doc.documentElement.style.setProperty(
        '--accent-teal',
        this.data.theme.accentColor
      );
    }
  }
}
```

### 6.4 PDF Export

**Export Workflow**:
```javascript
async function exportPDF() {
  // 1. Render final template
  const html = renderer.render();

  // 2. Open in new window
  const win = window.open('', '_blank');
  win.document.write(html);
  win.document.close();

  // 3. Trigger print dialog
  win.focus();
  setTimeout(() => {
    win.print();
  }, 250);

  // 4. User saves as PDF with:
  //    - Margins: None
  //    - Background: ON
  //    - Paper: A4
}
```

**Print Optimization**:
- All print styles already included in template
- Static glassmorphism for PDF
- Single-page A4 layout enforced
- Font embedding via Google Fonts

## 7. Example Configurations

### 7.1 Default Resume Configuration

```json
{
  "personal": {
    "name": "Your Name",
    "title": "CSPO | AI Technical Product Manager",
    "email": "your.email@example.com",
    "phone": "+1-234-567-8900",
    "location": "City, Country",
    "linkedin": "https://linkedin.com/in/yourprofile",
    "summary": "Growth-minded Technical Product Manager with X+ years..."
  },
  "skills": {
    "proficient": ["SQL", "Python (pandas)", "JIRA", "Figma"],
    "familiar": ["XGBoost", "Prophet", "MLflow", "Docker"],
    "familiarDisclaimer": "Used in proofs of concept and self-directed learning:"
  },
  "strengths": [
    "Customer Obsession",
    "Inclusive Leadership",
    "Agile Learning"
  ],
  "domain": ["Fintech", "E-commerce", "Logistics"],
  "experience": [
    {
      "title": "Product Manager",
      "company": "Company Name",
      "startDate": "04/2024",
      "endDate": "Present",
      "bullets": [
        {
          "label": "ML System Delivery",
          "description": "Product manager for X, Y, and Z..."
        }
      ]
    }
  ],
  "education": [
    {
      "institution": "University Name",
      "degree": "Bachelor of Science",
      "details": "Computer Science",
      "year": "2019"
    }
  ],
  "theme": {
    "accentColor": "#07e6c4",
    "fontFamily": "'Inter', sans-serif"
  }
}
```

### 7.2 Default Cover Letter Configuration

```json
{
  "personal": {
    "name": "Your Name",
    "title": "CSPO | AI Technical Product Manager",
    "email": "your.email@example.com",
    "phone": "+1-234-567-8900",
    "linkedin": "https://linkedin.com/in/yourprofile"
  },
  "date": "November 23, 2025",
  "location": "City, Country",
  "recipient": {
    "name": "Hiring Manager",
    "title": "Product Management Team",
    "company": "Company Name",
    "address": ""
  },
  "salutation": "Dear Hiring Manager,",
  "body": {
    "paragraphs": [
      "I am excited to apply for the [Position] role at [Company]...",
      "In my current role at [Company], I...",
      "I would welcome the opportunity to discuss..."
    ]
  },
  "closing": {
    "phrase": "Sincerely,",
    "signature": "Your Name"
  },
  "theme": {
    "accentColor": "#07e6c4",
    "fontFamily": "'Inter', sans-serif"
  }
}
```

## 8. Implementation Phases

### Phase 1: Foundation (Week 1)
- [ ] Create project structure
- [ ] Define JSON schemas
- [ ] Build landing page
- [ ] Set up basic editor with CodeMirror
- [ ] Implement localStorage save/load

### Phase 2: Resume Builder (Week 2)
- [ ] Convert static resume to template
- [ ] Implement template renderer
- [ ] Add data binding logic
- [ ] Real-time preview rendering
- [ ] JSON validation with error display

### Phase 3: Cover Letter Builder (Week 3)
- [ ] Convert static cover letter to template
- [ ] Implement cover letter renderer
- [ ] Add data binding logic
- [ ] Real-time preview rendering
- [ ] Paragraph editor enhancements

### Phase 4: Features & Polish (Week 4)
- [ ] Example configurations
- [ ] Import/Export JSON files
- [ ] Configuration history
- [ ] Theme customization
- [ ] Mobile responsive layout
- [ ] Keyboard shortcuts
- [ ] Help documentation

### Phase 5: Testing & Refinement (Week 5)
- [ ] Cross-browser testing
- [ ] PDF export testing (Chrome, Firefox, Safari)
- [ ] Mobile testing
- [ ] Performance optimization
- [ ] Documentation
- [ ] Deploy to GitHub Pages

## 9. Technical Constraints

### 9.1 Browser Compatibility
- **Minimum**: Chrome 90+, Firefox 88+, Safari 14+
- **Recommended**: Latest Chrome for best PDF export

### 9.2 Performance Targets
- Initial load: < 2 seconds
- Preview update: < 100ms after typing
- JSON validation: < 50ms
- PDF generation: < 1 second

### 9.3 File Size Limits
- Resume JSON: < 50 KB
- Cover Letter JSON: < 20 KB
- Total page size: < 500 KB (including CDN resources)

## 10. Security Considerations

- **No Backend**: All processing happens client-side
- **No Data Transmission**: Data never leaves the browser
- **LocalStorage Only**: User data stored locally
- **XSS Prevention**: Sanitize all user input before rendering
- **CSP Headers**: Content Security Policy for GitHub Pages

## 11. Accessibility

- **Keyboard Navigation**: Full keyboard support
- **Screen Readers**: ARIA labels and semantic HTML
- **Color Contrast**: WCAG AA compliance
- **Focus Management**: Clear focus indicators
- **Error Messages**: Accessible error announcements

## 12. Future Enhancements

### v2.0 Features
- Multi-language support
- AI-powered content suggestions
- Resume analysis and scoring
- ATS optimization checker
- Multiple theme presets
- Export to DOCX format
- Collaborative editing (via URL sharing)
- Template marketplace

### v3.0 Features
- Backend API for saving to cloud
- User accounts and profiles
- Version history
- Template builder (create custom layouts)
- LinkedIn import
- Job application tracker integration

## 13. Success Metrics

- **User Adoption**: GitHub stars, forks, demo page visits
- **Ease of Use**: Time to create first resume (target: < 10 min)
- **PDF Quality**: User feedback on PDF output
- **Error Rate**: < 5% of users encounter validation errors
- **Browser Support**: Works on 95%+ of modern browsers

## 14. Documentation Requirements

### README.md
- Quick start guide
- Feature overview
- Screenshot gallery
- FAQ
- Contributing guidelines

### User Guide
- Step-by-step tutorial
- JSON schema reference
- Customization examples
- Troubleshooting

### Developer Guide
- Architecture overview
- Code structure
- Adding new fields
- Custom themes
- Testing guide

## 15. Deployment

### GitHub Pages Setup
```bash
# Enable GitHub Pages
gh repo edit --enable-pages --pages-branch main --pages-path /

# Access at:
# https://asifnewaz001.github.io/resume-builder/
```

### CDN Resources
- CodeMirror: https://cdn.jsdelivr.net/npm/codemirror@5
- JSON Schema Validator: https://cdn.jsdelivr.net/npm/ajv@8
- Inter Font: https://fonts.googleapis.com/css2?family=Inter

---

## Appendix A: Template Binding Reference

### Data Attributes for Resume Template

```html
<!-- Personal Info -->
<h1 data-bind="personal.name">Name</h1>
<div data-bind="personal.title">Title</div>
<a data-bind="personal.email" data-bind-attr="href:mailto:{personal.email}">Email</a>

<!-- Skills -->
<div data-bind-list="skills.proficient" data-template="skill-pill">
  <span class="skill-pill" data-bind="text">Skill</span>
</div>

<!-- Experience -->
<div data-bind-list="experience" data-template="experience-item">
  <h3 data-bind="title">Job Title</h3>
  <h4 data-bind="company">Company</h4>
  <div data-bind-list="bullets" data-template="bullet-item">
    <li>
      <strong data-bind="label">Label:</strong>
      <span data-bind="description">Description</span>
    </li>
  </div>
</div>
```

---

**Version**: 1.0
**Last Updated**: November 23, 2025
**Author**: Asif Newaz
**License**: MIT
