## What are URL Transformations?

URL transformations let you automatically modify URLs before they open in your browser. Instead of just routing URLs to different browsers, you can change the URLs themselves—redirect to privacy-friendly alternatives, remove tracking parameters, or convert web links to open directly in native apps.

## Why Use URL Transformations?

### Privacy Protection
Automatically redirect tracking-heavy websites to privacy-respecting alternatives:
- Twitter → Nitter
- YouTube → Invidious
- Reddit → Old Reddit or Teddit

### Remove Tracking Parameters
Strip out `utm_source`, `fbclid`, `ref`, and other tracking junk that clutters your URLs.

### Open in Native Apps
Convert web URLs to app URLs so links open directly in Slack, Notion, or GitHub Desktop instead of the browser.

### Simplify Long URLs
Extract the important parts from complex URLs—like getting just the video ID from a YouTube link.

---

## Understanding Transformation Types

Proxly offers two ways to transform URLs:

| Type | Best For | Difficulty |
|------|----------|------------|
| **Template** | Simple replacements, swapping domains, removing query strings | Easy |
| **JavaScript** | Conditional logic, complex parsing, multiple transformations | Intermediate |

**Start with templates**—they cover most use cases and are faster to write. Switch to JavaScript only when you need conditional logic or complex string manipulation.

---

## Getting Started: Your First Transformation

### Step 1: Create or Edit a Rule

1. Open Proxly settings
2. Go to the **Rules** section
3. Either create a new rule or edit an existing one
4. Scroll down to find the **URL Transformation** section

### Step 2: Enable Transformation

1. Toggle on **Enable URL Transformation**
2. Choose your transformation type: **Template** or **JavaScript**


### Step 3: Write Your Transformation

Enter your transformation logic in the code editor. See examples below for common patterns.

### Step 4: Test Your Transformation

1. Enter a test URL in the preview field
2. Click **Preview** to see the result
3. Verify the transformed URL is correct
4. Check the execution time (shown in milliseconds)

### Step 5: Save and Test

Save your rule and test it with a real URL to make sure it works as expected.

---

## Template Transformations

Templates use a simple `{variable}` syntax to build new URLs from parts of the original URL.

### Available Variables

| Variable | What It Contains | Example |
|----------|-----------------|---------|
| `{scheme}` | Protocol | `https` |
| `{host}` | Domain name | `twitter.com` |
| `{port}` | Port number (if any) | `8080` |
| `{path}` | Path after domain | `/username/status/123` |
| `{query}` | Query string with `?` | `?v=abc123&list=xyz` |
| `{fragment}` | Hash/anchor with `#` | `#comments` |

### Advanced Variables

#### Extract a Query Parameter: `{query:name}`

Pull out a specific parameter from the query string.

**Example**: Extract YouTube video ID
```
Input:  https://youtube.com/watch?v=dQw4w9WgXcQ&list=favorites
        {query:v} = dQw4w9WgXcQ
```

#### Extract a Path Segment: `{pathComponent:index}`

Get a specific part of the path by position (starting from 0).

**Example**: Get GitHub username and repo
```
Input:  https://github.com/anthropics/claude-code/issues/42
        Path: /anthropics/claude-code/issues/42

        {pathComponent:0} = anthropics
        {pathComponent:1} = claude-code
        {pathComponent:2} = issues
        {pathComponent:3} = 42
```

---

## Template Examples

### Redirect Twitter to Nitter

**Purpose**: Open Twitter links in Nitter for a privacy-friendly experience.

```
{scheme}://nitter.net{path}
```

| Before | After |
|--------|-------|
| `https://twitter.com/elonmusk` | `https://nitter.net/elonmusk` |
| `https://twitter.com/nasa/status/123` | `https://nitter.net/nasa/status/123` |

---

### Remove All Tracking Parameters

**Purpose**: Strip tracking junk from URLs.

```
{scheme}://{host}{path}
```

| Before | After |
|--------|-------|
| `https://example.com/article?utm_source=twitter&utm_campaign=summer` | `https://example.com/article` |
| `https://shop.com/product?ref=email&fbclid=abc123` | `https://shop.com/product` |

**Note**: This removes ALL query parameters. If you need to keep some, use JavaScript instead.

---

### YouTube to Embed Player

**Purpose**: Open YouTube videos in the minimal embed player.

```
https://youtube.com/embed/{query:v}
```

