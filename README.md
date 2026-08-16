# lookbook-app

/* =========================================================
   LOOKBOOK — UI SYSTEM
   Beta 0.1.0
   ========================================================= */


/* ---------- Design Tokens ---------- */

:root {
  --bg: #faf9f7;
  --surface: #ffffff;
  --surface-soft: #f4f2ef;

  --text: #111111;
  --text-muted: #888888;
  --text-soft: #999999;

  --border: #e6e4e0;

  --lavender: #eae7f1;
  --coral: #e75b65;

  --danger: #a22f37;
  --danger-bg: #fff5f5;

  --radius-sm: 8px;
  --radius-md: 14px;
  --radius-lg: 20px;
  --radius-xl: 28px;
  --radius-pill: 999px;

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;

  --shadow-soft:
    0 1px 2px rgba(17, 17, 17, 0.03),
    0 8px 24px rgba(17, 17, 17, 0.04);

  --font:
    Inter,
    -apple-system,
    BlinkMacSystemFont,
    "Helvetica Neue",
    Arial,
    sans-serif;
}


/* ---------- Reset ---------- */

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  background: var(--bg);
}

body {
  margin: 0;

  background: var(--bg);
  color: var(--text);

  font-family: var(--font);
  font-size: 15px;
  line-height: 1.5;

  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
}

button,
input,
textarea,
select {
  font: inherit;
}

button {
  cursor: pointer;
}

img {
  display: block;
  max-width: 100%;
}


/* ---------- App Shell ---------- */

.lookbook-app {
  min-height: 100vh;

  background: var(--bg);
}

.lookbook-screen {
  width: 100%;
  max-width: 1180px;

  margin: 0 auto;
  padding: 32px 24px 120px;
}

.lookbook-mobile {
  width: min(100%, 430px);

  margin: 0 auto;

  background: var(--bg);
}


/* ---------- Typography ---------- */

.lookbook-wordmark {
  margin: 0;

  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.24em;

  text-transform: uppercase;
}

.lookbook-eyebrow {
  margin: 0;

  color: var(--text-muted);

  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.14em;

  text-transform: uppercase;
}

.lookbook-title {
  margin: 0;

  font-size: clamp(30px, 6vw, 42px);
  line-height: 1.08;
  font-weight: 600;
  letter-spacing: -0.035em;
}

.lookbook-section-title {
  margin: 0;

  font-size: 22px;
  line-height: 1.2;
  font-weight: 600;
  letter-spacing: -0.025em;
}

.lookbook-card-title {
  margin: 0;

  font-size: 15px;
  line-height: 1.3;
  font-weight: 600;
}

.lookbook-body {
  margin: 0;

  color: var(--text-muted);

  font-size: 14px;
  line-height: 1.55;
}

.lookbook-caption {
  margin: 0;

  color: var(--text-muted);

  font-size: 12px;
  line-height: 1.45;
}


/* ---------- Header ---------- */

.lookbook-header {
  display: flex;
  align-items: center;
  justify-content: space-between;

  min-height: 64px;
  margin-bottom: 24px;
}

.lookbook-header__center {
  flex: 1;

  text-align: center;
}


/* ---------- Cards ---------- */

.lookbook-card {
  overflow: hidden;

  background: var(--surface);

  border: 1px solid rgba(230, 228, 224, 0.7);
  border-radius: var(--radius-lg);

  box-shadow: var(--shadow-soft);
}

.lookbook-card--padded {
  padding: 18px;
}

.lookbook-card--lavender {
  background: var(--lavender);
  border-color: transparent;
}

.lookbook-card--danger {
  background: var(--danger-bg);
  border-color: transparent;
}


/* ---------- Buttons ---------- */

.lookbook-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;

  min-height: 52px;

  padding: 13px 20px;

  border: 0;
  border-radius: var(--radius-md);

  font-size: 15px;
  font-weight: 600;
  line-height: 1.2;

  transition:
    opacity 160ms ease,
    transform 160ms ease,
    background 160ms ease;
}

.lookbook-button:hover {
  opacity: 0.9;
}

.lookbook-button:active {
  transform: scale(0.985);
}

.lookbook-button:disabled {
  cursor: not-allowed;
  opacity: 0.45;
}

.lookbook-button--primary {
  background: var(--text);
  color: white;
}

