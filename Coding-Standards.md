---
title: Coding Standards
layout: base.njk
---

Pinecone CSS and JavaScript should comply with the 10up [CSS](https://10up.github.io/Engineering-Best-Practices/css/) and [JavaScript](https://10up.github.io/Engineering-Best-Practices/javascript/) engineering guidelines, which are based on the WordPress Coding Standards for [CSS](https://github.com/WordPress-Coding-Standards/stylelint-config-wordpress) and [JavaScript](https://www.npmjs.com/package/@wordpress/eslint-plugin). You can validate your CSS and JavaScript against 10up's shareable configurations for [ESLint](https://github.com/10up/eslint-config) and [StyleLint](https://github.com/10up/stylelint-config) by running these commands from the Pinecone directory:

```bash
npm run lint:css
```

```bash
npm run lint:js
```

In addition, the Pinecone repository will run CSS and Javascript lint scripts against staged files using [Husky](https://github.com/typicode/husky) and [lint-staged](https://github.com/okonet/lint-staged) to catch issues before git commits.