| Before | After |
|--------|-------|
| `https://youtube.com/watch?v=dQw4w9WgXcQ&list=xyz` | `https://youtube.com/embed/dQw4w9WgXcQ` |
| `https://www.youtube.com/watch?v=abc123` | `https://youtube.com/embed/abc123` |

---

### Google Search to DuckDuckGo

**Purpose**: Redirect Google searches to DuckDuckGo.

```
https://duckduckgo.com/?q={query:q}
```

| Before | After |
|--------|-------|
| `https://google.com/search?q=swift+programming&source=hp` | `https://duckduckgo.com/?q=swift+programming` |

---

### GitHub Repository to API Endpoint

**Purpose**: Convert GitHub web URLs to API URLs for developer tools.

```
https://api.github.com/repos/{pathComponent:0}/{pathComponent:1}
```

| Before | After |
|--------|-------|
| `https://github.com/anthropics/claude-code` | `https://api.github.com/repos/anthropics/claude-code` |
| `https://github.com/apple/swift/issues/123` | `https://api.github.com/repos/apple/swift` |

---

## JavaScript Transformations

JavaScript transformations give you full programming power for complex logic. Your script receives an `input` object and must return a URL string.

### The `input` Object

Your JavaScript code has access to all URL components:

```javascript
input = {
  url: "https://example.com:8080/path?foo=bar#section",
  scheme: "https",
  host: "example.com",
  port: 8080,           // null if not specified
  path: "/path",
  query: "?foo=bar",
  fragment: "#section",
  queryParams: {        // Parsed query parameters
    "foo": "bar"
  }
}
```

### Basic JavaScript Pattern

Always include a fallback that returns the original URL:

```javascript
if (someCondition) {
  return transformedUrl;
}
return input.url;  // Fallback: return original
```

---

## JavaScript Examples

### Reddit: Mobile to Old Reddit

**Purpose**: Convert any Reddit URL to old.reddit.com.

```javascript
if (input.host.includes('reddit.com')) {
  return input.url
    .replace('m.reddit.com', 'old.reddit.com')
    .replace('www.reddit.com', 'old.reddit.com')
    .replace('reddit.com', 'old.reddit.com');
}
return input.url;
```

| Before | After |
|--------|-------|
| `https://www.reddit.com/r/swift` | `https://old.reddit.com/r/swift` |
| `https://m.reddit.com/r/apple` | `https://old.reddit.com/r/apple` |

---

### Keep Only Specific Query Parameters

**Purpose**: Remove tracking parameters but keep useful ones like `id` and `page`.

```javascript
var params = input.queryParams;
var keep = [];

if (params.id) keep.push('id=' + params.id);
if (params.page) keep.push('page=' + params.page);
if (params.q) keep.push('q=' + params.q);

var newQuery = keep.length > 0 ? '?' + keep.join('&') : '';
return input.scheme + '://' + input.host + input.path + newQuery;
```

| Before | After |
|--------|-------|
| `https://shop.com/products?id=123&utm_source=fb&page=2` | `https://shop.com/products?id=123&page=2` |

---

### YouTube to Invidious (Privacy Frontend)

**Purpose**: Redirect YouTube to a privacy-respecting frontend with validation.

```javascript
if (input.host.includes('youtube.com') || input.host.includes('youtu.be')) {
  var videoId = input.queryParams.v;

  // Handle youtu.be short links
  if (input.host === 'youtu.be') {
    videoId = input.path.substring(1); // Remove leading /
  }

  // Validate video ID format (11 characters)
  if (videoId && /^[a-zA-Z0-9_-]{11}$/.test(videoId)) {
    return 'https://invidious.snopyta.org/watch?v=' + videoId;
  }
}
return input.url;
```

| Before | After |
|--------|-------|
| `https://youtube.com/watch?v=dQw4w9WgXcQ` | `https://invidious.snopyta.org/watch?v=dQw4w9WgXcQ` |
| `https://youtu.be/dQw4w9WgXcQ` | `https://invidious.snopyta.org/watch?v=dQw4w9WgXcQ` |

---

### Multi-Site Privacy Redirector

**Purpose**: One rule to redirect multiple sites to privacy alternatives.

```javascript
// Privacy-friendly alternatives
var alternatives = {
  'twitter.com': 'nitter.net',
  'www.twitter.com': 'nitter.net',
  'reddit.com': 'old.reddit.com',
  'www.reddit.com': 'old.reddit.com',
  'm.reddit.com': 'old.reddit.com',
  'instagram.com': 'bibliogram.art',
  'www.instagram.com': 'bibliogram.art'
};

var newHost = alternatives[input.host];
if (newHost) {
  return input.scheme + '://' + newHost + input.path + input.query + input.fragment;
}

return input.url;
```

