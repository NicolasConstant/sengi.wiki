# Adding a New Theme to Sengi

Themes in Sengi are CSS variable-based and defined in TypeScript files. This guide uses **"ocean"** as the example theme name.

## 1. Add the Theme Type

In `/src/app/themes/theme-common.ts`, add a new entry to the `ThemeTypeEnum`:

```typescript
export enum ThemeTypeEnum {
    default = 0,
    light = 1,
    ocean = 2  // Add your new theme here
}
```

## 2. Create the Theme Implementation

Create a new file in `/src/app/themes/implementations/ocean.ts`:

```typescript
import { Theme, ThemeTypeEnum } from "../theme-common";

export const oceanTheme: Theme = {
    name: "ocean",
    theme_type: ThemeTypeEnum.ocean,
    properties: {
        "--font-color-primary": "#e0f7fa",
        "--font-color-secondary": "#b2ebf2",
        "--color-primary": "#006064",
        "--color-secondary": "#00838f",
        // ... copy all CSS variables from default.ts and customize
    }
};
```

**Tip:** Copy an existing theme file (like `light.ts` or `default.ts`) as a starting point and modify the color values.

## 3. Register the Theme

In `/src/app/themes/theme.service.ts`:

1. Import your new theme at the top:
```typescript
import { oceanTheme } from './implementations/ocean';
```

2. Add it to the `availableThemes` array:
```typescript
private availableThemes: Theme[] = [defaultTheme, lightTheme, oceanTheme];

