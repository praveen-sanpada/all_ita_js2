# React — 50+ Topics & Questions

## Important Topics

- Reconciliation & keys
- Hooks (useState/useEffect/useMemo/useCallback/useRef)
- Context vs Redux/React Query
- SSR/SSG/ISR (Next.js)
- Forms & validation
- Error boundaries & Suspense
- A11y & keyboard navigation
- Performance & profiling
- Routing patterns (React Router/Next)
- Testing (RTL/Jest)


## Interview Questions (50)

1) Explain reconciliation and how keys determine preservation of state.
2) Why is using array index as a key risky? Provide counterexamples.
3) List common stale-closure bugs and fixes in useEffect.
4) How to cancel async work in useEffect and avoid setState on unmounted components.
5) Compare useMemo/useCallback/React.memo; cost vs benefit trade-offs.
6) Explain render vs commit phases; what can run in each.
7) How does Suspense coordinate data fetching? Patterns with libraries.
8) Describe SSR → hydration flow; causes and fixes for mismatch warnings.
9) Controlled vs uncontrolled inputs; when to switch to controlled.
10) Compose forms with RHF or Formik; schema validation with Zod/Yup.
11) Context performance pitfalls; slice/context selectors & memoization.
12) Redux Toolkit vs React Query vs Context for server cache vs client state.
13) Virtualization with react-window/react-virtualized; windowing trade-offs.
14) Implement optimistic updates with rollback for mutations.
15) How to stream HTML (React 18) and use Suspense boundaries incrementally.
16) Lazy loading and route-based code splitting; preloading strategies.
17) Error boundaries: what they catch; where to place them; UX concerns.
18) a11y: focus traps in modals/menus; aria-* roles; keyboard shortcuts.
19) Explain event pooling (legacy) and current synthetic event behavior.
20) How to avoid unnecessary re-renders in large lists and forms.
21) Explain key propagation when mapping nested arrays/lists.
22) Memoizing selectors (Reselect) to avoid Redux re-computation.
23) When to hoist vs colocate state; derive vs store server data.
24) Patterns for controlled components with debouncing and IME support.
25) Using useRef for mutable instance values; avoiding re-renders.
26) Explain useLayoutEffect vs useEffect; measuring DOM and syncing layout.
27) Building accessible autocomplete/combobox from scratch.
28) Hydration of third-party widgets and portals; SSR considerations.
29) Portals: z-index, stacking contexts, scroll locking, focus return.
30) Patterns for error handling in async components (boundary + toasts).
31) Compare CSS Modules, CSS-in-JS, Tailwind; SSR performance implications.
32) Design system tokens and theming; CSS variables vs context.
33) When to choose Next.js vs CRA/Vite; data fetching strategies.
34) Internationalization (i18n): routing, ICU messages, RTL considerations.
35) Testing: RTL queries, async waits, user-event; mocking fetch.
36) Snapshot tests pros/cons; when to use visual regression tools.
37) Explain React Profiler outputs; finding wasted renders.
38) Preventing prop drilling with context; selector patterns.
39) Handling file uploads with presigned URLs; progress & cancellation.
40) Building a resilient table (sorting, pagination, virtualization).
41) Form arrays & nested fields; dynamic schema-driven forms.
42) Using useId for accessibility; pitfalls with SSR and hydration.
43) How to build a compound component API (Tabs, Accordion).
44) Expose imperative API with forwardRef + useImperativeHandle.
45) Syncing URL state with UI; useSearchParams/history state.
46) Guarding routes (auth/roles) with loaders/guards in Router.
47) Error & loading skeleton patterns; shimmer UX best practices.
48) Batching state updates; automatic batching in React 18.
49) Using Suspense for image/data preloading; boundaries design.
50) Detecting memory leaks in React apps; DevTools tips.
