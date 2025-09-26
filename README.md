## Installation

### Setup

1. **Update NPM access**

    1. In the root of your Sanity project, create a `.npmrc` file if it doesn’t exist.
    2. Generate a [classic GitHub token](https://github.com/settings/tokens).
    3. Add the scope `read:packages`.
    4. Paste the token into `.npmrc`:

       ```ini
       //npm.pkg.github.com/:_authToken={yout-auth-token}
       @lilt:registry=https://npm.pkg.github.com
       always-auth=true
       ```

2. **Install the plugin**
   You can use either NPM or Yarn:

   ```bash
   npm install @lilt/sanity-plugin@1.0.0
   # or
   yarn add @lilt/sanity-plugin@1.0.0
   ```

3. **Update `sanity.config.ts`**
   Import and register the plugin:

   ```ts
   import { defineConfig } from 'sanity'
   import { liltPlugin } from '@lilt/sanity-plugin'

   export default defineConfig({
     // ...
     plugins: [
       liltPlugin(),
       // other plugins...
     ]
     // ...
   })
   ```

---

## Requirements

This plugin [**depends on Sanity’s documentInternationalization plugin**](https://github.com/sanity-io/document-internationalization) to handle multilingual document structures.

Make sure you have it installed and configured before enabling the Lilt plugin:

```bash
npm install @sanity/document-internationalization
```

Then add it to your `sanity.config.ts`:

```ts
import { documentInternationalization } from '@sanity/document-internationalization'

export default defineConfig({
  // ...
  plugins: [
    documentInternationalization({
      // configure your supported languages here
      supportedLanguages: [
        { id: 'en', title: 'English' },
        { id: 'de', title: 'German' },
        { id: 'fr', title: 'French' },
      ],
      schemaTypes: ['page', 'post'], // schema types you want to translate
    }),
    liltPlugin(),
  ]
})
```
