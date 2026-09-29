# Notion to GitHub Wiki Migration Guide

This page documents how the Tulip Bank documentation was migrated from Notion to GitHub Wiki in January 2026.

## Migration Overview

The Tulip Bank project documentation was originally maintained in a Notion workspace. To improve accessibility, version control, and integration with the codebase, all documentation was migrated to this GitHub Wiki.

**Migration date:** January 2026
**Issue:** [#24](https://github.com/agile-orchestrator/tulip-churn/issues/24)
**Pull request:** [#40](https://github.com/agile-orchestrator/tulip-churn/pull/40)

## Pages Migrated

The following pages were migrated from Notion:

1. **Home** - Main landing page with project overview and navigation
2. **Project Overview** - Business problem, objectives, and stakeholders
3. **Data Dictionary** - Raw columns and engineered features
4. **Definition of Ready** - PBI and bug criteria for backlog items
5. **Definition of Done** - Code, model, and documentation requirements
6. **ADR-001: Use FastAPI for the scoring service** - First architectural decision record
7. **Model Card Template** - Template for ML model compliance documentation
8. **How We Work** - Team structure, sprint cadence, and tools

## Migration Process

The migration was performed using the Notion MCP (Model Context Protocol) server to fetch content from Notion and convert it to GitHub-flavored markdown suitable for the wiki.

### Key Challenges Addressed

1. **Filename sanitization**: Notion page titles with special characters (colons, slashes) needed conversion to valid filenames
2. **Wiki link format**: Internal links needed exact filename matching (`[[Page-Name]]` format)
3. **Notion-specific elements**: Callouts, toggle blocks, and databases required conversion
4. **Link validation**: A validation script was created to ensure all internal wiki links work correctly

---

## Complete Migration Guide

Below is the full step-by-step guide that was used for this migration. This can be referenced if you need to migrate additional Notion content in the future.

# Migrate Notion Content to GitHub Wiki

**Skill**: Migrate one or more Notion pages to a GitHub repository wiki, preserving formatting, structure, and converting Notion-specific elements to GitHub wiki markdown.

## Outcome

Transform Notion documentation into GitHub wiki pages while maintaining readability, structure, and navigation.

## Quick Start

**For a complete migration with script:**
```bash
# Use the migration script (see below)
./notion-migration-script.sh
```

**For manual migration, follow the detailed instructions below.**

---

## Instructions

### 1. Gather Required Information

**Ask the user for:**
- Notion page URL(s) to migrate
- Target GitHub repository (format: `owner/repo`)
- Optional: custom wiki page names (default: use Notion page titles)

### 2. Fetch Notion Content

For each Notion page:
- Use `mcp__notion__notion-fetch` with the page URL
- Extract the page title and markdown content
- Note any child pages or databases that should also be migrated
- **If fetch times out:** Reconnect MCP with `/mcp connect notion` and retry
- If still timing out, try fetching in smaller sections

### 3. Convert Content

**Notion to GitHub Wiki markdown conversions:**

| Notion Element | GitHub Wiki Conversion |
|---|---|
| Callouts (`> [!note]` etc.) | GitHub blockquotes with emoji prefixes |
| Toggle blocks (`<details>` tags) | Keep as-is (supported in GitHub) |
| Databases/tables | Convert to markdown tables where possible, or link back to Notion |
| Page mentions | Convert to wiki links `[[Page-Name]]` if target is migrated, otherwise external links |
| File attachments | Download and commit to wiki, or use permanent URLs |
| Code blocks | Keep fenced code blocks (fully supported) |
| Math expressions | Keep LaTeX syntax (GitHub supports it) |

**CRITICAL: Filename and Wiki Link Matching**

When converting Notion page titles to filenames and wiki links:
- **Convert ALL special characters to dashes**: colons (`:`) → dashes (`-`)
- **Example**: "ADR-001: Use FastAPI" → filename: `ADR-001-Use-FastAPI.md`
- **Wiki links MUST match the filename exactly**: `[[ADR-001-Use-FastAPI]]` NOT `[[ADR-001: Use FastAPI]]`
- Spaces → dashes: "Project Overview" → `Project-Overview.md`
- Remove or convert quotes, slashes, and other special characters

### 4. Set Up Wiki Repository

**Important:** Create a temporary export directory first, then clone the wiki.

```bash
# 1. Create export directory in the project
mkdir -p wiki-export

# 2. Try to clone the wiki
gh repo clone owner/repo.wiki

# If clone fails with "Repository not found":
# - Wiki needs initialization via GitHub UI
# - Open https://github.com/owner/repo/wiki
# - Click "Create the first page"
# - Add any content and save
# - Then retry the clone

# 3. Once cloned, verify contents
cd repo.wiki
ls -la
```

### 5. Create Wiki Pages

**Workflow:**
1. Create all markdown files in `wiki-export/` directory first
2. Copy them to the cloned wiki repo
3. Commit and push all at once

```bash
# Step 1: Create pages in export directory (using Write tool)
# Step 2: Copy to wiki repo
cp wiki-export/*.md repo.wiki/

# Step 3: Verify and commit
cd repo.wiki
git status
git add .
git commit -m "docs: migrate documentation from Notion

- Add [list of pages]
- Convert Notion callouts and formatting
- Update wiki links to match filenames

Migrated from Notion using the Notion MCP server."

git push origin master
```

**Filename sanitization rules:**
- Spaces → dashes: "Project Overview" → `Project-Overview.md`
- Colons → dashes: "ADR-001: Title" → `ADR-001-Title.md`
- Remove quotes, slashes, and special characters
- Keep the `.md` extension

### 6. Handle Special Cases

**Images and attachments:**
- **Option A**: Keep Notion signed URLs (simple, but URLs expire)
- **Option B**: Download and commit to wiki (increases repo size)
- **Option C**: Upload to GitHub Issues and use permanent URLs (recommended)

**Notion databases:**
- **Small databases**: Convert to markdown tables
- **Large databases**: Create a summary table and link back to Notion
- **Views**: Note that only data, not view configurations, can be migrated

**Hierarchy:**
- Create or update `Home.md` as a table of contents
- Use wiki links `[[Page-Name]]` to connect related pages
- Replicate Notion's page structure in wiki navigation

### 7. Push and Verify

```bash
# Push all changes
git push origin master

# Verify in browser
open "https://github.com/owner/repo/wiki"
```

### 8. Validate Wiki Links

**CRITICAL STEP**: Before pushing, validate all internal wiki links match filenames exactly.

```bash
# In the wiki repository, run this validation script:
cd repo.wiki

# 1. Get all wiki page names (without .md)
ls *.md | sed 's/\.md$//' > /tmp/wiki-pages.txt

# 2. Extract all wiki links from markdown files
grep -oh '\[\[[^]]*\]\]' *.md | sed 's/\[\[\(.*\)\]\]/\1/' | sort -u > /tmp/wiki-links.txt

# 3. Compare - find links that don't match any page
comm -23 /tmp/wiki-links.txt /tmp/wiki-pages.txt > /tmp/broken-links.txt

# 4. Show results
if [ -s /tmp/broken-links.txt ]; then
  echo "⚠️  Broken wiki links found:"
  cat /tmp/broken-links.txt
  echo ""
  echo "These links need to be fixed to match actual filenames."
else
  echo "✅ All wiki links are valid!"
fi
```

**To fix broken links:**
1. For each broken link, find the correct filename from `ls *.md`
2. Use the Edit tool to replace the broken link with the correct format
3. **Ask the user to confirm** each link replacement before making changes
4. Re-run validation after fixes

**Example fixes:**
- `[[ADR-001: Use FastAPI for the scoring service]]` → `[[ADR-001-Use-FastAPI-for-the-scoring-service]]`
- `[[Project Overview]]` → Already correct if file is `Project-Overview.md`

### 9. Quality Verification

Check each migrated page in the browser:
- [ ] Formatting is preserved (headings, lists, bold, italic)
- [ ] Code blocks render correctly with syntax highlighting
- [ ] **All internal wiki links work** (click each one to verify)
- [ ] External links work correctly
- [ ] Images/attachments are accessible
- [ ] Tables are properly formatted
- [ ] Special elements (callouts, toggles) display correctly
- [ ] Page navigation in sidebar is correct

### 10. Check Issue Comments and Update

Before marking work complete, check the source issue for any comments or updates:

```bash
# View issue with comments
gh issue view <issue-number> --comments

# Check for:
# - Additional requirements or clarifications
# - Questions that need answers
# - Feedback to address
```

**If there are unresolved comments:**
1. Read each comment carefully
2. Address any questions or concerns
3. Make necessary updates to the wiki or code
4. Reply to comments explaining what was done
5. Re-run validation after any changes

**Update the issue if needed:**
- If acceptance criteria changed during work, update the issue description
- Link to the PR when it's created
- Move the issue to "In review" on the project board

---

## Technical Notes

- GitHub wikis use **GitHub-Flavored Markdown (GFM)**
- Wiki page URLs are **case-sensitive** and spaces become dashes
- **Wiki links must exactly match filenames** (including special character conversion)
- The wiki is a **separate Git repository** from the main repo
- No direct wiki API exists; use `git` commands for all operations
- Notion MCP's `fetch` returns enhanced markdown that may need conversion
- Wiki must be initialized via GitHub UI before cloning (create one dummy page)
- **Best practice**: Export all pages to `wiki-export/` first, then copy to cloned wiki repo

---

## Error Handling

**Notion MCP timeouts:**
- **First step:** Reconnect with `/mcp connect notion`
- Wait for "Authentication successful. Connected to notion." message
- Retry the fetch operation
- If still timing out, try fetching smaller sections
- Test connectivity with `mcp__notion__notion-list-recent-pages`

**Wiki push failures:**
- Ensure wiki has been initialized (create one page via GitHub UI)
- Check auth: `gh auth status`
- Verify repo write permissions
- Confirm you're on the `master` branch (wiki default)

**Missing images:**
- Download from Notion URLs before they expire
- Commit to wiki repo or upload to GitHub Issues
- Update image references in markdown

---

## Example Workflow

```bash
# 1. If Notion MCP times out, reconnect first
/mcp connect notion

# 2. Fetch Notion pages via MCP
# Use mcp__notion__notion-fetch tool with page URLs
# Extract titles and content

# 3. Create export directory
mkdir -p wiki-export

# 4. Create all wiki pages in export directory (using Write tool)
# Sanitize filenames: "ADR-001: Title" → "ADR-001-Title.md"
# Convert wiki links to match filenames: [[ADR-001-Title]]

# 5. Clone wiki
gh repo clone agile-orchestrator/tulip-churn.wiki
cd tulip-churn.wiki

# 6. Copy all pages
cp ../wiki-export/*.md .

# 7. Verify filenames and links
ls -la
cat Home.md  # Check that wiki links match filenames

# 8. Commit and push
git add .
git commit -m "docs: migrate Tulip Bank documentation from Notion

- Add Home page with project overview and links
- Add Project Overview, Data Dictionary, DoR, DoD
- Add ADR-001 and Model Card Template
- Convert all wiki links to match filenames

Migrated from Notion using the Notion MCP server."
git push origin master

# 9. Verify in browser
open "https://github.com/agile-orchestrator/tulip-churn/wiki"
# Click through all wiki links to ensure they work
```

---

## Common Conversion Patterns

### Notion Callouts → GitHub Blockquotes

```markdown
<!-- Notion callout -->
> 💡 This is important information

<!-- GitHub wiki equivalent -->
> **💡 Note**
> This is important information
```

### Notion Database → Markdown Table

```markdown
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Value A  | Value B  | Value C  |
| Value D  | Value E  | Value F  |
```

### Notion Page Links → Wiki Links

```markdown
<!-- CORRECT: Wiki link matches filename exactly -->
Filename: ADR-001-Use-FastAPI.md
Wiki link: [[ADR-001-Use-FastAPI]]

<!-- INCORRECT: Don't use page title with special chars -->
Wiki link: [[ADR-001: Use FastAPI]]  ❌ WRONG - won't work!

<!-- If target page is migrated -->
See [[Target-Page-Name]] for details.

<!-- If target stays in Notion -->
See [Target Page](https://notion.so/target-page-url) for details.
```

---

## Quality Checklist

Before completing the migration:

- [ ] All requested Notion pages fetched successfully
- [ ] Markdown conversion verified (headings, lists, formatting)
- [ ] Special Notion elements handled appropriately (callouts, toggles)
- [ ] **Filenames sanitized** (colons → dashes, spaces → dashes)
- [ ] **Wiki links match filenames exactly** (no special characters)
- [ ] Internal links converted to wiki links `[[Page-Name]]`
- [ ] External links preserved correctly
- [ ] Images and attachments accessible
- [ ] Code blocks have correct syntax highlighting
- [ ] Tables render properly
- [ ] Home.md updated with navigation links
- [ ] All changes committed and pushed
- [ ] **Verified in browser**: All wiki links work when clicked
- [ ] User confirmed migration looks correct

---

## Migration Script

Below is the automated migration script that was created for the Tulip Bank migration. This script can be adapted for future migrations.

```bash
#!/bin/bash
# Migration script for Notion → GitHub Wiki
# Based on the migration guide above

set -e  # Exit on error

REPO_OWNER="agile-orchestrator"
REPO_NAME="tulip-churn"
WIKI_EXPORT_DIR="wiki-export"

echo "🌷 Tulip Bank - Notion to Wiki Migration Script"
echo "================================================"
echo ""

# Step 1: Check prerequisites
echo "📋 Step 1: Checking prerequisites..."
if ! command -v gh &> /dev/null; then
    echo "❌ GitHub CLI (gh) not found. Install: https://cli.github.com/"
    exit 1
fi

if ! gh auth status &> /dev/null; then
    echo "❌ Not authenticated with GitHub. Run: gh auth login"
    exit 1
fi

echo "✅ Prerequisites OK"
echo ""

# Step 2: Create export directory
echo "📂 Step 2: Creating export directory..."
mkdir -p "$WIKI_EXPORT_DIR"
echo "✅ Created $WIKI_EXPORT_DIR/"
echo ""

# Step 3: Fetch Notion pages
echo "📥 Step 3: Fetching Notion pages..."
echo "⚠️  This requires the Notion MCP server to be connected."
echo "   If you see timeouts, run: /mcp connect notion"
echo ""
echo "🔄 Fetching pages via Notion MCP (manual step required)..."
echo "   Use mcp__notion__notion-fetch for each page URL:"
echo "   - <notion-main-page-url> (main page)"
echo "   - Child pages: Project Overview, Data Dictionary, DoR, DoD, ADR-001, Model Card, How We Work"
echo ""
echo "⏸️  Pausing for manual Notion fetch..."
read -p "Press Enter once you've fetched all Notion pages and created markdown files in $WIKI_EXPORT_DIR/"
echo ""

# Step 4: Validate export files
echo "🔍 Step 4: Validating export files..."
REQUIRED_FILES=(
    "Home.md"
    "Project-Overview.md"
    "Data-Dictionary.md"
    "Definition-of-Ready.md"
    "Definition-of-Done.md"
    "ADR-001-Use-FastAPI-for-the-scoring-service.md"
    "Model-Card-Template.md"
    "How-We-Work.md"
    "_Sidebar.md"
)

MISSING_FILES=()
for file in "${REQUIRED_FILES[@]}"; do
    if [ ! -f "$WIKI_EXPORT_DIR/$file" ]; then
        MISSING_FILES+=("$file")
    fi
done

if [ ${#MISSING_FILES[@]} -gt 0 ]; then
    echo "❌ Missing required files:"
    for file in "${MISSING_FILES[@]}"; do
        echo "   - $file"
    done
    echo ""
    echo "Please create these files in $WIKI_EXPORT_DIR/ and run again."
    exit 1
fi

echo "✅ All required wiki pages present"
echo ""

# Step 5: Verify no confidential content
echo "🔒 Step 5: Confidential content check..."
echo "⚠️  Manual review required!"
echo "   Check each file for:"
echo "   - Customer data (names, IDs, account numbers)"
echo "   - Internal compliance details"
echo "   - Personal data from meeting notes"
echo ""
read -p "Have you reviewed all files for confidential content? (y/N) " -n 1 -r
echo ""
if [[ ! $REPLY =~ ^[Yy]$ ]]; then
    echo "❌ Please review files for confidential content first."
    exit 1
fi
echo "✅ Confidential content review complete"
echo ""

# Step 6: Clone wiki repository
echo "📦 Step 6: Cloning wiki repository..."
WIKI_DIR="${REPO_NAME}.wiki"
if [ -d "$WIKI_DIR" ]; then
    echo "⚠️  Wiki directory already exists. Removing..."
    rm -rf "$WIKI_DIR"
fi

gh repo clone "${REPO_OWNER}/${WIKI_DIR}" || {
    echo "❌ Failed to clone wiki. Has it been initialized?"
    echo "   Create the first page via GitHub UI:"
    echo "   https://github.com/${REPO_OWNER}/${REPO_NAME}/wiki"
    exit 1
}
echo "✅ Wiki repository cloned"
echo ""

# Step 7: Copy files to wiki
echo "📋 Step 7: Copying wiki pages..."
cp "$WIKI_EXPORT_DIR"/*.md "$WIKI_DIR/"
echo "✅ Files copied to wiki repo"
echo ""

# Step 8: Commit and push
echo "💾 Step 8: Committing changes..."
cd "$WIKI_DIR"
git add .
git commit -m "docs: migrate Tulip Bank documentation from Notion

- Add Home page with project overview and links
- Add Project Overview with business problem and objectives
- Add Data Dictionary with raw columns and engineered features
- Add Definition of Ready with PBI and bug criteria
- Add Definition of Done with code, model, and documentation requirements
- Add ADR-001: Use FastAPI for the scoring service
- Add Model Card Template for compliance review
- Add How We Work with team, sprint cadence, and tools
- Add _Sidebar.md for navigation

Migrated from Notion using the Notion MCP server.
Addresses #24"

echo "✅ Changes committed"
echo ""

echo "🚀 Step 9: Pushing to GitHub..."
git push origin master
cd ..
echo "✅ Wiki published!"
echo ""

# Step 10: Update repo files
echo "📝 Step 10: Updating repo file references..."
echo "⚠️  Manual step required:"
echo "   Update these files to reference wiki instead of Notion:"
echo "   - CLAUDE.md"
echo "   - AGENTS.md"
echo "   - README.md"
echo "   - .claude/commands/*.md (4 files)"
echo "   - .claude/skills/*/SKILL.md (2 files)"
echo "   - .github/ISSUE_TEMPLATE/epic.yml"
echo "   - .github/pull_request_template.md"
echo "   - Remove 'notion' from .mcp.json"
echo ""
echo "   Search for Notion references:"
echo "   git grep -il notion"
echo ""
read -p "Press Enter once you've updated all repo file references..."
echo ""

# Step 11: Final verification
echo "✅ Step 11: Final verification..."
echo ""
echo "🎉 Migration complete!"
echo ""
echo "📋 Next steps:"
echo "1. Verify wiki at: https://github.com/${REPO_OWNER}/${REPO_NAME}/wiki"
echo "2. Click through all links to ensure they work"
echo "3. Run: git grep -il notion (should only show archived references)"
echo "4. Commit repo file changes to your feature branch"
echo "5. Open PR with: gh pr create"
echo ""
echo "📌 Notion archival:"
echo "   Mark Notion space as read-only with link to wiki"
echo "   Do NOT delete Notion pages"
```

---

## Lessons Learned

1. **Wiki link validation is critical**: The validation script caught 7 broken links that would have resulted in 404 errors
2. **Filename sanitization must be consistent**: All special characters (colons, spaces, etc.) must be converted to dashes
3. **Test all links in browser**: Automated validation is helpful, but manual clicking through is essential
4. **Wiki is a separate repository**: Don't version wiki export files in the main repo - the wiki has its own git history
5. **Confidential content review**: Always check for sensitive data before publishing to a public wiki

---

## Related Links

- [GitHub Wiki](https://github.com/agile-orchestrator/tulip-churn/wiki)
- [Issue #24: Migrate Notion docs to GitHub Wiki](https://github.com/agile-orchestrator/tulip-churn/issues/24)
- [PR #40: Migrate Notion docs to GitHub Wiki](https://github.com/agile-orchestrator/tulip-churn/pull/40)
