# Code guidelines

## Quality

### Scripts

#### Code styles
- **yarn lint**: check code styles issues
- **yarn format**: reformat using _prettier_

#### tests
- **yarn test:unit**: Run unit tests (components & functions)
- **yarn test:e2e**: Run e2e tests (Ensure your dev server is running **yarn dev**)

#### Tailwindcss & shadcn-ui

We use `shadcn-ui` to avoid rewriting common components (in the wrong way).

- **yarn gen-cmp <cmp>**: Add new shadcn-ui component (import shadcn-ui generated stuff from @/components/shadcn-ui/<cmp>)

## Coding


### Project structure

````
cypress/e2e/*: e2e tests live here
src/
    hooks/ <--------- utils hook (e.g: use_toggle, use_scroll, use_debounce)
    components/ <----- ui components (e.g: button, Input, TextArea)
        shadcn-ui/ <-- `shadcn-ui` generated components (DO NOT TOUCH)
    features/ <------ Core functionality (e.g...)
        auth/ <------ Authentication & Authorization
            components/
                Login.tsx
                Signup.tsx
                index.tsx <--- Reexports public cmp (ONLY reexport the entry point cmp)
            hooks/ <---------- Related to Auth, (e.g: useGetToken)
            store/ <---------- Zustand store /!\ Must exports (use...Store) useAuthStore here
            tests/ <---------- test about current feature if needed
            index.ts <-------- Reexports all publics module
        user <----------------- and other features mod will have the same structure as the above auth example
    lib/ <--------------------- any kind of utility fn that is not related to the `features` at any point
        utils.ts <------------- used by shadcn-ui (DO NOT TOUCH)
        ........ <------------- e.g: get_file_mimetype, to_camel_case, group_by_keys, omit, ...
    tests/ <------------------- components & utility fn unit tests
    assets/ <------------------ media like: vector, img, pdf, ...
    pages/ <------------------- entry point for display components like: home/Home.tsx, post/CreatePost.tsx, auth/Login.tsx, auth/Signup.tsx
    main.tsx <----------------- Add router navigation here
````