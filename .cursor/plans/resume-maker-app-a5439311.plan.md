<!-- a5439311-b9fe-4a44-9c71-a2dd5e6a0dba 4d3413ae-d7b5-478d-aedd-b62444c4a8f2 -->
# Resume Maker App Implementation Plan

## Phase 1: Scaffold & Initial Setup

**Goal**: Get dev server running with basic Vite + React + TypeScript app

1. Create Vite app: `npm create vite@latest resume-warp -- --template react-ts`
2. Install core dependencies:
   ```
   npm install jotai @dnd-kit/core @dnd-kit/sortable @dnd-kit/modifiers @react-pdf/renderer pdfjs-dist react-dropzone classnames
   npm install -D tailwindcss postcss autoprefixer
   ```

3. Initialize Tailwind: `npx tailwindcss init -p`
4. Configure `tailwind.config.js` with dark mode: `darkMode: 'class'`
5. Add Tailwind directives to `src/index.css`
6. Test: `npm run dev` - confirm app loads

**Checkpoint**: Dev server running, commit "Initial scaffold"

---

## Phase 2: Project Structure & Types

**Goal**: Set up folder structure and TypeScript types

1. Create folder structure:
   ```
   src/
     components/
       Editor/
       Preview/
       PDF/
       Controls/
       Modals/
     atoms/
     types/
     utils/
   ```

2. Create `src/types/resume.ts` with all types (Bullet, Job, Project, Education, SkillsSection, Personal, ResumeState)

3. Create `src/atoms/resumeAtoms.ts`:

   - Use `atomWithStorage` from `jotai/utils` (included in jotai v2+)
   - `currentResumeAtom` with Jaren's data as initial state
   - `savesAtom` for named saves
   - Helper atoms for save/load/delete operations

**Checkpoint**: Confirm types compile, atoms set up

---

## Phase 3: Basic Layout & Editor Components

**Goal**: Build dark-mode editor UI with inputs for all resume sections

1. Create `src/App.tsx` with two-column layout:

   - Left: dark mode editor panel (scrollable)
   - Right: white preview container (fixed aspect ratio 8.5x11)

2. Implement dark mode detection on mount (system preference)

3. Build editor components:

   - `PersonalEditor`: name, headline, contact fields, photo upload (react-dropzone + base64 conversion)
   - `SkillsEditor`: repeatable sections with inline bullet-separated skills
   - `WorkEditor`: jobs with drag-and-drop bullets, star checkbox
   - `ProjectsEditor`: similar to work, with title/link/dates
   - `EducationEditor`: school/degree/dates/blurb

4. Wire all editors to `currentResumeAtom` with Jotai

**Checkpoint**: Can edit all fields, see state update in React DevTools, localStorage auto-saves

---

## Phase 4: Drag & Drop for Bullets

**Goal**: Make bullets reorderable within each job/project

1. Implement `@dnd-kit/sortable` for bullet lists in Work and Projects
2. Add drag handles (keyboard accessible)
3. Update atom on reorder
4. Visual feedback during drag

**Checkpoint**: Reorder bullets, confirm state updates and localStorage persists

---

## Phase 5: PDF Document Component

**Goal**: Create @react-pdf/renderer Document that generates searchable PDF

1. Create `src/PDF/ResumeDocument.tsx`:

   - Register Inter font using `Font.register` from @react-pdf/renderer
   - Build `<Document>` with styled pages (612x792 points, 40pt padding)
   - Personal section: name (bold), photo top-right
   - Skills: inline bullet-separated rows
   - Section headings: bold (fontWeight: 900), bottom border
   - Bullets: render ★ for starred, • for normal; starred = bold text
   - Let content flow across multiple pages automatically

2. Style with `StyleSheet.create`

**Checkpoint**: Can generate PDF blob, manually test download

---

## Phase 6: Live PDF Preview with pdfjs

**Goal**: Render exact PDF preview in right column using canvas

