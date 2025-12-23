# GitHub Copilot Custom Instructions - Setup Guide

## 📁 File Structure

```
your-project/
├── .github/
│   ├── copilot-instructions.md           # Main instructions (this file)
│   └── instructions/                      # File-specific instructions
│       ├── notebook.instructions.md       # For Jupyter notebooks
│       ├── python-core.instructions.md    # For Python scripts
│       ├── tests.instructions.md          # For test files
│       └── ml-models.instructions.md      # For model training code
└── .vscode/
    └── settings.json                      # Optional: VS Code settings
```

## 🚀 Quick Start

### 1. Basic Setup (5 minutes)
1. Copy `copilot-instructions.md` to `.github/copilot-instructions.md` in your repo
2. Customize the "Project Context" section with your stack
3. Update "Build and Test Commands" with your actual commands
4. Commit and push

### 2. File-Specific Instructions (Optional, 10 minutes)
1. Create `.github/instructions/` directory
2. Copy relevant `.instructions.md` files from this package
3. Customize `applyTo` patterns to match your project structure
4. Commit and push

### 3. VS Code Settings (Optional, 2 minutes)
Add to `.vscode/settings.json`:
```json
{
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "github.copilot.enable": {
    "*": true,
    "plaintext": false,
    "markdown": false
  }
}
```

## 🎯 How to Use Different Modes

### Inline Suggestions (Ghost Text)
**When**: Writing boilerplate, common patterns, quick completions
**How**: Just start typing, accept with `Tab` or `Ctrl+Enter`
**Best for**: Imports, function stubs, common idioms

### Chat Mode (Ask)
**When**: Questions, explanations, planning
**How**: Open Copilot Chat (`Ctrl+Shift+I`), ask questions
**Best for**: "How do I...", "Explain this code", "What's wrong with..."

### Edit Mode
**When**: Well-defined changes across 1-3 files
**How**: Select code, use inline chat (`Ctrl+I` or `Cmd+I`)
**Prompt examples**:
- "Add error handling to this function"
- "Refactor to use vectorized operations"
- "Add type hints and docstring"

### Agent Mode
**When**: Complex, multi-step tasks requiring exploration
**How**: Use Copilot Edits panel, set mode to "Agent"
**Best for**: "Implement feature X", "Refactor module Y", "Add comprehensive tests"

## 💡 Effective Prompting Tips

### ✅ Good Prompts
```
# Specific and actionable
"Add input validation to check for negative values"

# Clear context
"In the process_data function, add type hints for DataFrame columns"

# Minimal change request
"Replace the for loop on line 45 with vectorized pandas operation"

# Multiple options
"Show 3 ways to optimize this SQL query for large datasets"
```

### ❌ Poor Prompts  
```
# Too vague
"Make it better"

# Requires context not provided
"Fix the bug" (without specifying which bug)

# Too broad
"Rewrite the entire module with better architecture"
```

## 🔧 Reducing Full-File Rewrites

### Problem
Copilot rewrites entire files even for small changes, causing unnecessary diffs.

### Solutions

#### 1. Be Explicit About Scope
```
❌ "Refactor this function"
✅ "In function compute_score at line 67, replace the loop with np.dot()"
```

#### 2. Use Line Number References
```
✅ "Insert error handling after line 23"
✅ "Replace lines 45-52 with a vectorized implementation"
```

#### 3. Select Only Changed Code
- Highlight just the specific function/block you want changed
- Don't select the entire file

#### 4. Use Incremental Edit Mode
- Request one change at a time
- Review and accept before requesting the next change

#### 5. Phrase as Diff Instructions
```
✅ "Add a check for empty DataFrame at the start of process_data()"
✅ "Insert logging statement before the model training loop"
```

## 📉 Reducing Token Usage

### Strategy 1: Close Unnecessary Files
- Copilot includes open files as context
- Close tabs you're not actively editing
- Use workspace folders to scope context

### Strategy 2: Use File References
Instead of opening many files, reference them:
```
"Add the same error handling pattern as in #file:utils.py"
"Follow the style from #file:models/base_model.py"
```

### Strategy 3: Limit Context Windows
```json
// In .vscode/settings.json
{
  "github.copilot.advanced": {
    "length": 2000  // Reduce from default ~4000
  }
}
```

### Strategy 4: Disable for Large Files
Temporarily disable Copilot for files >1000 lines:
- Click Copilot status bar icon
- Select "Disable completions for [filetype]"

## 🧪 Testing Your Instructions

### Verify Instructions Are Being Used
1. Open Copilot Chat
2. Send a request
3. Check "References" section in the response
4. Confirm `.github/copilot-instructions.md` is listed

