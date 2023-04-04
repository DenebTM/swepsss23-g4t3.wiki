Frontend UI/UX Documentation [WIP]

[TOC]


## Theme

The theme was generating using the [Material Theme Builder](Material Theme Builder) with primary colour $`\textcolor{#002d08}{\text{■■ \#002D08}}`$. The full palette is saved in [Figma](https://www.figma.com/file/pzbVhgw0eB0SpStXJJobGF/High(er)-Fidelity-Wireframes?t=V669lyPmbdLmvDtt-0).


### Code

The colours for themeing are implemented in `frontend/styles/theme.ts`.

### Main Theme

![image](uploads/26aa001398bdf636d08f4cf5dde274d2/image.png)

### Tonal Palettes

![image](uploads/1bc4a1276c62171b23fc37cdd8cb5f72/image.png)

### Additional Colours

Additional, approximately [visually equidistant](https://www.learnui.design/tools/data-color-picker.html) colours for sensor data visualisation can be previewed [here](https://coolors.co/00a769-39656b-5680b3-a171b7-fa687e-ec9f07). They are :

1. Warning: $`\textcolor{#EC9F07}{\text{■■ \#EC9F07}}`$
2. Green: $`\textcolor{#00A769}{\text{■■ \#00A769}}`$
3. Tertiary: $`\textcolor{#39656B}{\text{■■ \#39656B}}`$
4. Blue: $`\textcolor{#5680B3}{\text{■■\#5680B3}}`$
5. Purple: $`\textcolor{#A171B7}{\text{■■ \#A171B7}}`$
6. Pink: $`\textcolor{#FA687E}{\text{■■ \#FA687E}}`$

## Design Considerations [WIP]

Four key areas were considered in the design: usability, accessibility, responsiveness, and brand identity. The design is loosely based on Google's [Material Design v3](https://m3.material.io/) implemented with [Material UI](https://mui.com/).

### Usability

- All references to individual users, access points, or sensor stations should be hyperlinked to the relevant settings page (for users with permission to view these pages).
- Every Promise must have a `.catch` handler (enforced with linter rules) and  a timeout, and display the caught errors to the user.

### Accessibility

- Status changes must be indicated with icon or textual indicators (As well as colour changes) to support colour-blind users. Text and colour contrast ratio should be evaluated with automated tools for accessibility.
- All images must have a useful alt-text defined
- The accessibility of each merge to main should be tested for accessibility with Lighthouse
- Dark mode and screen reader integration outside the scope of this project and therefore not officially supported.

### Responsiveness

The sidebar is collapsible and grid layouts are implemented with breakpoints to support multiple screen resolution. The frontend should be tested on screens of size 360×800px, 1366×768px, and 1920×1080.

### Brand Identity

[to add: how the design represents PlantHealth in an attractive and consistent way: colour scheme, logo, consistent UI/UX across web and mobile devices]


## Figma Projects

| Phase   | Figma Link | Summary   | Issue     |
| ------- | ---------- |---------- | --------- |
|  1      | [Initial Moodboard](https://www.figma.com/file/VgiLQXOQHe01luw6bmkFoD/Wireframes-Mood-Board?node-id=0%3A1) |  Initial ideas, comparison with existing products, and rough app structure | #1   |
|  2      | [Structural Wireframes](https://www.figma.com/file/xzK8shKu0CYUE641UjDb01/Structural-Wireframes?node-id=11-1833&t=Nhf0pAR7MktXgj4g-0)  |  Add page structure and hierarchy, links, and UI components (Material Design) | #13  |
|  3      | [High-Fidelity Wireframes](https://www.figma.com/file/pzbVhgw0eB0SpStXJJobGF/High(er)-Fidelity-Wireframes?node-id=53323-34743&t=rEJxqEd2XGslaKuL-0)  |  Add colour scheme, icons, and spacing considerations | #18  |