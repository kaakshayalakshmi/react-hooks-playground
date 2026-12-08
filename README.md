# React Hooks Playground

An interactive learning project by Akshaya Lakshmi. Responsive on phones, tablets and desktops.

## Lessons
1. React Hooks: purpose and rules of hooks.
2. useState: increment, decrement and reset a counter.
3. useEffect: live clock with pause/resume and interval cleanup.
4. useContext: shared light/dark theme through a context provider.
5. useRef: focus an input and store a mutable value across renders without triggering a render.

## Run locally
Clone this repository, open a terminal in its directory and run `python -m http.server 8000`. Visit http://localhost:8000. Internet access is required to load pinned React 18.3.1 modules from esm.sh. No npm installation or database is required.

## Publish
In GitHub Settings > Pages, choose Deploy from a branch, main, / (root), and Save. Once deployed, the expected URL is https://kaakshayalakshmi.github.io/react-hooks-playground/.

## Manual verification checklist
- Counter increments, decrements and resets.
- Clock updates every second, pauses and resumes.
- Theme switches across the entire page.
- Focus input moves keyboard focus to the text field.
- Add to ref twice, type text, then Read ref: the value is 2. Reset ref clears it.
- Check the page at mobile and desktop widths for overflow.

## Files
- index.html: entry point
- style.css: responsive layout and themes
- app.js: React components and hooks (native ES modules, no JSX compilation)
- .nojekyll: static hosting configuration
