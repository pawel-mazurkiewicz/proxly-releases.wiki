# Custom Browser Ordering - User Guide

**Quick Start**: Press numbers 1-9 to open your favorite browsers in the order YOU choose!

---

## What is Custom Browser Ordering?

Custom Browser Ordering lets you control the exact order your browsers appear in Proxly. This means:

- **Keyboard shortcuts** (1-9) open YOUR favorite browsers, not just alphabetically
- **Your order stays the same** even when you refresh the browser list or restart Proxly
- **Profile ordering** (advanced users) lets you put specific Chrome profiles at the top

### Why This Matters

**Before**: Pressing "1" always opened Arc Browser (alphabetically first)
**After**: Pressing "1" opens YOUR favorite browser - Safari, Chrome, or whatever you choose!

---

## Quick Start Guide

### Step 1: Open Browser Management

1. Click the **Proxly menu bar icon**
2. Select **Manage Browsers** from the menu

![Browser Management Menu](images/browser-order-menu.png) _(Screenshot placeholder)_

### Step 2: Drag to Reorder

1. **Click and hold** on any browser card
2. **Drag it up or down** to your preferred position
3. See the **position numbers** (1, 2, 3...) update as you drag
4. **Release** to save the new order

![Drag and Drop Demo](images/browser-order-drag.gif) _(Animation placeholder)_

### Step 3: Test Your Order

1. Click **Done** to close the window
2. Trigger a URL (click a link)
3. When the browser selection appears, press **"1"**
4. Your #1 browser opens! 🎉

---

## Understanding Browser Order

### Position Numbers

Each browser shows its position number (1-9) in a small circle:

```
🔵 1  Safari          ← Your #1 browser (press "1" to open)
🔵 2  Chrome          ← Your #2 browser (press "2" to open)
🔵 3  Firefox         ← Your #3 browser (press "3" to open)
```

### Keyboard Shortcuts

When a URL is triggered, press these keys to open a specific browser:

- **1** → Opens browser in position 1
- **2** → Opens browser in position 2
- **3** → Opens browser in position 3
- ...and so on up to **9**

**Tip**: Put your most-used browser in position 1!

---

## Common Tasks

### Make Safari Your Default #1 Browser

**Problem**: Chrome is currently #1, but you prefer Safari

**Solution**:
1. Open **Manage Browsers**
2. Find **Safari** in the list
3. **Drag Safari** to the top (above Chrome)
4. Safari is now #1! Press "1" to open Safari

### Swap Two Browsers

