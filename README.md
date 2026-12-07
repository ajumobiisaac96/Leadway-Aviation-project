# FT Plane – Aviation News & Blog Website

**UI Design & Frontend Development Practical Assignment**
Group 6 · Industry: **Aviation**

FT Plane is a multi-page news and blog website about the aviation industry: airlines, airports, aircraft, aviation innovations and industry developments. Users can discover, browse and read aviation news articles on desktop and mobile.

---

## Group Members

| Name | Role |
|---|---|
| Ahmad | UI design (Figma) and image assets (homepage top and "Let's Fly" sections) |
| Yasin | UI design (Figma) and image assets (Customer Feedback and Make Memories sections) |
| Hauwa | UI design (Figma) and image assets (News section) |
| Hadiza | UI design (Figma) and image assets (Footer and blog page photos) |

---

## Design (Figma)

- **Figma file:** _add the Figma link here (set to "Anyone with the link can view")_
- **Homepage design:** "landing page" frame
- **News article page design:** "blog page" frame (the reusable template for all article pages)

### Visual Identity

- **Website name:** FT Plane
- **Logo:** 4-circle icon + "FT PLANE" wordmark

**Colour palette**

| Colour | Hex | Used for |
|---|---|---|
| Primary blue | `#313EF7` | Buttons, links, active menu item, category tags |
| Dark navy | `#010223` | Hero, ticket section and footer backgrounds |
| Dark text | `#030522` | Main text |
| Heading navy | `#011736` | Section headings |
| Light grey | `#AEB5BF` | Hints and secondary text |
| Article background | `#EAEAEA` | Article page background |

**Typography**

| Font | Used for |
|---|---|
| Montserrat | Headings, navigation, buttons and homepage text |
| Roboto | Article page titles |
| Nunito Sans | Article body text |
| Inter | News card text |

All fonts are loaded from Google Fonts.

---

## Pages

| Page | Description |
|---|---|
| `index.html` | Homepage: navigation, hero, booking card, features, featured news story, news article cards and footer |
| `articles.html` | Lists all our aviation articles |
| `article-1.html` | Reviewing the Latest Aviation Innovations – FT Plane in 2026 *(featured)* |
| `article-2.html` | Preparing For the Narrow-Body Heavy Maintenance Season |
| `article-3.html` | FT Plane Announces Strategic Alliance with European Aviation Academy |
| `article-4.html` | Industry Consortium Partners with Aviation Authority to Boost Workforce Development |
| `article-5.html` | Airlines Expand Long-Haul Fleets as Global Travel Demand Grows |

Every article page has the same header and footer, plus a headline, featured image, publication date, author, category, introduction, detailed paragraphs with headings and subheadings, and a **Back to Home** link.

---

## Features

- Built with **HTML5 and CSS3 only** (no frameworks, no JavaScript)
- **Semantic HTML**: `header`, `nav`, `main`, `section`, `article`, `footer`
- **One external stylesheet** (`css/style.css`) shared by every page
- **Responsive layout** for desktop, tablet (≤ 1200px) and mobile (≤ 768px)
- Working navigation and article links. The **Blog** menu item scrolls to the news section.
- News cards show an image, headline, short description, date, category and a **Read More** link
- Consistent colours, typography, spacing and components across all pages
- Images have `alt` text for accessibility

---

## Folder Structure

```
Leadway-Aviation-project/
├── index.html          Homepage
├── articles.html       All articles page
├── article-1.html      Article pages (1 to 5)
├── article-2.html
├── article-3.html
├── article-4.html
├── article-5.html
├── css/
│   └── style.css       Shared stylesheet
└── images/             All pictures and icons
```

---

## How to Run

1. Clone the repository:
   ```
   git clone https://github.com/ajumobiisaac96/Leadway-Aviation-project.git
   ```
2. Open the folder and double-click `index.html`, or use the **Live Server** extension in VS Code.

No installation is needed.

---

## Status

- [x] Homepage
- [x] Article page template and 5 article pages
- [x] All-articles page
- [x] Responsive layouts
- [ ] Remaining images exported from Figma (in progress by group members)
