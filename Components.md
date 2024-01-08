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

## Nav Component 

## Footer Component