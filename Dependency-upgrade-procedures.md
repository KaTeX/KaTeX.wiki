## Flow
- Update `.flowconfig`
- Run `yarn dlx @yarnpkg/pnpify --sdk` and commit `.yarn/sdks/flow-bin`

## ESLint
- Run `yarn dlx @yarnpkg/pnpify --sdk` and commit `.yarn/sdks/eslint`

## StyleLint
- Run `yarn dlx @yarnpkg/pnpify --sdk` and commit `.yarn/sdks/stylelint`

## Jest
- Bump `jest` and others (`jest-matcher-utils`, `jest-diff`, etc.) will be bumped automatically
- Run `flow-typed install jest@X.x.x`