**Tip**: Create this as a catch-all rule with low priority so it applies to any matching domain.

---

### Archive Paywalled Articles

**Purpose**: Redirect paywalled sites to web archive versions.

```javascript
var paywallSites = [
  'medium.com',
  'nytimes.com',
  'wsj.com',
  'washingtonpost.com',
  'businessinsider.com'
];

var isPaylwalled = paywallSites.some(function(site) {
  return input.host.includes(site);
});

if (isPaylwalled) {
  return 'https://archive.is/' + input.url;
}

return input.url;
```

| Before | After |
|--------|-------|
| `https://medium.com/@user/article-123` | `https://archive.is/https://medium.com/@user/article-123` |

---

## Common Patterns and Tips

### Always Include a Fallback

Every JavaScript transformation should end with `return input.url;` to handle unexpected cases:

```javascript
// Good
if (condition) {
  return newUrl;
}
return input.url;

// Bad - may return undefined
if (condition) {
  return newUrl;
}
// No fallback!
```

### Check Values Before Using Them

Query parameters might not exist:

```javascript
// Good
var videoId = input.queryParams.v;
if (videoId) {
  return 'https://example.com/' + videoId;
}

// Bad - videoId might be undefined
return 'https://example.com/' + input.queryParams.v;
```

### Test Edge Cases

Test your transformations with:
- URLs without query strings
- URLs with unusual characters
- Very long URLs
- URLs from different subdomains

### Performance Considerations

- Templates execute in under 0.04ms
- JavaScript executes in under 0.5ms
- Avoid complex loops in JavaScript
- Scripts timeout after 1 second

---

## Troubleshooting

### "Unknown variable" Error

You used a variable that doesn't exist.

**Fix**: Check spelling. Valid variables are: `scheme`, `host`, `port`, `path`, `query`, `fragment`, `query:paramName`, `pathComponent:index`

### "Invalid URL result" Error

The transformation produced an invalid URL.

**Fix**: Make sure your result includes a scheme (`https://`, `http://`, etc.) and a valid host.

### "Script returned null or undefined" Error

Your JavaScript didn't return a value.

**Fix**: Add `return input.url;` at the end of your script as a fallback.

### Transformation Not Working

1. **Check the rule is enabled** - The toggle should be on
2. **Check the rule matches** - Your domain pattern must match the URL
3. **Test in preview** - Use the preview feature to see what's happening
4. **Check priority** - A higher priority rule might be taking precedence

### URL Opens Unchanged

1. **Check circular transformation** - Your transformation might return the same URL
2. **Check conditions** - JavaScript conditions might not be triggering
3. **Check the preview** - Verify the transformation works in the editor

---
## Custom URL Scheme Target

When your transformation produces a custom URL scheme (like `menubarx://`, `slack://`, or `notion://`), you need to select **Custom URL Scheme** as the target instead of a browser.

### What is the Custom URL Scheme Target?

The Custom URL Scheme target tells Proxly to open the transformed URL directly through macOS, without routing it to a browser. This allows macOS to send the URL to whatever app handles that custom scheme.

### When to Use It

Use the Custom URL Scheme target when your transformation:
- Converts `https://` URLs to app-specific schemes (e.g., `slack://`, `notion://`, `menubarx://`)
- Creates URLs for apps that aren't browsers
- Produces URLs that shouldn't be opened in any browser

### How to Set It Up

1. **Create a rule** with a domain pattern that matches URLs you want to transform
2. **Enable URL Transformation** and write your transformation logic
3. **Select "Custom URL Scheme"** as the target (appears in the browser selection area when transformation is enabled)

*[Screenshot: Custom URL Scheme option in browser selector]*

### Example: MenuBarX Integration

MenuBarX is a menu bar browser that accepts URLs via a custom scheme. Here's how to open Google in a small MenuBarX window:

**Rule Setup**:
- **Domain**: `*.google.com`
- **Transformation Type**: JavaScript
- **Target**: Custom URL Scheme

**Transformation Code**:
```javascript
return 'menubarx://open/?xurl=' + encodeURIComponent(input.url) + '&xwidth=300&xheight=600&xbar=1';
```

| Input | Output |
|-------|--------|
| `https://google.com` | `menubarx://open/?xurl=https%3A%2F%2Fgoogle.com&xwidth=300&xheight=600&xbar=1` |

