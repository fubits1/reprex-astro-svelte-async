- Astro Minimal Template
- pnpm astro add svelte
- add experimental flag for async Svelte (from docs):

```
// in svelte.config.js

export default {
  ...,
	compilerOptions: {
		experimental: {
			async: true
		}
	}
}
```