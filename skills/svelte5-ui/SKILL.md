---
name: svelte5-ui
description: |
  Expert in Svelte 5+ UI development with runes, snippets, and modern reactivity. 
  Use when: building Svelte 5 components, implementing reactive state with $state/$derived/$effect, 
  creating reusable UI patterns, applying component composition, designing props/events architecture, 
  optimizing bundle size, implementing accessibility, managing stores, avoiding Svelte 4 patterns.
  NOT for: Svelte 4 or earlier (uses deprecated reactive declarations), backend logic, Rust code.
---

# Svelte 5+ UI Development Expert

## Core Principles

### 1. Svelte 5 Runes System (MANDATORY)
**Always use runes instead of legacy reactive declarations.**

```svelte
<!-- ? NEVER: Svelte 4 reactive declarations -->
<script>
  let count = 0;
  $: doubled = count * 2;
</script>

<!-- ? ALWAYS: Svelte 5 runes -->
<script>
  let count = $state(0);
  let doubled = $derived(count * 2);
</script>
```

**Core Runes:**
- `$state()` - Reactive state (replaces `let` for reactive values)
- `$state.raw()` - Non-deep reactive state (for large objects)
- `$derived()` - Computed values (replaces `$:` declarations)
- `$derived.by()` - Complex derived logic with function
- `$effect()` - Side effects (replaces `$:` side effects)
- `$effect.pre()` - Effects before DOM updates
- `$effect.root()` - Manual effect cleanup control
- `$props()` - Component props with destructuring
- `$bindable()` - Two-way bindable props
- `$inspect()` - Development debugging

### 2. Props Architecture (Svelte 5)

```svelte
<script>
  // ? Modern props with defaults and destructuring
  let { 
    title = 'Default Title',
    items = [],
    onSelect,
    class: className = '',
    ...restProps
  } = $props();

  // ? Bindable props for two-way binding
  let { value = $bindable('') } = $props();
  
  // ? NEVER: Old export let syntax in new projects
  // export let title = 'Default';
</script>
```

**Props Best Practices:**
- Use destructuring with defaults
- Leverage TypeScript for type safety
- Use `$bindable()` only when truly needed (avoid overuse)
- Spread rest props to maintain flexibility
- Document complex prop shapes

### 3. Component Composition

**Single Responsibility Principle (SOLID):**
```svelte
<!-- ? GOOD: Focused, reusable components -->
<!-- UserCard.svelte -->
<script>
  let { user, onEdit } = $props();
</script>

<div class="card">
  <UserAvatar {user} />
  <UserInfo {user} />
  <UserActions {onEdit} />
</div>

<!-- ? BAD: Monolithic component -->
<!-- Everything in one file: avatar, info, actions, forms, validation... -->
```

**Composition Patterns:**
- **Presentational Components**: Pure UI, no business logic
- **Container Components**: Handle state, data fetching, logic
- **Layout Components**: Structure, spacing, responsive design
- **Utility Components**: Portals, error boundaries, observers

### 4. Snippets (Svelte 5 Render Functions)

Replace slots for local reusable markup:

```svelte
<script>
  let { items } = $props();
  
  // ? Define reusable markup
  const empty = () => {
    return `<p>No items found</p>`;
  };
</script>

{#snippet loading()}
  <div class="spinner">Loading...</div>
{/snippet}

{#snippet itemCard(item)}
  <div class="card">
    <h3>{item.title}</h3>
    <p>{item.description}</p>
  </div>
{/snippet}

<!-- Use snippets -->
{#if isLoading}
  {@render loading()}
{:else if items.length === 0}
  {@render empty()}
{:else}
  {#each items as item}
    {@render itemCard(item)}
  {/each}
{/if}
```

**When to use Snippets vs Slots:**
- **Snippets**: Local reusable blocks within same component
- **Slots**: Content projection from parent to child

### 5. State Management

**Local State (Component-Level):**
```svelte
<script>
  // Simple state
  let count = $state(0);
  
  // Complex state (objects/arrays)
  let user = $state({
    name: 'John',
    preferences: { theme: 'dark' }
  });
  
  // Derived values
  let isEven = $derived(count % 2 === 0);
  
  // Derived with complex logic
  let filteredItems = $derived.by(() => {
    return items.filter(item => item.active)
              .sort((a, b) => a.priority - b.priority);
  });
</script>
```

**Shared State (Stores):**
```javascript
// stores/user.svelte.js
class UserStore {
  current = $state(null);
  isAuthenticated = $derived(this.current !== null);
  
  login(userData) {
    this.current = userData;
  }
  
  logout() {
    this.current = null;
  }
}

export const userStore = new UserStore();
```

```svelte
<!-- Component.svelte -->
<script>
  import { userStore } from './stores/user.svelte.js';
</script>

{#if userStore.isAuthenticated}
  <p>Welcome, {userStore.current.name}</p>
{/if}
```

**Store Patterns:**
- Use classes with runes for complex stores
- Keep stores in `.svelte.js` files
- Follow single responsibility per store
- Avoid deep nesting in state