1. Create `src/components/Preview/PaperPreview.tsx`:

   - Generate PDF blob on every state change using `pdf(<ResumeDocument />).toBlob()`
   - Load blob with pdfjs-dist
   - Render current page to canvas (maintain aspect ratio)
   - Show page navigation arrows (left/right, circular, mid-height) when numPages > 1
   - Display page indicator "Page X / N"

2. Optimize: debounce PDF regeneration (500ms), cache rendered canvases

**Checkpoint**: Preview updates live, matches exported PDF exactly, multi-page navigation works

---

## Phase 7: Save/Load/Download Modal

**Goal**: Hamburger menu (bottom-right) with save/load/download functionality

1. Install Radix UI Dialog: `npm install @radix-ui/react-dialog`
2. Create `src/components/Modals/SaveLoadModal.tsx`:

   - Hamburger button (bottom-right fixed)
   - Modal with three sections: Save, Load, Download
   - **Save**: prompt for name, save to `savesAtom` with timestamp
   - **Load**: list saved versions with name/date, click to load (confirm prompt), red X to delete (confirm)
   - **Download**: generate filename `${fullName} Resume ${year}${companyFor ? ' for ' + companyFor : ''}.pdf`, trigger download
   - **Reset**: red warning requiring typed "RESET" confirmation

3. Wire up to atoms

**Checkpoint**: Save/load/download/delete all work, localStorage persists saves

---

## Phase 8: Polish & Accessibility

**Goal**: Add shadcn components, improve UX, accessibility pass

1. Initialize shadcn: `npx shadcn-ui@latest init` (select defaults, Tailwind)
2. Add shadcn components as needed: `npx shadcn-ui@latest add dialog button input`
3. Replace custom modals/buttons with shadcn versions
4. Accessibility:

   - Aria labels for drag handles, star checkboxes
   - Keyboard navigation for modals
   - Focus management

5. Image size warning if photo base64 > 500KB

**Checkpoint**: UI polished, keyboard navigation works

---

## Phase 9: Testing & Build

**Goal**: Verify all features, create production build

1. Manual smoke tests:

   - Create/edit/reorder content → preview updates
   - Save named state → load → confirm restored
   - Upload photo → appears in preview & PDF
   - Multi-page resume → navigation works
   - Download PDF → searchable text with Inter font

2. Build: `npm run build` and test dist

3. Create `README.md`:

   - Run/build instructions
   - How to change fonts
   - How to modify template layout

**Checkpoint**: Production build works, README complete, final commit

---

## Key Implementation Details

**Tailwind dark mode**:

```typescript
const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
document.documentElement.classList.toggle('dark', prefersDark);
```

**Image to base64**:

```typescript
const fileToBase64 = (file: File) => new Promise<string>((res, rej) => {
  const reader = new FileReader();
  reader.onload = () => res(String(reader.result));
  reader.onerror = rej;
  reader.readAsDataURL(file);
});
```

**Filename generation**:

```typescript
const filename = `${personal.fullName || 'resume'} Resume ${new Date().getFullYear()}${personal.companyFor ? ' for ' + personal.companyFor : ''}.pdf`;
```

**PDF page dimensions**: 612 x 792 points (8.5" x 11" at 72 DPI)

**Starred bullets**: Both visual (★) and bold text in PDF

**Initial data**: Jaren Whitehouse resume with stars on selected bullets (most exciting points per section)

### To-dos

- [ ] Create Vite app, install dependencies, configure Tailwind, run dev server
- [ ] Set up folder structure and TypeScript types for resume schema
- [ ] Implement Jotai atoms with atomWithStorage for currentResume and saves
- [ ] Build two-column layout with dark mode and basic editor components
- [ ] Implement all editor components (Personal, Skills, Work, Projects, Education)
- [ ] Add drag-and-drop functionality for bullet reordering
- [ ] Create @react-pdf/renderer Document component with Inter font and styling
- [ ] Implement live PDF preview with pdfjs canvas rendering and pagination
- [ ] Build hamburger menu modal with save/load/download/reset functionality
- [ ] Add shadcn/ui components and improve accessibility
- [ ] Run smoke tests, create production build, write README