**Example**: Swap positions of Chrome (#2) and Firefox (#3)

**Solution**:
1. Open **Manage Browsers**
2. Drag **Chrome** down past Firefox
3. Chrome is now #3, Firefox is now #2
4. Done!

### Add a Newly Installed Browser

**What happens**: New browsers automatically appear at the bottom

**Example**: You install Microsoft Edge
- Edge appears at the end of your list (e.g., position 5)
- Your existing order (Safari, Chrome, Firefox, Brave) stays the same
- If you want Edge higher, drag it up!

### Remove a Browser from the List

**What happens**: When you uninstall a browser, Proxly automatically removes it

**Example**: You uninstall Firefox (position 3)
- Firefox disappears from the list
- Browsers after it move up (position 4 becomes 3, etc.)
- Your custom order is preserved

### Reset to Alphabetical Order

**When to use**: You want to start over with alphabetical ordering

**Solution**:
1. Open **Manage Browsers**
2. Click the **Reset Order** button (↻ icon)
3. Browsers return to alphabetical order (Arc, Brave, Chrome, Firefox, Safari...)

---

## Advanced: Profile Ordering

**Note**: This feature requires enabling "Profile Features" in Proxly Settings.

### What Are Profiles?

Browser profiles let you separate work, personal, and other contexts:
- **Chrome Work Profile** → Work email, bookmarks, extensions
- **Chrome Personal Profile** → Personal email, different bookmarks
- **Safari** → General browsing

### Enable Profile Features

1. Open **Proxly Settings**
2. Find **Profile Features** section
3. Toggle **Enable Profile Features** to ON
4. Restart Proxly (if prompted)

### Expand Browser to See Profiles

1. Open **Manage Browsers**
2. Find a browser with profiles (e.g., Chrome)
3. Click the **chevron arrow** (▶) next to the browser name
4. Profiles appear indented below the browser

![Profile Expansion](images/browser-order-profiles.png) _(Screenshot placeholder)_

### Reorder Profiles

**You can drag profiles anywhere** - not just under their parent browser!

**Example**: Put Chrome Work Profile at the top
1. Open **Manage Browsers**
2. Expand **Chrome** to see profiles
3. Drag **Chrome Work Profile** to position 1
4. Now it appears in your list like this:

```
🔵 1  Chrome (Work Profile)    ← Press "1" for Chrome with Work profile
🔵 2  Safari                    ← Press "2" for Safari
🔵 3  Chrome (Personal Profile) ← Press "3" for Chrome with Personal profile
🔵 4  Firefox                   ← Press "4" for Firefox
```

### Interleaving Profiles with Browsers

**"Interleaving"** means mixing profiles and browsers in any order.

**Example Use Case**: Developer who switches contexts frequently
```
1. Chrome (Work Profile)    ← Work email and docs
2. Safari                   ← Personal browsing
3. Chrome (Dev Profile)     ← Testing websites
4. Firefox                  ← Backup browser
5. Chrome (Personal)        ← Personal email
```

**How to create this order**:
1. Expand Chrome to see all profiles
2. Drag **Chrome Work Profile** to position 1
3. Drag **Safari** to position 2
4. Drag **Chrome Dev Profile** to position 3
5. Drag **Firefox** to position 4
6. Leave **Chrome Personal Profile** at position 5

---

## Tips & Tricks

### Tip 1: Put Your Most-Used Browser First

**Why**: Pressing "1" is the fastest way to open a browser
**Example**: If you use Safari 90% of the time, make it #1

### Tip 2: Group Related Browsers

**Example**: Put all Chrome profiles together
```
1. Safari (general use)
2. Chrome (Work)
3. Chrome (Personal)
4. Chrome (Dev)
5. Firefox (testing)
```

### Tip 3: Hide Browsers You Never Use

**Why**: Hidden browsers don't get keyboard shortcuts
**How**: Toggle the switch next to the browser to hide it

**Example**: You have 7 browsers but only use 3
- Hide the 4 browsers you never use
- Only 3 browsers appear in selection panel
- Shortcuts 1-3 map to your 3 favorite browsers

### Tip 4: Use Visibility + Order Together

**Best Practice**: Combine hiding and ordering for perfect shortcuts

**Example Setup**:
- **Visible + Ordered**: Safari (#1), Chrome (#2), Firefox (#3)
- **Hidden**: Arc, Brave, Edge, Opera (not in shortcuts)
- **Result**: Clean shortcuts 1-3 for your daily browsers

### Tip 5: Profile Shortcuts for Context Switching

**Use Case**: Quickly switch between work and personal

**Setup**:
```
1. Chrome (Work)      ← Press "1" for work email
2. Chrome (Personal)  ← Press "2" for personal email
3. Safari             ← Press "3" for general browsing
```

**Workflow**: When a link opens, press "1" for work or "2" for personal!

---

## Frequently Asked Questions

### Does custom order work with keyboard shortcuts?

**Yes!** That's the main point. Keys 1-9 map directly to your custom order.

### Does my order sync between Macs?

**No, not yet.** Custom order is stored locally on each Mac because:
- Different Macs may have different browsers installed
- Profile locations differ between machines

Future versions may add opt-in sync.

### What happens when I refresh the browser list?

**Your custom order is preserved!**

When you refresh (Settings → Refresh Browser List):
- Existing browsers stay in your custom order
- New browsers appear at the end
- Uninstalled browsers are removed
- Order automatically saved

### Can I export my custom order?

**Not yet.** This is planned for a future version.

You'll be able to:
- Export order to a file
- Import order on another Mac
- Share order configurations

### How many browsers can I order?

**Unlimited browsers**, but only the first 9 get keyboard shortcuts (1-9).

**Best Practice**: Put your top 9 favorite browsers at the top.

### Do I need Profile Features enabled?

**No, not for basic browser ordering.**

Profile Features are only needed if you want to:
- Reorder specific browser profiles
- Put profiles in different positions (interleaving)
- Access profiles via keyboard shortcuts

Basic browser ordering works without Profile Features.

### Can I reorder profiles WITHOUT enabling Profile Features?

**No.** Profile Features must be enabled to:
- See profiles in Manage Browsers
- Drag profiles to reorder them
- Use keyboard shortcuts for specific profiles

### What if I make a mistake?

**Easy fixes**:
- **Wrong order**: Just drag again to fix it
- **Complete reset**: Click "Reset Order" button (returns to alphabetical)
- **Hide browser accidentally**: Toggle the switch to show it again

### Why isn't my profile showing?

**Common causes**:

1. **Profile Features not enabled**
   - Solution: Enable in Settings → Profile Features

2. **Browser doesn't support profiles**
   - Safari doesn't have profiles (only Chrome, Edge, Brave, Firefox do)

3. **Profile directory not found**
   - Some browsers need to be opened once to create profile directory
   - Solution: Open the browser, then refresh Proxly's browser list

4. **Wrong browser selected**
   - Make sure you're expanding the correct browser

### Can I use keyboard shortcuts for profiles?

**Yes, when Profile Features are enabled!**

Keyboard shortcuts 1-9 map to your custom order including profiles.

**Example**:
```
1. Chrome (Work Profile)   ← Press "1"
2. Safari                  ← Press "2"
3. Chrome (Personal)       ← Press "3"
```

---

## Troubleshooting

### Problem: Custom order resets after restart

**Possible causes**:
- Proxly doesn't have permission to save settings
- Disk full or read-only filesystem

**Solution**:
1. Check free disk space (Proxly needs minimal space for settings)
2. Try reordering again and verify it saves

### Problem: Keyboard shortcut "1" opens wrong browser

**Diagnosis**:
1. Open **Manage Browsers**
2. Check which browser is at position 1
3. Check if any browsers are hidden (hidden browsers don't get shortcuts)

**Solutions**:
- Drag your desired browser to position 1
- Unhide browsers if needed (they may be hidden)
- Close and reopen Proxly to refresh

### Problem: Profiles not showing up

**Solution checklist**:
1. ✅ Profile Features enabled? (Settings → Profile Features)
2. ✅ Browser supports profiles? (Chrome, Edge, Brave, Firefox do; Safari doesn't)
3. ✅ Browser has been opened at least once? (Creates profile directory)
4. ✅ Clicked the chevron arrow (▶) to expand the browser?

**Still not working?**
1. Quit Proxly completely
2. Open the browser (e.g., Chrome) and verify profiles exist
3. Restart Proxly
4. Open Manage Browsers and expand the browser

### Problem: Drag and drop not working

**Possible causes**:
- VoiceOver enabled (use Move Up/Down actions instead)
- Mouse/trackpad issue

**Solutions**:
- If using VoiceOver: Use rotor actions "Move Up" and "Move Down"
- Try clicking and holding for 1 second before dragging
- Try using a different mouse/trackpad
- Restart Proxly

### Problem: Browser disappeared from list

**Common reasons**:

1. **Browser was uninstalled**
   - Proxly automatically removes uninstalled browsers
   - Solution: Reinstall the browser

2. **Browser was hidden**
   - Check the toggle switch is ON (green)
   - Solution: Toggle the switch to show it

3. **Browser moved down the list**
   - Scroll down to find it
   - May have been pushed down when reordering

### Problem: "Reset Order" button doesn't work

**Solution**:
1. Close Manage Browsers window
2. Quit Proxly completely (Cmd+Q)
3. Reopen Proxly
4. Try Reset Order again

If still not working:
1. Go to Settings → Advanced
2. Look for "Reset Browser Order" or similar
3. Contact support with details

---

## Accessibility

### VoiceOver Support

Proxly's browser ordering is fully accessible with VoiceOver.

#### Navigating Browser List

1. Open **Manage Browsers** (VoiceOver announces: "Browser Management popup")
2. Use **VO+Right Arrow** to navigate through browsers
3. VoiceOver announces: "Safari - Browser at position 1 of 5 - Visible"

#### Reordering with VoiceOver

**Method 1: Rotor Actions** (Recommended)
1. Navigate to a browser
2. Open **VoiceOver rotor** (VO+U)
3. Select **Actions**
4. Choose **Move Up** or **Move Down**
5. VoiceOver confirms: "Moved Safari to position 2"

**Method 2: Drag and Drop**
1. Navigate to a browser
2. Press **VO+Command+Shift+D** to start drag
3. Navigate to destination
4. Press **VO+Command+Shift+D** again to drop

#### Profile Expansion

1. Navigate to browser with profiles
2. VoiceOver announces: "Chrome, button, Expand Profiles"
3. Press **VO+Space** to expand
4. VoiceOver announces: "Expanded, showing 3 profiles"
5. Use **VO+Right Arrow** to navigate profiles

### Keyboard-Only Navigation

**Without VoiceOver** (for keyboard power users):

1. **Tab** to navigate through browsers
2. **Space** to toggle visibility switches
3. **Return** to expand/collapse profiles
4. **Rotor actions** appear in right-click context menu:
   - Right-click (or Fn+Control+Click)
   - Select "Move Up" or "Move Down"

---

## Quick Reference Card

### Browser Ordering Basics

| Action | How To |
|--------|--------|
| Open browser management | Menu bar icon → Settings → Manage Browsers |
| Reorder browser | Drag browser card up or down |
| Use keyboard shortcut | Press 1-9 when URL triggers |
| Reset to alphabetical | Click "Reset Order" button |
| Hide browser | Toggle switch off (gray) |
| Show browser | Toggle switch on (green) |

### Profile Ordering (Advanced)

| Action | How To |
|--------|--------|
| Enable profiles | Settings → Profile Features → ON |
| Expand profiles | Click chevron (▶) next to browser |
| Collapse profiles | Click chevron (▼) next to browser |
| Reorder profile | Drag profile card anywhere |
| Profile keyboard shortcut | Press 1-9 (works like browsers) |

### Accessibility

| Action | How To |
|--------|--------|
| Navigate with VoiceOver | VO+Right Arrow through list |
| Move up (VoiceOver) | Open rotor → Actions → Move Up |
| Move down (VoiceOver) | Open rotor → Actions → Move Down |
| Keyboard-only reorder | Right-click → Move Up/Down |

---

## Glossary

**Browser Card**: The rectangle showing a browser's icon, name, and position in the list

**Position Number**: The number (1-9) shown in a circle, indicating keyboard shortcut

**Custom Order**: Your personalized arrangement of browsers, different from alphabetical

**Interleaving**: Mixing profiles and browsers in any order (e.g., Chrome Work, Safari, Chrome Personal)

**Profile Features**: Advanced setting that enables profile-level ordering and shortcuts

**Hidden Browser**: Browser toggled off (gray switch) - doesn't appear in selection panel

**Visible Browser**: Browser toggled on (green switch) - appears in selection panel

**Reset Order**: Button that returns all browsers to alphabetical order

**Chevron Icon**: The arrow (▶ or ▼) that expands/collapses profiles under a browser

---

**Last Updated**: 2025-11-03
**Version**: 1.0
**For Proxly Version**: 1.5.0+