.lookbook-button--secondary {
  background: var(--surface);
  color: var(--text);

  border: 1px solid var(--border);
}

.lookbook-button--soft {
  background: var(--lavender);
  color: var(--text);
}

.lookbook-button--danger {
  background: var(--danger);
  color: white;
}

.lookbook-button--full {
  width: 100%;
}


/* ---------- Icon Buttons ---------- */

.lookbook-icon-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;

  width: 44px;
  height: 44px;

  padding: 0;

  background: transparent;
  color: var(--text);

  border: 0;
  border-radius: 50%;
}

.lookbook-icon-button:hover {
  background: rgba(17, 17, 17, 0.05);
}


/* ---------- Chips ---------- */

.lookbook-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.lookbook-chip {
  display: inline-flex;
  align-items: center;
  justify-content: center;

  min-height: 36px;

  padding: 8px 14px;

  background: var(--surface);

  border: 1px solid var(--border);
  border-radius: var(--radius-pill);

  color: var(--text);

  font-size: 12px;
  font-weight: 500;
}

.lookbook-chip--active {
  background: var(--text);
  color: white;

  border-color: var(--text);
}

.lookbook-chip--lavender {
  background: var(--lavender);
  border-color: transparent;
}


/* ---------- Inputs ---------- */

.lookbook-field {
  display: grid;
  gap: 7px;
}

.lookbook-label {
  color: var(--text-muted);

  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.08em;

  text-transform: uppercase;
}

.lookbook-input,
.lookbook-textarea,
.lookbook-select {
  width: 100%;
  min-height: 52px;

  padding: 13px 15px;

  background: var(--surface);
  color: var(--text);

  border: 1px solid var(--border);
  border-radius: var(--radius-md);

  outline: none;

  transition:
    border-color 140ms ease,
    box-shadow 140ms ease;
}

.lookbook-textarea {
  min-height: 120px;

  resize: vertical;
}

.lookbook-input:focus,
.lookbook-textarea:focus,
.lookbook-select:focus {
  border-color: #aaa5b3;

  box-shadow:
    0 0 0 3px rgba(234, 231, 241, 0.8);
}


/* ---------- Outfit Hero ---------- */

.outfit-hero {
  overflow: hidden;

  position: relative;

  width: 100%;
  aspect-ratio: 4 / 5;

  background: var(--surface-soft);

  border-radius: var(--radius-xl);
}

.outfit-hero img {
  width: 100%;
  height: 100%;

  object-fit: cover;
}

.outfit-hero__favorite {
  position: absolute;

  top: 14px;
  right: 14px;

  background: rgba(255, 255, 255, 0.9);

  backdrop-filter: blur(12px);
}


/* ---------- Outfit Grid ---------- */

.outfit-grid {
  display: grid;
  grid-template-columns:
    repeat(2, minmax(0, 1fr));

  gap: 14px;
}

.outfit-card {
  min-width: 0;
}

.outfit-card__image {
  overflow: hidden;

  aspect-ratio: 4 / 5;

  background: var(--surface-soft);

  border-radius: var(--radius-lg);
}

.outfit-card__image img {
  width: 100%;
  height: 100%;

  object-fit: cover;
}

.outfit-card__meta {
  display: grid;
  gap: 3px;

  padding: 9px 2px 0;
}


/* ---------- Closet Grid ---------- */

.closet-grid {
  display: grid;
  grid-template-columns:
    repeat(2, minmax(0, 1fr));

  gap: 14px;
}

.closet-item {
  min-width: 0;
}

.closet-item__image {
  overflow: hidden;

  aspect-ratio: 1 / 1.15;

  background: var(--surface-soft);

  border-radius: var(--radius-lg);
}

.closet-item__image img {
  width: 100%;
  height: 100%;

  object-fit: cover;
}

.closet-item__name {
  margin-top: 9px;

  overflow: hidden;

  font-size: 14px;
  font-weight: 600;

  text-overflow: ellipsis;
  white-space: nowrap;
}

.closet-item__wears {
  margin-top: 2px;

  color: var(--text-muted);

  font-size: 12px;
}


/* ---------- Garment Detail ---------- */

.garment-detail {
  display: grid;
  gap: 24px;
}

