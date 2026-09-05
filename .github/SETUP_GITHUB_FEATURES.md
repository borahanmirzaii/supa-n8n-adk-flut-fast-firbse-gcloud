# Setting Up GitHub Discussions & Projects

This guide helps you enable and configure GitHub Discussions and Projects for this template repository.

## 🚀 Quick Setup

### 1. Enable GitHub Discussions

1. Go to your repository **Settings**
2. Scroll to **Features** section
3. Check **Discussions** checkbox
4. Click **Save**

The discussion categories defined in `.github/discussions/categories.json` will be automatically available.

### 2. Create Project Boards

#### Option A: Using GitHub UI (Recommended)

1. Go to **Projects** tab
2. Click **New project**
3. Choose **Table** or **Board** view
4. Name it "Template Development"
5. Add columns:
   - Backlog
   - Triage
   - In Progress
   - In Review
   - Done
6. Save the project

#### Option B: Using Project Templates

1. Go to **Projects** tab
2. Click **New project**
3. Click **Import a project**
4. Use the templates in `.github/PROJECT_TEMPLATE/` as reference

### 3. Configure Issue Templates

Issue templates are already configured in `.github/ISSUE_TEMPLATE/`:

- `bug_report.md` - For reporting bugs
- `feature_request.md` - For feature requests
- `template_improvement.md` - For template improvements
- `config.yml` - Links to Discussions

These will automatically appear when creating new issues.

### 4. Test the Setup

#### Test Discussions

1. Go to **Discussions** tab
2. Click **New discussion**
3. Select a category (e.g., Q&A)
4. Use a template if available
5. Create the discussion

#### Test Issues

1. Go to **Issues** tab
2. Click **New issue**
3. Select a template (Bug Report, Feature Request, etc.)
4. Fill in the details
5. The issue should automatically link to your project

#### Test Projects

1. Go to **Projects** tab
2. Open your project board
3. Create a test issue
4. Link it to the project
5. Move it through columns

## 📋 Verification Checklist

- [ ] Discussions enabled in repository settings
- [ ] Discussion categories visible
- [ ] Discussion templates available
- [ ] Project board created
- [ ] Issue templates working
- [ ] Issues auto-linking to projects
- [ ] Project columns configured

## 🎨 Customization

### Customize Discussion Categories

Edit `.github/discussions/categories.json`:

```json
{
  "emoji": "💬",
  "name": "Your Category",
  "description": "Description",
  "color": "D4C5F9"
}
```

### Customize Issue Templates

Edit files in `.github/ISSUE_TEMPLATE/`:

- Add/remove fields
- Change labels
- Update project links

### Customize Project Columns

In your project board:
1. Click **+** to add columns
2. Drag to reorder
3. Configure column settings

## 🔗 Integration with CI/CD

### Auto-link Issues to Projects

Issues created with templates automatically link to projects via the `projects` field:

```yaml
projects: ['Template Development']
```

### GitHub Actions Integration

You can automate project updates with GitHub Actions:

```yaml
name: Auto-move to Done
on:
  pull_request:
    types: [closed]
jobs:
  move-to-done:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/add-to-project@v0.5.0
        with:
          project-url: https://github.com/orgs/OWNER/projects/PROJECT_NUMBER
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## 📚 Additional Resources

- [GitHub Discussions Documentation](https://docs.github.com/en/discussions)
- [GitHub Projects Documentation](https://docs.github.com/en/issues/planning-and-tracking-work-with-projects)
- [Issue Templates Guide](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests)

## 🆘 Troubleshooting

### Discussions Not Showing

- Check repository settings → Features → Discussions enabled
- Verify `.github/discussions/categories.json` exists
- Check repository permissions

### Issues Not Auto-linking

- Verify `projects` field in issue templates
- Check project name matches exactly
- Ensure project exists and is accessible

### Templates Not Appearing

- Verify files are in `.github/ISSUE_TEMPLATE/`
- Check `config.yml` syntax
- Ensure files are committed to default branch

---

**Need Help?** Open a discussion in the Troubleshooting category!