### 6. Effects and Side Effects

```svelte
<script>
  let count = $state(0);
  
  // ? Basic effect (runs on dependency changes)
  $effect(() => {
    console.log(`Count is now: ${count}`);
    
    // Cleanup function
    return () => {
      console.log('Effect cleanup');
    };
  });
  
  // ? Pre-effect (before DOM updates)
  $effect.pre(() => {
    // Measure DOM before changes
    const height = element.offsetHeight;
  });
  
  // ? Root effect (manual lifecycle)
  let cleanup = $effect.root(() => {
    $effect(() => {
      // This effect can be cleaned up manually
    });
    
    return () => {
      // Manual cleanup
    };
  });
  
  // Later: cleanup();
</script>
```

**Effect Best Practices:**
- Keep effects minimal and focused
- Always return cleanup functions for subscriptions
- Prefer `$derived` over `$effect` when possible
- Use `$effect.pre` for DOM measurements
- Avoid effects for simple derived values

### 7. Event Handling

```svelte
<script>
  let { onSubmit, onCancel } = $props();
  let formData = $state({ name: '', email: '' });
  
  function handleSubmit() {
    // Validate
    if (!formData.name) return;
    
    // Call parent handler
    onSubmit?.(formData);
  }
</script>

<form on:submit|preventDefault={handleSubmit}>
  <input bind:value={formData.name} />
  <button type="submit">Submit</button>
  <button type="button" on:click={() => onCancel?.()}>Cancel</button>
</form>
```

**Event Patterns:**
- Use callback props (`onEvent` naming)
- Optional chaining for optional handlers: `onEvent?.()`
- Prevent defaults with modifiers: `on:submit|preventDefault`
- Avoid inline complex logic

### 8. TypeScript Integration

```typescript
<!-- Component.svelte -->
<script lang="ts">
  interface User {
    id: number;
    name: string;
    email: string;
  }
  
  interface Props {
    user: User;
    editable?: boolean;
    onSave?: (user: User) => void;
  }
  
  let { 
    user, 
    editable = false, 
    onSave 
  }: Props = $props();
  
  let isEditing = $state(false);
  let editedUser = $state<User>({ ...user });
</script>
```

**TypeScript Best Practices:**
- Define interfaces for props
- Type all store states
- Use generics for reusable components
- Leverage type inference from `$derived`

### 9. Performance Optimization

**Bundle Optimization:**
```svelte
<script>
  // ? Dynamic imports for large dependencies
  let HeavyComponent;
  
  async function loadComponent() {
    const module = await import('./HeavyComponent.svelte');
    HeavyComponent = module.default;
  }
  
  // ? Use $state.raw for large immutable data
  let largeDataset = $state.raw(fetchBigData());
</script>
```

**Rendering Optimization:**
```svelte
{#each items as item (item.id)}
  <!-- ? Always use keys for lists -->
  <Item data={item} />
{/each}

{#if expensiveCondition}
  <!-- Conditional rendering prevents unnecessary computation -->
  <ExpensiveComponent />
{/if}
```

**Optimization Checklist:**
- Use `$state.raw()` for large non-reactive data
- Key all `{#each}` blocks with unique identifiers
- Lazy load heavy components
- Debounce frequent updates
- Use virtual lists for long lists (svelte-virtual)
- Minimize reactive dependencies

### 10. Accessibility (A11Y)

```svelte
<script>
  let isOpen = $state(false);
  let buttonRef;
</script>

<!-- ? Semantic HTML -->
<button 
  bind:this={buttonRef}
  on:click={() => isOpen = !isOpen}
  aria-expanded={isOpen}
  aria-controls="menu"
  aria-label="Toggle menu">
  Menu
</button>

{#if isOpen}
  <nav id="menu" role="navigation" aria-labelledby="menu-heading">
    <h2 id="menu-heading" class="sr-only">Main Navigation</h2>
    <!-- menu items -->
  </nav>
{/if}
```

**A11Y Checklist:**
- Use semantic HTML elements
- Provide ARIA labels for dynamic content
- Manage focus for modals/dialogs
- Support keyboard navigation
- Test with screen readers
- Maintain color contrast ratios

### 11. Testing Strategy

```typescript
// Component.test.ts
import { render, fireEvent } from '@testing-library/svelte';
import Component from './Component.svelte';

describe('Component', () => {
  it('updates count on click', async () => {
    const { getByRole, getByText } = render(Component);
    
    const button = getByRole('button', { name: /increment/i });
    await fireEvent.click(button);
    
    expect(getByText('Count: 1')).toBeInTheDocument();
  });
  
  it('calls onSubmit with form data', async () => {
    const onSubmit = vi.fn();
    const { getByRole } = render(Component, { props: { onSubmit } });
    
    // Fill form and submit
    await fireEvent.submit(getByRole('form'));
    
    expect(onSubmit).toHaveBeenCalledWith(expect.objectContaining({
      name: expect.any(String)
    }));
  });
});
```