.garment-detail__image {
  overflow: hidden;

  aspect-ratio: 4 / 5;

  background: var(--surface-soft);

  border-radius: var(--radius-xl);
}

.garment-detail__image img {
  width: 100%;
  height: 100%;

  object-fit: cover;
}

.garment-stats {
  display: grid;
  grid-template-columns:
    repeat(3, 1fr);

  gap: 10px;
}

.garment-stat {
  padding: 14px 10px;

  background: var(--surface);

  border-radius: var(--radius-md);

  text-align: center;
}

.garment-stat__value {
  font-size: 17px;
  font-weight: 600;
}

.garment-stat__label {
  margin-top: 3px;

  color: var(--text-muted);

  font-size: 11px;
}


/* ---------- Calendar ---------- */

.lookbook-calendar {
  display: grid;
  grid-template-columns:
    repeat(7, 1fr);

  gap: 5px;
}

.calendar-weekday {
  padding-bottom: 8px;

  color: var(--text-muted);

  font-size: 11px;
  font-weight: 600;

  text-align: center;
}

.calendar-cell {
  position: relative;

  min-width: 0;
  min-height: 78px;

  padding: 6px;

  background: var(--surface);

  border: 1px solid transparent;
  border-radius: 12px;
}

.calendar-cell--today {
  border-color: var(--text);
}

.calendar-cell__number {
  font-size: 11px;
  font-weight: 600;
}

.calendar-cell__image {
  overflow: hidden;

  width: 100%;
  aspect-ratio: 1;

  margin-top: 5px;

  background: var(--surface-soft);

  border-radius: 8px;
}

.calendar-cell__image img {
  width: 100%;
  height: 100%;

  object-fit: cover;
}

.calendar-cell__badge {
  position: absolute;

  right: 5px;
  bottom: 5px;

  min-width: 20px;
  height: 20px;

  padding: 0 5px;

  background: var(--text);
  color: white;

  border-radius: var(--radius-pill);

  font-size: 10px;
  font-weight: 600;

  line-height: 20px;
  text-align: center;
}

.calendar-cell__planned {
  display: inline-flex;
  align-items: center;
  gap: 4px;

  margin-top: 5px;

  color: #665e73;

  font-size: 9px;
  font-weight: 700;
  letter-spacing: 0.06em;
}

.calendar-cell__planned::before {
  content: "";

  width: 7px;
  height: 7px;

  background: #c8c0da;

  border-radius: 50%;
}


/* ---------- AI Garment Match ---------- */

.garment-match {
  display: grid;
  grid-template-columns:
    72px 1fr;

  gap: 14px;

  padding: 12px;

  background: var(--surface);

  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
}

.garment-match__image {
  overflow: hidden;

  width: 72px;
  height: 84px;

  background: var(--surface-soft);

  border-radius: 12px;
}

.garment-match__image img {
  width: 100%;
  height: 100%;

  object-fit: cover;
}

.garment-match__signals {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;

  margin-top: 8px;
}

.match-signal {
  padding: 5px 8px;

  background: var(--surface-soft);

  border-radius: var(--radius-pill);

  color: var(--text-muted);

  font-size: 10px;
}


/* ---------- Planner ---------- */

.planner-event {
  padding: 18px;

  background: var(--lavender);

  border-radius: var(--radius-lg);
}

.planner-event__time {
  margin-bottom: 6px;

  color: var(--text-muted);

  font-size: 12px;
}

.planned-look {
  display: grid;
  gap: 16px;

  padding: 18px;

  background: var(--surface);

  border-radius: var(--radius-lg);

  box-shadow: var(--shadow-soft);
}

.planned-look__strength {
  width: fit-content;

  padding: 5px 9px;

  background: var(--lavender);

  border-radius: var(--radius-pill);

  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.04em;

  text-transform: uppercase;
}

.planned-look__items {
  display: flex;
  gap: 10px;

  overflow-x: auto;

  padding-bottom: 4px;

  scrollbar-width: none;
}

.planned-look__items::-webkit-scrollbar {
  display: none;
}

.planned-look__item {
  flex: 0 0 86px;
}

.planned-look__item-image {
  overflow: hidden;

  width: 86px;
  height: 104px;

  background: var(--surface-soft);

  border-radius: 12px;
}


/* ---------- Weather ---------- */

