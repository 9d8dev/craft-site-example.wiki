# Craft UI Components

Out of the box Craft UI comes with styled Typography, Layout components, a Nav component, and a Footer component. 

The default components folder is laid out as follows: 

```bash
components
├── craft
│   ├── layout.tsx
│   ├── section
│   │   ├── footer.tsx
│   │   ├── nav-menu.tsx
│   │   └── nav.tsx
│   └── theme
│       ├── theme-provider.tsx
│       └── theme-toggle.tsx
└── ui
    ├── button.tsx
    ├── dropdown-menu.tsx
    └── navigation-menu.tsx
```

## Typography 

The Typographic design of Craft UI comes from a modified version of [Tailwind Typography](https://tailwindcss.com/docs/typography-plugin) the styles are mostly applied through the Tailwind CSS on the `<Main />` component.  There is also a `<Article />` component that applies mostly the default Tailwind `prose` styles with a modified link design.

As long as your code is wrapped in the `<Craft.Main></Craft.Main>` then the Typographic styles will be applied automatically.

## Layout Components

The layout components include a standardized `Layout` component, a `Main` component, a `Section` component, a `Container` component, and an `Article` component. These are based on the respective HTML elements. 

The components are meant to give you a foundation of building pages and sections of pages for websites quickly to use the layout components simply import all the components as follows: 

```tsx
import * as Craft from "@/components/craft/layout";
```

Now, all of the components are available to use on your page. Learn more about each component below:

### Layout Component

**Purpose**: `Layout` is a wrapper component for providing a consistent layout across different pages. It includes `ThemeProvider` and allows custom styling through class names.

**Props**:
- `children`: The content to be displayed within the layout.
- `className`: Optional custom class name for styling.

**Usage**:
```jsx
<Layout className="custom-class">
  {/* Child components */}
</Layout>
```

### Main Component

**Purpose**: `Main` is used for the primary content of a webpage. It provides styling for various text elements and is customizable through class names.

**Props**:
- `children`: The main content.
- `className`: Optional custom class name for styling.
- `id`: Optional ID for the main element.

**Usage**:
```jsx
<Main className="custom-class" id="main-content">
  {/* Child components */}
</Main>
```

### Section Component

**Purpose**: `Section` represents a standalone section within the document or application. It supports custom styling and identification through class names and IDs.

**Props**:
- `children`: The content of the section.
- `className`: Optional custom class name for styling.
- `id`: Optional ID for the section element.

**Usage**:
```jsx
<Section className="custom-class" id="section-id">
  {/* Child components */}
</Section>
```

### Container Component

**Purpose**: `Container` provides a centered container with maximum width and padding. It is useful for wrapping content to maintain consistent width and spacing.

**Props**:
- `children`: The content to be contained.
- `className`: Optional custom class name for styling.
- `id`: Optional ID for the container element.

**Usage**:
```jsx
<Container className="custom-class" id="container-id">
  {/* Child components */}
</Container>
```

### Article Component

**Purpose**: `Article` is used for wrapping article content, providing appropriate styling for text elements. It's customizable with class names.

**Props**:
- `children`: The article content.
- `className`: Optional custom class name for styling.
- `id`: Optional ID for the article element.

**Usage**:
```jsx
<Article className="custom-class" id="article-id">
  {/* Child components */}
</Article>
```

## Nav Component 

## Footer Component