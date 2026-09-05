# GitHub Features Guide

This guide explains how to use GitHub Discussions and Projects with this template repository.

## 📋 Table of Contents

- [GitHub Discussions](#github-discussions)
- [GitHub Projects](#github-projects)
- [Issue Templates](#issue-templates)
- [Best Practices](#best-practices)
- [Workflow Integration](#workflow-integration)

---

## 💬 GitHub Discussions

GitHub Discussions provide a forum-like experience for questions, ideas, and community engagement.

### Discussion Categories

We have 8 discussion categories set up:

1. **💬 General Discussion** - General questions and discussions
2. **❓ Q&A** - Questions and answers about using the template
3. **💡 Ideas** - Feature ideas and suggestions
4. **🎨 Show & Tell** - Showcase projects built with this template
5. **🐛 Troubleshooting** - Help with setup and debugging
6. **📚 Documentation** - Documentation improvements
7. **🔧 Architecture & Design** - Technical architecture discussions
8. **🚀 Deployment** - Deployment strategies and best practices

### Using Discussions

#### Creating a Discussion

1. Go to the **Discussions** tab in the repository
2. Click **New discussion**
3. Select the appropriate category
4. Use the templates provided (Q&A, Ideas, Show & Tell)
5. Add labels if needed

#### Discussion Templates

**Q&A Template** (`.github/discussions/templates/q-and-a.md`):
- Use for asking questions
- Include context and what you've tried
- Add environment details

**Ideas Template** (`.github/discussions/templates/ideas.md`):
- Use for feature suggestions
- Describe the problem and proposed solution
- Link to related issues or discussions

**Show & Tell Template** (`.github/discussions/templates/show-and-tell.md`):
- Use to showcase your projects
- Include screenshots and demos
- Share learnings and challenges

### Best Practices for Discussions

- ✅ Use clear, descriptive titles
- ✅ Search existing discussions before creating new ones
- ✅ Mark answers as accepted when resolved
- ✅ Use reactions to show support
- ✅ Link related issues and discussions
- ✅ Keep discussions focused and on-topic

---

## 📊 GitHub Projects

GitHub Projects help you organize and track work using boards, tables, or roadmaps.

### Project Templates

We provide two project templates:

#### 1. Template Development Project

**Purpose**: Track improvements to the template itself

**Columns**:
- **Backlog** - Ideas and planned work
- **Triage** - Needs review and prioritization
- **In Progress** - Currently being worked on
- **In Review** - Code or documentation review
- **Done** - Completed and merged

**Use Cases**:
- Bug fixes in the template
- Template structure improvements
- Documentation updates
- Dependency updates

#### 2. User Project Template

**Purpose**: Track your own project built with this template

**Columns**:
- **Ideas** - Feature ideas and brainstorming
- **Planning** - Detailed planning and design
- **In Development** - Active development work
- **Testing** - QA and testing phase
- **Ready for Review** - Code review ready
- **Done** - Completed and deployed

**Use Cases**:
- Feature development
- Bug tracking
- Sprint planning
- Release management

### Creating a Project

#### For Template Development

1. Go to **Projects** tab
2. Click **New project**
3. Select **Template Development** template
4. Start adding issues

#### For Your Own Project

1. Go to **Projects** tab
2. Click **New project**
3. Select **User Project Template**
4. Rename the project to match your project name
5. Customize columns as needed

### Using Projects

#### Adding Issues to Projects

**Automatic**:
- Issues created with templates automatically link to "Template Development" project
- Use the `projects` field in issue templates

**Manual**:
1. Open an issue
2. Click **Projects** in the sidebar
3. Select the project
4. Choose the column

#### Project Views

- **Board View**: Kanban-style board
- **Table View**: Spreadsheet-like view
- **Roadmap View**: Timeline view (for milestones)

#### Project Features

- **Filtering**: Filter by labels, assignees, milestones
- **Grouping**: Group by status, assignee, label
- **Sorting**: Sort by priority, due date, etc.
- **Notes**: Add project notes for planning
- **Automation**: Set up automation rules

---

## 🎫 Issue Templates

We provide three issue templates:

### 1. Bug Report

**When to use**: Something isn't working

**Includes**:
- Bug description
- Steps to reproduce
- Expected vs actual behavior
- Environment details
- Screenshots

**Labels**: `bug`, `needs-triage`

### 2. Feature Request

**When to use**: Suggesting a new feature

**Includes**:
- Feature description
- Problem statement
- Proposed solution
- Alternatives considered

**Labels**: `enhancement`, `needs-triage`

### 3. Template Improvement

**When to use**: Suggesting template improvements

**Includes**:
- Improvement description
- Use case
- Proposed changes
- Examples

**Labels**: `template`, `enhancement`, `needs-triage`

### Creating Issues

1. Go to **Issues** tab
2. Click **New issue**
3. Select a template
4. Fill in the details
5. The issue automatically links to the "Template Development" project

---

## 🔄 Workflow Integration

### Discussion → Issue Workflow

1. **Start with Discussion**: Post ideas or questions in Discussions
2. **Gather Feedback**: Get community input
3. **Create Issue**: Convert to issue when ready to implement
4. **Link**: Reference the discussion in the issue

**Example**:
```
Related discussion: #123
```

### Issue → Project Workflow

1. **Create Issue**: Use issue templates
2. **Auto-link**: Issue automatically links to project
3. **Triage**: Move to Triage column for review
4. **Prioritize**: Move to Backlog when prioritized
5. **Work**: Move to In Progress when starting
6. **Review**: Move to In Review when ready
7. **Complete**: Move to Done when merged

### Labels Workflow

**Standard Labels**:
- `bug` - Something isn't working
- `enhancement` - New feature or request
- `template` - Template-specific improvements
- `documentation` - Documentation updates
- `needs-triage` - Needs review

**Component Labels** (for user projects):
- `web` - Next.js web app
- `mobile` - Flutter mobile app
- `backend` - FastAPI backend
- `infrastructure` - DevOps/infrastructure

**Priority Labels**:
- `priority:high` - High priority
- `priority:medium` - Medium priority
- `priority:low` - Low priority

---

## ✅ Best Practices

### For Discussions

1. **Search First**: Check if your question was already asked
2. **Be Specific**: Provide context and details
3. **Use Templates**: Use provided templates for consistency
4. **Mark Answers**: Mark helpful answers as accepted
5. **Stay On Topic**: Keep discussions focused

### For Projects

1. **Regular Updates**: Keep project boards up to date
2. **Clear Columns**: Use descriptive column names
3. **Limit WIP**: Don't overload "In Progress"
4. **Use Labels**: Categorize issues with labels
5. **Add Notes**: Use project notes for planning

### For Issues

1. **Use Templates**: Always use issue templates
2. **Provide Context**: Include relevant details
3. **Link Related**: Link related issues and discussions
4. **Update Status**: Update issue status regularly
5. **Close When Done**: Close issues when resolved

---

## 🚀 Quick Start Checklist

### For Template Maintainers

- [ ] Enable Discussions in repository settings
- [ ] Review discussion categories
- [ ] Create "Template Development" project
- [ ] Test issue templates
- [ ] Set up project automation (optional)

### For Users Building Projects

- [ ] Fork or clone the repository
- [ ] Create your own project board
- [ ] Use "User Project Template"
- [ ] Customize columns for your workflow
- [ ] Link issues to your project

---

## 📚 Additional Resources

- [GitHub Discussions Documentation](https://docs.github.com/en/discussions)
- [GitHub Projects Documentation](https://docs.github.com/en/issues/planning-and-tracking-work-with-projects)
- [GitHub Issue Templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests)
- [Setup Guide](../.github/SETUP_GITHUB_FEATURES.md) - Step-by-step setup instructions

---

## 💡 Tips

1. **Use Discussions for Questions**: Don't create issues for questions
2. **Convert Discussions to Issues**: When ready to implement
3. **Link Everything**: Link related discussions, issues, and PRs
4. **Use Projects for Planning**: Visualize your roadmap
5. **Automate When Possible**: Set up project automation rules

---

**Last Updated**: 2025-01-XX
**Maintained By**: Template Maintainers