### Example: Open Links in Obsidian

Transform web URLs to open notes in Obsidian:

```javascript
// Convert a wiki-style URL to Obsidian
if (input.host === 'my-wiki.example.com') {
  var noteName = input.path.replace('/wiki/', '');
  return 'obsidian://open?vault=MyVault&file=' + encodeURIComponent(noteName);
}
return input.url;
```

### Important: Avoid Infinite Loops

**Problem**: If your transformation doesn't change the URL (e.g., the JavaScript condition doesn't match), and you're using the Custom URL Scheme target with an `https://` URL, macOS will route it back to Proxly, causing an infinite loop.

**Proxly handles this automatically**: When a "circular transformation" is detected (URL unchanged after transformation), Proxly uses your fallback browser settings instead of the Custom URL Scheme target. You'll see a warning in the logs:

```
[WARNING] Circular transformation with Custom URL Scheme target detected for rule 'my rule'. Using fallback behavior to prevent infinite loop.
```

**Best Practice**: Make your domain pattern specific to the URLs you actually want to transform:

```
# Good: Only matches Google
*.google.com

# Risky: Matches everything, transformation might not apply to all URLs
*
```

### Custom URL Scheme vs Native App Transformation

Proxly offers two ways to open links in apps:

| Feature | Custom URL Scheme | Native App Transformation |
|---------|-------------------|---------------------------|
| **Setup** | Write JavaScript/Template transformation | Select from preset apps |
| **Flexibility** | Full control over URL format | Limited to supported patterns |
| **Use Case** | Any app with URL scheme | Supported apps (Slack, Notion, etc.) |
| **Complexity** | Intermediate | Easy |

Use **Custom URL Scheme** when you need full control over the URL format or when working with apps not in the Native App presets.

---

## Combining Transformations with Other Features

### With Domain Rules

Create a domain rule that matches specific sites, then add a transformation:

1. **Rule Type**: Domain
2. **Pattern**: `*.twitter.com`
3. **Browser**: Your preferred browser
4. **Transformation**: Redirect to Nitter

### With Time-Based Rules

Apply different transformations at different times:

1. **Work Hours Rule**: No transformation (use work tracking)
2. **Personal Hours Rule**: Add privacy transformations

### With Focus Modes

Use Focus Mode rules to automatically enable privacy redirects during personal time.

---

## Frequently Asked Questions

### Can I chain multiple transformations?

No, each rule applies one transformation. If you need multiple changes, combine them in a single JavaScript transformation.

### Do transformations affect all URLs?

Transformations only apply when the rule matches (based on domain, time, or focus mode). They don't affect URLs that don't match your rules.

### What happens if the transformation fails?

If a transformation produces an error, Proxly opens the original URL unchanged and logs the error for debugging.

### Can transformations access the network?

No. JavaScript transformations run in a sandbox without network access. They can only work with the input URL.

### How do I debug transformations?

Use the preview feature in the rule editor. Enter test URLs and see the exact output, including any errors.

---

## Quick Reference

### Template Variables

```
{scheme}           → https
{host}             → example.com
{port}             → 8080
{path}             → /path/to/page
{query}            → ?param=value
{fragment}         → #section
{query:paramName}  → value of paramName
{pathComponent:0}  → first path segment
```

### JavaScript Input Object

```javascript
input.url          // Full URL string
input.scheme       // "https"
input.host         // "example.com"
input.port         // 8080 or null
input.path         // "/path/to/page"
input.query        // "?param=value"
input.fragment     // "#section"
input.queryParams  // {"param": "value"}
```

### Common Transformation Patterns

| Goal | Template | JavaScript |
|------|----------|------------|
| Change domain | `{scheme}://newdomain.com{path}` | `input.url.replace(input.host, 'new.com')` |
| Remove tracking | `{scheme}://{host}{path}` | Build URL without query params |
| Extract parameter | `https://site.com/{query:v}` | `input.queryParams.v` |
| Open in app | N/A | `input.url.replace('https://', 'app://')` |
| Conditional change | N/A | `if (condition) return newUrl;` |

### Target Types

| Target | When to Use |
|--------|-------------|
| **Browser** | Normal transformed URLs (https://, http://) |
| **Custom URL Scheme** | Transformed URLs with custom schemes (slack://, menubarx://, etc.) |
| **Drop URL (Block)** | Block URLs entirely |
| **Show Browser Chooser** | Let user pick browser each time |

**Tip**: The "Custom URL Scheme" option only appears when URL Transformation is enabled.

