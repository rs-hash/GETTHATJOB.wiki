# Senior Frontend Developer – Interview Prep Skill Matrix  

| Group               | Tech/Skill                                  | Basic | Medium | Advanced |
|---------------------|---------------------------------------------|-------|--------|----------|
| **Core Web**        | [HTML-5](https://github.com/rs-hash/GETTHATJOB/wiki/HTML-5)| - Semantic tags: `<header>`, `<main>`, `<footer>`<br>- Document structure<br>- Forms basics<br>- Text elements<br>- Lists, images, tables<br>- Global attributes | - Input attributes (`required`, `pattern`, `autocomplete`)<br>- Media: `<audio>`, `<video>`<br>- Meta tags<br>- ARIA roles<br>- HTML5 APIs (`localStorage`, Drag/Drop)<br>- Responsive images (`srcset`, `<picture>`) | - Accessibility deep dive (WAI-ARIA, keyboard nav)<br>- Form validation API<br>- Web Components (shadow DOM, slots)<br>- CSP implications<br>- Performance (reflow/repaint minimization)<br>- Progressive enhancement |
|                     | CSS3 (Flexbox, Grid, etc.) | - Selectors, specificity<br>- Box model, positioning<br>- Flexbox basics<br>- Media queries<br>- Transitions/animations | - Grid layout<br>- Pseudo-elements/states<br>- Responsive design patterns<br>- CSS variables<br>- CSS functions (`calc`, `clamp`) | - Complex grid/flex patterns<br>- Container queries<br>- CSS Houdini<br>- Critical CSS & performance<br>- CSS-in-JS tradeoffs<br>- Advanced animations |
|                     | JavaScript (ES6+) | - Variables (`let`, `const`)<br>- Functions/arrow functions<br>- Loops, conditionals<br>- Array & object methods<br>- Template literals<br>- Destructuring | - Classes, inheritance<br>- Promises, async/await<br>- Modules (`import/export`)<br>- Closures & scope<br>- `this` binding<br>- Event loop basics | - Generators & Iterators<br>- Proxies & Reflect<br>- WeakMap/WeakSet<br>- Advanced async (microtasks/macrotasks)<br>- Memory leaks<br>- Performance tuning |
|                     | DOM Manipulation | - Selectors (`querySelector`)<br>- Modifying elements<br>- Event listeners<br>- Forms/events | - Event delegation<br>- MutationObserver<br>- DOM traversal<br>- `dataset` usage | - Virtual DOM concepts<br>- Shadow DOM<br>- Custom elements<br>- Large DOM perf optimizations |
|                     | Web Accessibility (a11y) | - Alt text<br>- Labels<br>- Semantic markup | - Keyboard navigation<br>- ARIA roles/landmarks<br>- Color contrast | - WCAG guidelines<br>- Screen reader testing<br>- Advanced ARIA patterns (live regions, dialogs)<br>- Automated tooling (axe-core, Lighthouse) |
|                     | SEO Basics for SPA | - Meta tags<br>- Sitemap basics<br>- Title/description | - Structured data (JSON-LD)<br>- Canonical URLs<br>- SSR for SEO | - Advanced SEO for SPAs (hydration, prerendering)<br>- Edge SEO strategies<br>- Lighthouse SEO scoring |
|                     | CSS Preprocessors (SASS, LESS) | - Variables, nesting | - Mixins, extends<br>- Partials/imports | - Functions, loops<br>- Architecture (BEM, SMACSS, ITCSS) |
|                     | Browser Rendering / Reflow | - Paint, reflow basics | - Compositing<br>- GPU acceleration | - Rendering pipeline deep dive<br>- Performance profiling |
|                     | Virtual DOM / Diffing Algorithm | - React’s virtual DOM concept | - Diffing heuristics | - Internals of reconciliation (Fiber) |
|                     | SSR vs CSR vs Hydration | - Definitions | - Tradeoffs | - Next.js hydration perf<br>- Streaming SSR |
| **Frameworks**      | React (Hooks, Context, etc.) | - JSX<br>- Props/state<br>- Basic hooks (`useState`, `useEffect`) | - Context API<br>- Custom hooks<br>- `useReducer` | - Concurrent features<br>- Suspense<br>- Refs & portals<br>- Advanced patterns (render props, HOCs) |
|                     | Components Development | - Functional components<br>- Props, children<br>- JSX rendering | - Controlled/uncontrolled components<br>- Form components<br>- Compound components | - Render props, HOCs<br>- Portals, advanced composition<br>- Accessibility-first component design |
|                     | Next.js | - Pages, routing<br>- API routes | - Data fetching (`getStaticProps`, `getServerSideProps`)<br>- Image optimization | - Middleware<br>- Edge runtime<br>- App router & React Server Components |
|                     | Redux / Zustand / Context API | - Store basics<br>- Actions/reducers | - Middleware (thunks, sagas)<br>- Zustand basics | - RTK Query<br>- Normalized caching<br>- Large-scale state architecture |
|                     | React Concurrent Features | - Suspense basics | - Concurrent rendering<br>- Transitions | - Streaming SSR + Suspense boundaries |
|                     | Vue.js / Angular (Optional) | - Directives, components<br>- CLI basics | - Vuex/NgRx<br>- Lifecycle hooks | - Advanced reactivity<br>- Angular DI system |
| **Type Systems**    | TypeScript | - Types, interfaces<br>- Basic generics | - Utility types<br>- Type narrowing<br>- Declaration merging | - Advanced generics<br>- Conditional types<br>- Compiler internals |
| **Testing**         | Jest | - Unit tests<br>- Matchers | - Mocks<br>- Coverage | - Custom matchers<br>- Performance testing |
|                     | React Testing Library | - Render components<br>- Queries | - Events<br>- Async utils | - Accessibility testing<br>- Advanced patterns |
|                     | Cypress / Playwright (E2E) | - Selectors<br>- Assertions | - Fixtures<br>- API mocking | - Parallelization<br>- CI scaling<br>- Flake mitigation |
|                     | Vitest | - Test setup<br>- Assertions | - Mocks<br>- Coverage | - Advanced config<br>- Integration with Vite plugins |
|                     | Mocking Strategies | - Manual mocks | - Jest/RTL mocks<br>- MSW | - Complex mocking (websockets, streams) |
|                     | Test Pyramid | - Unit testing concept | - Integration tests | - Strategy balancing, cost-effectiveness |
| **Performance**     | Lighthouse / Core Web Vitals | - Run audits | - Analyze metrics | - Optimize LCP/FID/CLS at scale |
|                     | Lazy Loading / Code Splitting | - Dynamic imports | - React.lazy<br>- Route-based splitting | - Granular splitting<br>- Bundle optimization |
|                     | React Memo / useMemo / useCallback | - Shallow memoization | - Prevent re-renders | - Profiling + fine-grained optimization |
|                     | Hydration Performance | - Basic hydration | - Next.js hydration tuning | - Streaming + partial hydration |
|                     | Bundle Analysis / Tree Shaking | - Source maps | - Webpack Bundle Analyzer | - Advanced tree shaking<br>- Module federation |
| **Build Tools**     | Webpack | - Config basics | - Loaders, plugins | - Custom plugins<br>- Federation |
|                     | Vite | - Dev server | - Plugins | - SSR, HMR internals |
|                     | Babel | - Transpilation | - Polyfills | - Custom plugins |
|                     | ESLint / Prettier | - Linting basics | - Custom rules | - CI/CD integration |
|                     | Module Federation | - Concept | - Setup | - Micro-frontends |
| **State Mgmt**      | Redux Toolkit | - `configureStore` | - `createSlice` | - Advanced async workflows |
|                     | Zustand | - Store basics | - Middleware | - Large-scale usage |
|                     | React Query / SWR | - Fetch basics | - Query cache | - Infinite queries, mutations |
|                     | Data Normalization | - Basics | - Libraries | - Complex schemas |
| **Networking**      | REST APIs | - CRUD calls | - Pagination<br>- Auth headers | - Error retries<br>- Circuit breakers |
|                     | GraphQL | - Queries/mutations | - Apollo basics | - Subscriptions<br>- Caching |
|                     | Axios / Fetch | - GET/POST | - Interceptors | - Custom adapters |
|                     | Caching Strategies | - Browser cache | - SWR cache | - CDN + stale-while-revalidate |
|                     | WebSockets | - Connection basics | - Events, rooms | - Scaling + perf |
|                     | WebRTC (optional) | - Basics | - Peer connections | - Advanced signaling |
| **Styling**         | CSS Modules | - Import usage | - Scoped styles | - Composition |
|                     | Tailwind CSS | - Utility classes | - Responsive utilities | - Config + theming |
|                     | Styled Components / Emotion | - Tagged templates | - Props-based styling | - Theming + perf |
|                     | Theme UI / Chakra UI | - Components | - Theme overrides | - Extending + accessibility |
| **Forms**           | React Hook Form | - Setup, validation | - Controlled components | - Resolver integrations |
|                     | Formik | - Fields, errors | - Yup validation | - Complex dynamic forms |
|                     | Zod / Yup Validation | - Schemas | - Async validation | - Type inference with TS |
| **CI/CD & DevOps**  | Git / GitHub | - Branching | - PRs, merge strategies | - Rebase vs squash, advanced workflows |
|                     | GitHub Actions | - Basic workflows | - Matrix builds | - Caching, secrets, deploys |
|                     | Docker Basics | - Images, containers | - Compose | - Multi-stage builds |
| **Testing Infra**   | Mock Service Worker (MSW) | - Handlers | - Integration with Jest | - Complex mocking (GraphQL, SSE) |
|                     | CI Testing Strategy | - Run tests | - Parallel jobs | - Test shards, caching |
| **Authentication**  | JWT / OAuth2 | - JWT basics | - Refresh tokens | - PKCE, OIDC |
|                     | Auth0 / Firebase Auth | - Setup | - Rules/hooks | - Advanced RBAC/ABAC |
| **Security**        | XSS / CSRF Prevention | - Input sanitization | - Tokens | - CSP, SRI |
|                     | Content Security Policy (CSP) | - Basics | - Directives | - Advanced enforcement |
| **Code Quality**    | Code Splitting | - Basic imports | - Route-level | - Granular dynamic |
|                     | Linting & Formatting | - Setup | - Team configs | - Custom rules/plugins |
|                     | Unit / Integration / E2E Testing | - Basics | - Coverage strategy | - Balancing ROI |
| **Soft Skills**     | System Design Basics (FE focus) | - Component diagrams | - Data flow | - Scalability + perf |
|                     | Architecture Decisions (FE) | - State vs props | - Tradeoffs | - Micro-frontends, monorepos |
|                     | Mentorship & Code Reviews | - PR reviews | - Coaching | - Leading teams |
|                     | Collaboration with Backend / Design Teams | - Handoffs | - Joint debugging | - Cross-team architecture |
| **Others**          | Monorepo Tools (Nx / Turborepo) | - Setup | - Pipelines | - Caching + scaling |
|                     | Storybook | - Docs | - Controls | - Visual regression |
|                     | Internationalization (i18n) | - Static translations | - ICU messages | - Dynamic loading |
|                     | PWA (Service Workers) | - Manifest | - Offline caching | - Push sync, background tasks |
|                     | Mobile Web Optimization | - Viewport | - Responsive images | - Perf at scale |
|                     | Framer Motion / GSAP | - Basic animations | - Transitions | - Advanced sequences |
|                     | Push Notifications / Web Push API | - Request permission | - Show notification | - Background sync |
|                     | Micro-frontends | - Concept | - Routing integration | - Module federation + scaling |
| **Algorithms & Data Structures** | Arrays & Strings | - Traversal, reversing<br>- String methods | - Sliding window<br>- Two pointers<br>- Sorting | - KMP, Rabin-Karp<br>- Substring search<br>- Optimized rotations |
|                     | Linked List | - Creation, traversal | - Reversal<br>- Fast/slow pointers | - Detect cycle<br>- Skip lists |
|                     | Stacks & Queues | - Push/pop<br>- FIFO | - Min/max stack<br>- Circular queue | - Monotonic stack/queue<br>- Priority queue |
|                     | Trees | - Traversal (DFS/BFS) | - Binary search tree<br>- Level order | - Tries, Segment Trees<br>- AVL, Red-Black |
|                     | Graphs | - Representation<br>- BFS/DFS | - Dijkstra, Topo sort | - A*, Floyd-Warshall<br>- Network flow |
|                     | Algorithms (General) | - Big-O notation<br>- Recursion | - Divide & conquer<br>- Greedy<br>- Binary search variants | - Dynamic programming<br>- Backtracking<br>- Graph algorithms |
| **Sample Projects** | Beginner | - Todo app<br>- Weather app (API fetch)<br>- Responsive landing page | | |
|                     | Intermediate | - E-commerce SPA (cart, checkout)<br>- Blog with Markdown + Auth<br>- Chat app with WebSockets | | |
|                     | Advanced | - Full-stack dashboard (Next.js + GraphQL)<br>- Micro-frontend architecture demo<br>- PWA with offline sync + push | | |