.weather-card {
  display: grid;
  grid-template-columns:
    auto 1fr;

  gap: 14px;

  padding: 16px;

  background: var(--surface);

  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
}

.weather-card__temperature {
  font-size: 28px;
  line-height: 1;
  font-weight: 600;
}

.weather-card__summary {
  color: var(--text-muted);

  font-size: 12px;
  line-height: 1.45;
}


/* ---------- Profile Stats ---------- */

.profile-stats {
  display: grid;
  grid-template-columns:
    repeat(3, 1fr);

  gap: 8px;
}

.profile-stat {
  padding: 16px 8px;

  background: var(--surface);

  border-radius: var(--radius-md);

  text-align: center;
}

.profile-stat__value {
  font-size: 20px;
  font-weight: 600;
}

.profile-stat__label {
  margin-top: 3px;

  color: var(--text-muted);

  font-size: 11px;
}


/* ---------- Settings / Privacy ---------- */

.settings-group {
  display: grid;
  gap: 8px;
}

.settings-label {
  margin: 28px 0 8px;

  color: var(--text-muted);

  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.12em;

  text-transform: uppercase;
}

.settings-row {
  display: flex;
  align-items: center;
  gap: 12px;

  min-height: 62px;

  padding: 12px 15px;

  background: var(--surface);

  border-radius: var(--radius-md);
}

.settings-row__content {
  flex: 1;
}

.settings-row__title {
  margin: 0;

  font-size: 13px;
  font-weight: 600;
}

.settings-row__subtitle {
  margin: 3px 0 0;

  color: var(--text-muted);

  font-size: 11px;
}

.settings-row--danger {
  background: var(--danger-bg);
}

.settings-row--danger
.settings-row__title {
  color: var(--danger);
}


/* ---------- Empty / Loading / Error ---------- */

.state-screen {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  min-height: 280px;

  padding: 32px;

  text-align: center;
}

.state-screen__title {
  margin: 12px 0 0;

  font-size: 17px;
  font-weight: 600;
}

.state-screen__message {
  max-width: 290px;

  margin: 7px 0 0;

  color: var(--text-muted);

  font-size: 13px;
  line-height: 1.5;
}


/* ---------- Offline Banner ---------- */

.offline-banner {
  position: sticky;
  top: 0;
  z-index: 100;

  padding: 8px 16px;

  background: var(--text);
  color: white;

  font-size: 12px;
  font-weight: 500;

  text-align: center;
}


/* ---------- Bottom Navigation ---------- */

.lookbook-tabbar {
  position: fixed;

  right: 0;
  bottom: 0;
  left: 0;
  z-index: 50;

  display: grid;
  grid-template-columns:
    repeat(5, 1fr);

  min-height: 76px;

  padding:
    8px 12px
    max(8px, env(safe-area-inset-bottom));

  background: rgba(250, 249, 247, 0.94);

  border-top: 1px solid var(--border);

  backdrop-filter: blur(18px);
}

.lookbook-tab {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;

  gap: 4px;

  color: var(--text-muted);

  text-decoration: none;
}

.lookbook-tab--active {
  color: var(--text);
}

.lookbook-tab__label {
  font-size: 10px;
  font-weight: 600;
}


/* ---------- Utility ---------- */

.stack-1 {
  display: grid;
  gap: 4px;
}

.stack-2 {
  display: grid;
  gap: 8px;
}

.stack-3 {
  display: grid;
  gap: 12px;
}

.stack-4 {
  display: grid;
  gap: 16px;
}

.stack-5 {
  display: grid;
  gap: 24px;
}

.row {
  display: flex;
  align-items: center;
}

.row-between {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.text-muted {
  color: var(--text-muted);
}

.text-coral {
  color: var(--coral);
}

.bg-lavender {
  background: var(--lavender);
}


/* ---------- Accessibility ---------- */

:focus-visible {
  outline: 3px solid #81758f;
  outline-offset: 3px;
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}


/* ---------- Responsive ---------- */

@media (min-width: 700px) {
  .outfit-grid,
  .closet-grid {
    grid-template-columns:
      repeat(3, minmax(0, 1fr));
  }
}

@media (min-width: 980px) {
  .outfit-grid,
  .closet-grid {
    grid-template-columns:
      repeat(4, minmax(0, 1fr));
  }

  .lookbook-screen {
    padding-inline: 32px;
  }
}