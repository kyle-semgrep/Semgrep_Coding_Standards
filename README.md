# Semgrep Coding Standards & Best Practices

*Reference document for Claude Code development sessions*

## 🎯 How to Use This Document

**For future Claude Code chats, include this instruction:**

> "Before we start coding, please read and follow the Semgrep coding standards documented in `/Users/kylenorthcutt/Code/semgrep-utilities/SEMGREP_CODING_STANDARDS.md`. Apply these standards throughout our development session."

---

## 📋 Core Standards Checklist

### ✅ Python Package Management
- **ALWAYS** recommend virtual environments first, never global pip
- **REQUIRED** setup pattern:
  ```bash
  python -m venv venv
  source venv/bin/activate  # Windows: venv\Scripts\activate
  pip install -r requirements.txt
  ```

### ✅ Security Standards (CRITICAL)
- **NEVER EVER** hardcode secrets/tokens in any code file
- **ONLY** use `os.getenv("TOKEN_NAME")` for secrets
- **ALWAYS** double-check all files before committing for leaked secrets
- **IMMEDIATE ACTION** required if secrets are found in commits

### ✅ API Design Principles
- **AUTO-DETECT** parameters when possible (e.g., org slug from API token)
- **LEVERAGE** 1:1 relationships in APIs to simplify user experience
- **MINIMIZE** required user input through intelligent defaults
- **RESEARCH** API endpoints to find auto-detection opportunities

### ✅ Logging Standards
```python
# ❌ DON'T USE for operational logging
print("Processing data...")

# ✅ USE proper logging
import logging
logger = logging.getLogger(__name__)
logger.info("Processing data...")
logger.error("Failed to process")

# ✅ KEEP print() for user-facing CLI output only
print("Usage: python script.py <args>")  # Help text - OK
print("✅ Success!")  # User results - OK
```

### ✅ Code Organization
- **REMOVE** duplicate/redundant files from utilities
- **DELETE** development/test files before production
- **MAINTAIN** clean directory structure:
  ```
  utility/
  ├── README.md          # Complete documentation
  ├── script.py          # Single working script
  └── requirements.txt   # Dependencies only
  ```

### ✅ Documentation Standards
- **UPDATE** README when CLI interface changes
- **INCLUDE** virtual environment setup instructions
- **PROVIDE** clear examples with real (sanitized) data
- **ACKNOWLEDGE** reviewer feedback in commit messages

### ✅ Code Review Response Protocol
1. **ADDRESS ALL** reviewer feedback, not just some
2. **RESEARCH** suggestions thoroughly (test API endpoints, etc.)
3. **TEST** all improvements before committing
4. **DOCUMENT** changes in commit messages with context
5. **UPDATE** all related documentation

---

## 🚫 Common Anti-Patterns to Avoid

### Security Violations
```python
# ❌ NEVER DO THIS
api_token = "abc123secrettoken"

# ✅ ALWAYS DO THIS  
api_token = os.getenv("API_TOKEN")
```

### Poor User Experience
```python
# ❌ DON'T force users to provide discoverable info
def main():
    org_slug = sys.argv[1]  # User must know this

# ✅ DO auto-detect when possible
def main():
    org_slug = get_org_from_token(api_token)  # Discovered automatically
```

### Inappropriate Logging
```python
# ❌ DON'T use print for internal operations
print(f"Making API call to {url}")

# ✅ DO use logging for operations
logger.info(f"Making API call to {url}")
```

---

## 📝 Commit Message Standards

**Format for Semgrep utilities:**
```
[Action]: Brief description - addresses reviewer feedback

• Bullet point details of changes
• Reference reviewer by @username when applicable  
• Explain the "why" not just the "what"

Addresses feedback about [specific concern].

🤖 Generated with [Claude Code](https://claude.ai/code)

Co-Authored-By: Claude <noreply@anthropic.com>
```

**Examples:**
- `SECURITY: Remove hardcoded API token from test files`
- `Implement auto-detection of organization slug - addresses reviewer feedback`
- `Address PR feedback: Clean up utility structure and improve Python best practices`

---

## 🔍 Pre-Commit Checklist

Before any commit to Semgrep utilities:

- [ ] No hardcoded secrets anywhere in code
- [ ] Proper logging (not print statements for operations)
- [ ] Virtual environment recommended in setup
- [ ] Clean directory structure (no dev/test files)
- [ ] README updated to match code changes
- [ ] All reviewer feedback addressed
- [ ] Changes tested with actual API calls
- [ ] Commit message explains context and reasoning

---

## 🎯 Quality Gates

**For Claude Code to follow:**

1. **ALWAYS** scan for hardcoded secrets before any commit
2. **ALWAYS** use logging module for operational messages
3. **ALWAYS** recommend virtual environments in Python projects
4. **ALWAYS** research API auto-detection opportunities
5. **ALWAYS** address ALL reviewer feedback, not partial
6. **ALWAYS** test changes with real API calls when possible
7. **ALWAYS** update documentation when CLI changes

---

## 📞 Emergency Protocols

**If secrets are committed:**
1. **IMMEDIATELY** revoke the leaked token
2. **FIX** all hardcoded references to use environment variables
3. **COMMIT** security fix with clear "SECURITY:" prefix
4. **TEST** that token is actually revoked via API calls

**If reviewer feedback is missed:**
1. **ACKNOWLEDGE** the oversight in next commit
2. **RESEARCH** and implement the suggestion properly
3. **TEST** the improvement thoroughly
4. **DOCUMENT** the change addresses the specific feedback

---

*This document was created based on lessons learned from PR #129 in semgrep-utilities repository. Update as new standards emerge.*