### Test Each Mode
1. **Inline**: Type a function signature, see if completions follow your style
2. **Chat**: Ask "What are the coding standards for this project?"
3. **Edit**: Select a function, request "add type hints"
4. **Agent**: Assign a multi-file task, check if it follows project structure

### Iterate Based on Results
- If rules are ignored: Make them more specific and imperative
- If responses are too verbose: Add "be concise" instructions
- If full rewrites persist: Strengthen incremental edit directives

## 📊 Mode Comparison Table

| Mode | Speed | Control | Context | Best For |
|------|-------|---------|---------|----------|
| Inline | ⚡️⚡️⚡️ | Low | Current file | Quick completions, boilerplate |
| Chat (Ask) | ⚡️⚡️ | High | Custom | Questions, planning, learning |
| Edit | ⚡️⚡️ | High | 1-3 files | Targeted refactoring, focused changes |
| Agent | ⚡️ | Medium | Full workspace | Complex features, multi-step tasks |

## 🎓 Learning Resources

### Official Documentation
- [VS Code Copilot Tips](https://code.visualstudio.com/docs/copilot/prompt-crafting)
- [GitHub Copilot Best Practices](https://docs.github.com/en/copilot/using-github-copilot/best-practices-for-using-github-copilot)
- [Custom Instructions Guide](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot)

### Community Resources
- [Awesome Copilot Customizations](https://github.com/mrT23/awesome-github-copilot-customizations) - Community instruction examples
- [GitHub Blog on Instructions](https://github.blog/developer-skills/github/5-tips-for-writing-better-custom-instructions-for-copilot/)

## 🐛 Troubleshooting

### Instructions Not Being Applied
1. Check file location: Must be exactly `.github/copilot-instructions.md`
2. Verify VS Code setting: `github.copilot.chat.codeGeneration.useInstructionFiles` is true
3. Restart VS Code
4. Check for YAML syntax errors in frontmatter of `.instructions.md` files

### Still Getting Full File Rewrites
1. Add to top of copilot-instructions.md:
   ```markdown
   ## CRITICAL: Always provide minimal, targeted edits
   - NEVER regenerate entire files for small changes
   - Show only the changed lines with line numbers
   - Format as diffs or with explicit "Change at line X:" markers
   ```
2. In your prompts, emphasize: "minimal changes only", "show just the diff"

### Token Limit Exceeded
1. Close unused files in editor
2. Reduce instruction file length (keep under 1000 lines total)
3. Split large files into smaller, focused modules
4. Use path-specific instructions instead of one giant file

## 📈 Measuring Success

Track these metrics weekly:
- ✅ Percentage of suggestions accepted without modification
- ✅ Number of full-file rewrites (aim to reduce)
- ✅ Time saved vs manual coding
- ✅ Code quality metrics (test coverage, type hint coverage, linting score)

## 🔄 Maintenance

### Monthly Review
- Check if new patterns emerge that should be documented
- Update tech stack versions in instructions
- Review rejected suggestions for pattern improvements
- Gather team feedback if sharing instructions

### Update Triggers
- New dependency added → Update "Core Stack" section
- New developer joins → Review for clarity and completeness  
- Build process changes → Update "Build and Test Commands"
- Patterns emerge in code reviews → Add to anti-patterns or standards

---

## 📝 Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────┐
│  COPILOT INSTRUCTION HIERARCHY (highest priority first)         │
├─────────────────────────────────────────────────────────────────┤
│  1. User's chat prompt                                          │
│  2. Selected code context                                       │
│  3. Path-specific .instructions.md (if file matches applyTo)    │
│  4. Repository .github/copilot-instructions.md                  │
│  5. Personal user settings                                      │
│  6. Copilot's default behavior                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  KEYBOARD SHORTCUTS (VS Code)                                   │
├─────────────────────────────────────────────────────────────────┤
│  Inline suggestions       Tab / Ctrl+Enter (accept)             │
│  Open Copilot Chat        Ctrl+Shift+I (Windows/Linux)          │
│                           Cmd+Shift+I (Mac)                      │
│  Inline chat              Ctrl+I (Windows/Linux)                │
│                           Cmd+I (Mac)                            │
│  Next suggestion          Alt+] (Windows/Linux)                 │
│                           Option+] (Mac)                         │
│  Previous suggestion      Alt+[ (Windows/Linux)                 │
│                           Option+[ (Mac)                         │
│  Toggle Copilot           Click status bar icon                 │
└─────────────────────────────────────────────────────────────────┘
```