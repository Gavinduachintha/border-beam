# 🧪 Testing Guide: Custom Colors Feature

## Quick Start

The demo is now running at **http://localhost:5174/** 🚀

## Testing Options

### Option 1: View the Static Test Page (Current)
Open in your browser:
```
http://localhost:5174/test-custom-colors.html
```

This shows example color palettes and usage code snippets.

### Option 2: Test in the Main Demo (Live Animations)

The main demo is at `http://localhost:5174/` but to see custom colors in action, you need to temporarily modify the demo code:

#### Step 1: Open the demo App file
```bash
# Open in your editor
demo/src/App.tsx
```

#### Step 2: Find the examples section (around line 400+)
Look for the `rotateExamples` or `pulseExamples` sections.

#### Step 3: Add custom colors to any example

**Before:**
```tsx
<BorderBeam className="beam-host" size="md" colorVariant="colorful" theme={theme} active={rotateTabActive}>
  <MockChatInput />
</BorderBeam>
```

**After (with custom colors):**
```tsx
<BorderBeam 
  className="beam-host" 
  size="md" 
  customColors={['#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A']}
  theme={theme} 
  active={rotateTabActive}
>
  <MockChatInput />
</BorderBeam>
```

#### Step 4: Save and see it live!
The demo will hot-reload automatically and you'll see your custom colors in action! ✨

## Example Test Cases

### Test Case 1: Brand Colors (Vibrant)
```tsx
<BorderBeam customColors={['#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A']}>
  <MockChatInput />
</BorderBeam>
```

### Test Case 2: Monochrome
```tsx
<BorderBeam customColors={['#1a1a1a', '#4a4a4a', '#7a7a7a']}>
  <MockChatInput />
</BorderBeam>
```

### Test Case 3: Two Colors (Minimal)
```tsx
<BorderBeam customColors={['#FF5733', '#3357FF']}>
  <MockChatInput />
</BorderBeam>
```

### Test Case 4: With Other Props
```tsx
<BorderBeam 
  customColors={['#FF5733', '#33FF57', '#3357FF']}
  size="pulse-inner"
  strength={0.8}
  brightness={1.5}
>
  <MockWorkingCard />
</BorderBeam>
```

### Test Case 5: Different Sizes
```tsx
{/* Small size */}
<BorderBeam size="sm" customColors={['#635BFF', '#00D4FF', '#7A73FF']}>
  <MockIconButton />
</BorderBeam>

{/* Line variant */}
<BorderBeam 
  size="line" 
  customColors={['#FF6B6B', '#4ECDC4', '#45B7D1']}
  borderRadius={20}
>
  <MockSearchBar />
</BorderBeam>

{/* Pulse inner */}
<BorderBeam 
  size="pulse-inner" 
  customColors={['#238636', '#1f6feb', '#bc4c00']}
>
  <MockWorkingCard />
</BorderBeam>
```

## What to Look For

### ✅ Visual Checks
1. **Colors appear correctly** - The beam should show your custom colors
2. **Smooth animation** - The beam should rotate/pulse smoothly
3. **All size variants work** - Test md, sm, line, pulse-inner, pulse-outside
4. **Theme compatibility** - Try both dark and light themes
5. **No console errors** - Check browser console (F12)

### ✅ Functional Checks
1. **Strength control works** - Adjust strength slider (if in playground)
2. **Play/pause works** - Animation can be toggled
3. **Other props work** - brightness, saturation, hueRange still function
4. **Backward compatibility** - Existing `colorVariant` examples still work

## Quick Test Snippet

Want to test immediately? Replace **line 447** in `demo/src/App.tsx`:

```tsx
// Find this:
<BorderBeam className="beam-host" size="md" colorVariant="colorful" theme={theme} active={rotateTabActive}>

// Replace with this:
<BorderBeam 
  className="beam-host" 
  size="md" 
  customColors={['#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A']}
  theme={theme} 
  active={rotateTabActive}
>
```

Save and watch the magic happen! 🎨

## Troubleshooting

### Issue: "customColors prop doesn't exist"
**Solution:** Make sure you built the library first:
```bash
# From the root directory
npm run build
```

### Issue: "Colors not showing"
**Solution:** 
1. Check browser console for errors
2. Verify color format (use hex like `#FF5733` or rgb like `rgb(255, 87, 51)`)
3. Make sure you have at least 2 colors in the array

### Issue: "Demo won't start"
**Solution:**
```bash
cd demo
rm -rf node_modules
npm install
npm run dev
```

### Issue: "Changes not reflecting"
**Solution:**
1. Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)
2. Clear browser cache
3. Restart the dev server

## Testing Checklist

- [ ] Static test page loads at `/test-custom-colors.html`
- [ ] Main demo loads at `/`
- [ ] Added custom colors to at least one example
- [ ] Custom colors display correctly
- [ ] Animation runs smoothly
- [ ] Tested with different color counts (2, 3, 5+ colors)
- [ ] Tested with different size variants
- [ ] No console errors
- [ ] Backward compatibility verified (colorVariant still works)

## Color Palette Suggestions for Testing

### Warm Colors
```tsx
['#FF6B6B', '#FF8E53', '#FFA07A', '#FFB347', '#FF6347']
```

### Cool Colors
```tsx
['#4ECDC4', '#45B7D1', '#5DADE2', '#3498DB', '#2E86DE']
```

### Neon
```tsx
['#667eea', '#764ba2', '#f093fb', '#4facfe', '#00f2fe']
```

### Pastel
```tsx
['#FFB6C1', '#FFC0CB', '#E0BBE4', '#D4A5A5', '#FFDAB9']
```

### Tech/Modern
```tsx
['#635BFF', '#00D4FF', '#7A73FF', '#00BFFF', '#4169E1']
```

## Need Help?

Check these files for documentation:
- **README.md** - Main documentation
- **CUSTOM_COLORS_EXAMPLE.md** - Comprehensive examples
- **IMPLEMENTATION_SUMMARY.md** - Technical details

---

**Happy Testing! 🎨✨**

Demo running at: **http://localhost:5174/**
