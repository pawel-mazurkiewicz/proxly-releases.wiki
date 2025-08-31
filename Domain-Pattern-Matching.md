## Domain Pattern Matching

Proxly supports flexible domain pattern matching to give you precise control over URL routing. You can use simple exact matches, powerful wildcards, or full regular expressions depending on your needs.

### Pattern Types

#### 1. Exact Match
The simplest pattern type matches domains exactly as specified.

```
example.com        → matches only example.com
work.company.com   → matches only work.company.com
```

#### 2. Wildcard Patterns
Use `*` as a wildcard to match multiple domains with similar patterns.

**Subdomain Wildcards:**
```
*.example.com      → matches sub.example.com, mail.example.com, api.example.com
*.github.io        → matches username.github.io, project.github.io
```

**TLD Wildcards:**
```
example.*          → matches example.com, example.org, example.net
mysite.*           → matches mysite.dev, mysite.co.uk
```

**Partial Wildcards:**
```
sub*.example.com   → matches subdomain.example.com, sub123.example.com
mail*.google.com   → matches mail.google.com, mail-inbox.google.com
```

#### 3. Regular Expression Patterns
For advanced users, Proxly supports full regular expressions with two syntax options:

**Slash Notation (Traditional Regex Style):**
```
/^.*\.(github|gitlab)\.io$/           → GitHub Pages or GitLab Pages sites
/^(mail|calendar)\.google\.com$/      → Specific Google services only
/^.*\.edu$/                          → Any educational institution domain
```

**Prefix Notation (Simpler Syntax):**
```
regex:.*\.(edu|org)$                 → Educational and organization domains
regex:(facebook|instagram|threads)\.com → Meta platform domains
regex:^[a-z]+\.amazonaws\.com$       → AWS service domains
```

### Real-World Examples

Here are some practical examples of how to use these patterns:

**Development Workflow:**
```
*.localhost        → Route local development sites to Chrome
*.dev              → Route .dev domains to Firefox Developer Edition
/^.*\.staging\..*/ → Route staging environments to Safari
```

**Work vs Personal:**
```
*.company.com      → Route company domains to work browser
regex:.*\.(gmail|youtube|reddit)\.com → Route personal sites to personal browser
```

**Educational Content:**
```
regex:.*\.(edu|org)$     → Route educational sites to research browser
*.wikipedia.*            → Route Wikipedia to dedicated browser
```

**Cloud Services:**
```
/^.*\.amazonaws\.com$/   → Route AWS console to work browser
regex:.*\.(azure|microsoft)\.com → Route Microsoft services
*.googleusercontent.com → Route Google Drive content
```

### Pattern Priority and Matching

When multiple domain patterns could match the same URL, Proxly uses this priority system:

1. **Rule Priority:** Higher priority rules are evaluated first
2. **Pattern Specificity:** Longer, more specific patterns take precedence
3. **Pattern Type:** No inherent preference between exact, wildcard, or regex

**Example Priority Resolution:**
```
Priority 10: mail.google.com         → Exact match (most specific)
Priority 5:  *.google.com            → Wildcard match  
Priority 3:  regex:.*\.com$          → Regex match (least specific)
```

For the URL mail.google.com, the rule with priority 10 is chosen because it has the highest priority. If multiple rules shared the same highest priority, the most specific pattern (the one with the longest condition string) would be selected as a tie-breaker.

### Tips and Best Practices

**Performance:**
- Use exact matches when possible for best performance
- Wildcards are faster than regex patterns
- Complex regex patterns may slightly impact URL processing speed

**Pattern Design:**
- Start with simple patterns and add complexity as needed
- Test patterns using the built-in validation tools
- Use descriptive rule names to remember complex patterns

**Common Patterns:**
```
Social Media:    regex:(facebook|instagram|twitter|linkedin)\.com
Google Services: /^(mail|calendar|drive|docs)\.google\.com$/
Development:     *.localhost|*.dev|*.test
Cloud Platforms: regex:.*\.(amazonaws|azure|googleapis)\.com
```

**Avoiding Conflicts:**
- Use different priorities for overlapping patterns
- More specific patterns should have higher priorities
- Test your rules with actual URLs to ensure correct matching


This flexible pattern matching system allows you to create simple rules for basic needs or sophisticated routing logic for complex workflows, all while maintaining excellent performance and reliability.
