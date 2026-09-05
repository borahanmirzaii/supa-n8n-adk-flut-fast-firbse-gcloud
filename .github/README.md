# GitHub Features Configuration

This directory contains configuration files for GitHub Discussions, Projects, and Issue Templates.

## 📁 Directory Structure

```
.github/
├── discussions/
│   ├── categories.json          # Discussion categories configuration
│   └── templates/              # Discussion templates
│       ├── q-and-a.md          # Q&A template
│       ├── ideas.md            # Ideas template
│       └── show-and-tell.md    # Show & Tell template
├── ISSUE_TEMPLATE/
│   ├── bug_report.md           # Bug report template
│   ├── feature_request.md      # Feature request template
│   ├── template_improvement.md # Template improvement template
│   └── config.yml              # Issue template configuration
├── PROJECT_TEMPLATE/
│   ├── template-development.md # Template development project guide
│   └── user-project-template.md # User project template guide
├── SETUP_GITHUB_FEATURES.md    # Setup instructions
└── README.md                   # This file
```

## 🚀 Quick Start

1. **Enable Discussions**: Repository Settings → Features → Enable Discussions
2. **Create Project**: Projects tab → New project → Use templates as reference
3. **Test Templates**: Create a test issue to verify templates work

See [SETUP_GITHUB_FEATURES.md](./SETUP_GITHUB_FEATURES.md) for detailed setup instructions.

## 📋 Features

### Discussions

- **8 Categories**: General, Q&A, Ideas, Show & Tell, Troubleshooting, Documentation, Architecture, Deployment
- **3 Templates**: Q&A, Ideas, Show & Tell
- **Auto-configured**: Categories load automatically when Discussions are enabled

### Issue Templates

- **3 Templates**: Bug Report, Feature Request, Template Improvement
- **Auto-linking**: Issues automatically link to "Template Development" project
- **Labels**: Automatic label assignment
- **Links**: Quick links to Discussions in issue creation

### Projects

- **2 Templates**: Template Development, User Projects
- **Workflow Guides**: Column suggestions and workflow documentation
- **Integration**: Works with issue templates for automatic linking

## 📚 Documentation

- [GitHub Features Guide](../docs/github-features.md) - Complete usage guide
- [Setup Instructions](./SETUP_GITHUB_FEATURES.md) - Step-by-step setup
- [Contributing Guide](../docs/contributing.md) - Contribution guidelines

## 🔧 Customization

All files can be customized for your needs:

- **Discussion Categories**: Edit `discussions/categories.json`
- **Issue Templates**: Modify files in `ISSUE_TEMPLATE/`
- **Project Templates**: Use as reference when creating projects

## ✅ Verification

After setup, verify:

- [ ] Discussions tab visible
- [ ] All categories available
- [ ] Issue templates appear when creating issues
- [ ] Projects can be created
- [ ] Issues auto-link to projects

---

**Need Help?** Open a discussion or check the [GitHub Features Guide](../docs/github-features.md)

