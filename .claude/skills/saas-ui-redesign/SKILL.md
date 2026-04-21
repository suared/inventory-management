---
name: saas-ui-redesign
description: Transforms the Factory Inventory Management app UI from a horizontal top navigation bar to a modern dark vertical left sidebar. Use when the user wants to redesign the nav layout, apply SaaS-style UI, or move to a sidebar navigation pattern.
---

# SaaS UI Redesign

Transforms the app layout from a horizontal top nav bar to a dark vertical left sidebar — matching the style of Linear, Vercel, and Figma.

## Goal

Replace the sticky `.top-nav` header with a fixed 240px dark sidebar on the left. Move all navigation links, the language switcher, and the profile menu into the sidebar. The main content area offsets right by 240px. The filter bar sticks to the top of the content area (not the top of the viewport).

## Files to Modify

**MANDATORY: Delegate all `.vue` file edits to vue-expert.**

| File | Change |
|---|---|
| `client/src/App.vue` | Replace `.top-nav` header with `.sidebar`; wrap content in `.main-wrapper` |
| `client/src/components/FilterBar.vue` | Change `top: 70px` → `top: 0` in `.filters-bar` CSS |

---

## App.vue — Template Transformation

### Remove
The entire `<header class="top-nav">...</header>` block (including `.nav-container`, `.logo`, `.nav-tabs`, `<LanguageSwitcher />`, `<ProfileMenu />`).

### Add: Sidebar (first child of `.app`)
```html
<div class="sidebar">
  <div class="sidebar-logo">
    <span class="sidebar-logo-name">{{ t('nav.companyName') }}</span>
    <span class="sidebar-logo-sub">{{ t('nav.subtitle') }}</span>
  </div>
  <nav class="sidebar-nav">
    <router-link to="/" :class="{ active: $route.path === '/' }">
      {{ t('nav.overview') }}
    </router-link>
    <router-link to="/inventory" :class="{ active: $route.path === '/inventory' }">
      {{ t('nav.inventory') }}
    </router-link>
    <router-link to="/orders" :class="{ active: $route.path === '/orders' }">
      {{ t('nav.orders') }}
    </router-link>
    <router-link to="/spending" :class="{ active: $route.path === '/spending' }">
      {{ t('nav.finance') }}
    </router-link>
    <router-link to="/demand" :class="{ active: $route.path === '/demand' }">
      {{ t('nav.demandForecast') }}
    </router-link>
    <router-link to="/reports" :class="{ active: $route.path === '/reports' }">
      Reports
    </router-link>
  </nav>
  <div class="sidebar-footer">
    <LanguageSwitcher />
    <ProfileMenu
      @show-profile-details="showProfileDetails = true"
      @show-tasks="showTasks = true"
    />
  </div>
</div>
```

### Add: Main wrapper (replaces bare `<FilterBar />` + `<main>`)
```html
<div class="main-wrapper">
  <FilterBar />
  <main class="main-content">
    <router-view />
  </main>
</div>
```

---

## App.vue — CSS Transformation

### Remove these blocks entirely
- `.top-nav { ... }`
- `.nav-container { ... }`
- `.nav-container > .nav-tabs { ... }`
- `.nav-container > .language-switcher { ... }`
- `.logo { ... }`
- `.logo h1 { ... }`
- `.subtitle { ... }`
- `.nav-tabs { ... }`
- `.nav-tabs a { ... }`
- `.nav-tabs a:hover { ... }`
- `.nav-tabs a.active { ... }`
- `.nav-tabs a.active::after { ... }`

### Update `.app`
```css
.app {
  display: flex;
  flex-direction: row;
  min-height: 100vh;
  background: #f8fafc;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}
```

### Add sidebar CSS (after the `.app` block)
```css
.sidebar {
  position: fixed;
  left: 0;
  top: 0;
  width: 240px;
  height: 100vh;
  background: #0f172a;
  display: flex;
  flex-direction: column;
  z-index: 100;
  overflow: hidden;
}

.sidebar-logo {
  padding: 1.5rem 1.25rem 1.25rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
}

.sidebar-logo-name {
  font-size: 1rem;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: -0.01em;
}

.sidebar-logo-sub {
  font-size: 0.75rem;
  color: #64748b;
  font-weight: 500;
}

.sidebar-nav {
  flex: 1;
  padding: 1rem 0.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
  overflow-y: auto;
}

.sidebar-nav a {
  display: flex;
  align-items: center;
  padding: 0.625rem 0.75rem;
  border-radius: 6px;
  color: #94a3b8;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  transition: background 0.15s ease, color 0.15s ease;
  white-space: nowrap;
}

.sidebar-nav a:hover {
  color: #e2e8f0;
  background: rgba(255, 255, 255, 0.06);
}

.sidebar-nav a.router-link-active,
.sidebar-nav a.active {
  color: #ffffff;
  background: rgba(255, 255, 255, 0.1);
}

.sidebar-footer {
  padding: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.main-wrapper {
  margin-left: 240px;
  flex: 1;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}
```

### Update `.main-content`
```css
.main-content {
  flex: 1;
  padding: 1.5rem 2rem;
  max-width: 1600px;
  width: 100%;
}
```
Remove the `margin: 0 auto;` line — content should left-align within the wrapper, not center.

---

## FilterBar.vue — CSS Change

In the `<style scoped>` block, update `.filters-bar`:
```css
/* Change: top: 70px → top: 0 */
.filters-bar {
  ...
  top: 0;
  ...
}
```

---

## Verification

After applying changes:

1. Start the dev server: `cd client && npm run dev`
2. Use Playwright MCP to open `http://localhost:3000`
3. Verify:
   - Dark sidebar visible on left, 240px wide
   - All 6 nav links present and clickable
   - Active route is highlighted white
   - Filter bar sticks to top of content area (not top of viewport)
   - No content hidden behind the sidebar
   - Profile menu and language switcher appear in sidebar footer
   - All 6 views render without layout breakage
