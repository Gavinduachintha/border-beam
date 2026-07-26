# Custom Colors Feature Examples

This document demonstrates the new `customColors` feature added to BorderBeam.

## Basic Usage

### Brand Colors Example
```tsx
import { BorderBeam } from 'border-beam';

function BrandCard() {
  return (
    <BorderBeam customColors={['#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A']}>
      <div className="card">
        Your branded content here
      </div>
    </BorderBeam>
  );
}
```

### Monochrome Brand
```tsx
<BorderBeam customColors={['#1a1a1a', '#4a4a4a', '#7a7a7a']}>
  <Card>Grayscale branded content</Card>
</BorderBeam>
```

### Minimal Two-Color
```tsx
<BorderBeam customColors={['#FF5733', '#3357FF']}>
  <Card>Simple two-color gradient</Card>
</BorderBeam>
```

## Advanced Usage

### With Other Props
```tsx
<BorderBeam
  customColors={['#FF5733', '#33FF57', '#3357FF']}
  size="pulse-inner"
  strength={0.8}
  brightness={1.5}
  saturation={1.3}
>
  <Card>Custom colors with brightness and saturation adjustment</Card>
</BorderBeam>
```

### Different Size Variants

#### Small Size (sm)
```tsx
<BorderBeam
  customColors={['#FF6B6B', '#4ECDC4', '#45B7D1']}
  size="sm"
>
  <IconButton />
</BorderBeam>
```

#### Line Variant
```tsx
<BorderBeam
  customColors={['#FF5733', '#33FF57', '#3357FF', '#F0F']}
  size="line"
  borderRadius={20}
>
  <SearchBar />
</BorderBeam>
```

#### Pulse Inner
```tsx
<BorderBeam
  customColors={['#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A']}
  size="pulse-inner"
>
  <WorkingCard />
</BorderBeam>
```

#### Pulse Outside
```tsx
<BorderBeam
  customColors={['#FF5733', '#33FF57', '#3357FF']}
  size="pulse-outside"
>
  <ChatInput />
</BorderBeam>
```

## Color Format Support

The `customColors` prop accepts any valid CSS color format:

### Hex Colors
```tsx
<BorderBeam customColors={['#FF5733', '#33FF57', '#3357FF']}>
  <Card />
</BorderBeam>
```

### RGB Colors
```tsx
<BorderBeam customColors={[
  'rgb(255, 87, 51)',
  'rgb(51, 255, 87)',
  'rgb(51, 87, 255)'
]}>
  <Card />
</BorderBeam>
```

### HSL Colors
```tsx
<BorderBeam customColors={[
  'hsl(9, 100%, 60%)',
  'hsl(140, 100%, 60%)',
  'hsl(220, 100%, 60%)'
]}>
  <Card />
</BorderBeam>
```

## Color Distribution

The colors you provide are automatically distributed across the 9 gradient positions used by BorderBeam:

- **2-3 colors**: Colors will cycle through the positions
- **4-8 colors**: Colors will cycle to fill all 9 positions
- **9+ colors**: First 9 colors will be used

This ensures smooth gradients regardless of how many colors you provide.

## Tips for Best Results

1. **Use 3-5 colors** for the best visual effect
2. **Choose complementary colors** for smooth transitions
3. **Test with different themes** (dark/light) to ensure readability
4. **Combine with brightness/saturation** props for fine-tuning
5. **Use staticColors={true}** if you want to disable hue-shift animation

## Example: Real-World Brand Palettes

### Stripe-Inspired
```tsx
<BorderBeam customColors={['#635BFF', '#00D4FF', '#7A73FF']}>
  <Card />
</BorderBeam>
```

### GitHub-Inspired
```tsx
<BorderBeam customColors={['#238636', '#1f6feb', '#bc4c00']}>
  <Card />
</BorderBeam>
```

### Vercel-Inspired
```tsx
<BorderBeam customColors={['#000000', '#333333', '#666666']}>
  <Card />
</BorderBeam>
```

### Gradient-Heavy Brand
```tsx
<BorderBeam customColors={[
  '#667eea',
  '#764ba2',
  '#f093fb',
  '#4facfe',
  '#00f2fe'
]}>
  <Card />
</BorderBeam>
```

## Migration from colorVariant

If you're currently using `colorVariant`, you can easily extract and customize those colors:

### Before
```tsx
<BorderBeam colorVariant="ocean">
  <Card />
</BorderBeam>
```

### After (with customization)
```tsx
<BorderBeam customColors={[
  '#0EA5E9',  // sky blue
  '#06B6D4',  // cyan
  '#8B5CF6',  // purple
  '#3B82F6',  // blue
]}>
  <Card />
</BorderBeam>
```

Note: When `customColors` is provided, it overrides `colorVariant`. The `colorVariant` prop is ignored.