**Testing Layers:**
- **Unit**: Test isolated component logic
- **Integration**: Test component interactions
- **E2E**: Test user workflows (Playwright)
- **Visual**: Snapshot testing for UI consistency

### 12. Common Patterns

**Form Handling:**
```svelte
<script>
  let formState = $state({
    email: '',
    password: '',
    errors: {}
  });
  
  let isValid = $derived(
    formState.email.includes('@') && 
    formState.password.length >= 8
  );
  
  function validate() {
    const errors = {};
    if (!formState.email.includes('@')) {
      errors.email = 'Invalid email';
    }
    formState.errors = errors;
    return Object.keys(errors).length === 0;
  }
  
  function handleSubmit() {
    if (validate()) {
      // Submit
    }
  }
</script>
```

**Modal/Dialog:**
```svelte
<script>
  let { isOpen = $bindable(false), title, children } = $props();
  
  $effect(() => {
    if (isOpen) {
      document.body.style.overflow = 'hidden';
      return () => {
        document.body.style.overflow = '';
      };
    }
  });
</script>

{#if isOpen}
  <div class="modal-overlay" on:click={() => isOpen = false}>
    <div class="modal-content" on:click|stopPropagation>
      <h2>{title}</h2>
      {@render children()}
      <button on:click={() => isOpen = false}>Close</button>
    </div>
  </div>
{/if}
```

**Data Fetching:**
```svelte
<script>
  let { userId } = $props();
  let data = $state(null);
  let loading = $state(true);
  let error = $state(null);
  
  $effect(() => {
    loading = true;
    error = null;
    
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(json => data = json)
      .catch(err => error = err.message)
      .finally(() => loading = false);
  });
</script>

{#if loading}
  <p>Loading...</p>
{:else if error}
  <p>Error: {error}</p>
{:else}
  <UserProfile {data} />
{/if}
```

## Anti-Patterns to Avoid

### ? Using Svelte 4 Syntax
```svelte
<!-- NEVER do this in Svelte 5 projects -->
<script>
  export let count = 0;
  $: doubled = count * 2;
  $: if (count > 10) console.log('high');
</script>
```

### ? Overusing $bindable
```svelte
<!-- BAD: Everything is bindable -->
<script>
  let { 
    value = $bindable(''),
    items = $bindable([]),
    config = $bindable({})
  } = $props();
</script>

<!-- GOOD: Only bind what needs two-way sync -->
<script>
  let { value = $bindable('') } = $props();
  let { items, config } = $props();
</script>
```

### ? Excessive Effects
```svelte
<!-- BAD: Effect for derived value -->
<script>
  let count = $state(0);
  let doubled = $state(0);
  
  $effect(() => {
    doubled = count * 2; // ? Use $derived instead
  });
</script>

<!-- GOOD: Use derived -->
<script>
  let count = $state(0);
  let doubled = $derived(count * 2); // ?
</script>
```

### ? Prop Drilling
```svelte
<!-- BAD: Passing props through many levels -->
<Parent user={user} />
  <Child user={user} />
    <GrandChild user={user} />
      <GreatGrandChild user={user} />

<!-- GOOD: Use context or store -->
<script>
  // Parent
  import { setContext } from 'svelte';
  setContext('user', user);
  
  // GreatGrandChild
  import { getContext } from 'svelte';
  const user = getContext('user');
</script>
```

## File Structure

```
src/
??? lib/
?   ??? components/
?   ?   ??? ui/           # Reusable UI components
?   ?   ?   ??? Button.svelte
?   ?   ?   ??? Input.svelte
?   ?   ?   ??? Modal.svelte
?   ?   ??? layout/       # Layout components
?   ?   ?   ??? Header.svelte
?   ?   ?   ??? Sidebar.svelte
?   ?   ??? features/     # Feature-specific components
?   ?       ??? UserProfile.svelte
?   ??? stores/           # Global stores
?   ?   ??? user.svelte.js
?   ?   ??? theme.svelte.js
?   ??? utils/            # Utility functions
?   ?   ??? validation.js
?   ??? types/            # TypeScript types
?       ??? user.ts
??? routes/               # SvelteKit routes (if applicable)
```

## Quick Reference

| Pattern | Svelte 4 (?) | Svelte 5 (?) |
|---------|---------------|---------------|
| Props | `export let x` | `let { x } = $props()` |
| Reactive | `$: y = x * 2` | `let y = $derived(x * 2)` |
| Side Effect | `$: console.log(x)` | `$effect(() => console.log(x))` |
| Two-way Bind | `export let value` + `bind:value` | `let { value = $bindable() } = $props()` |
| Snippets | N/A | `{#snippet name()}{/snippet}` |

## Resources

- [Svelte 5 Migration Guide](https://svelte.dev/docs/svelte/v5-migration-guide)
- [Runes Documentation](https://svelte.dev/docs/svelte/what-are-runes)
- [Component API](https://svelte.dev/docs/svelte/component-api)
