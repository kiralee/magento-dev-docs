# Frontend Architecture

## 📋 Tổng Quan

Frontend Architecture của Magento 2 định hướng cho tất cả future Magento front-end applications với focus vào portability, extensibility, maintainability, consistency, performance, accessibility, internationalization, productivity, và quality. Document này phân tích Technical Vision cho frontend development.

## 🎯 Core Values

Frontend architecture được guide bởi các values sau:

1. **Portability** - Code có thể share giữa different environments
2. **Extensibility** - Dễ dàng extend và customize
3. **Maintainability** - Code dễ maintain và update
4. **Consistency** - Consistent patterns và practices
5. **Performance** - Optimized cho performance
6. **Accessibility** - Accessible cho all users
7. **Internationalization** - Support multiple languages
8. **Productivity** - Efficient development workflow
9. **Quality** - High code quality và reliability

## ⚛️ React

### Why React?

**Portability, Performance, Productivity, Quality, Internationalization**

React được chọn vì:
- **Continued growth và popularity**: [npm trends](https://www.npmtrends.com/@angular/core-vs-react-vs-vue) show React's dominance
- **Solid documentation**: Excellent documentation giúp developers learn quickly
- **Portability**: Có thể cross over vào native applications với [React Native](http://jkaufman.io/react-web-native-codesharing/)
- **Performance**: Chỉ re-render DOM elements khi và ở đâu cần thiết
- **Productivity**: [CRA][] comes với hot reloading, providing short feedback loops

### React Technologies

```mermaid
graph TB
    subgraph "React Stack"
        CRA[Create React App]
        Redux[Redux State Container]
        Suspense[React Suspense]
        Hooks[React Hooks]
        Loadable[Loadable Components]
        Intl[react-intl]
    end
    
    subgraph "Features"
        HotReload[Hot Reloading]
        CodeSplit[Code Splitting]
        I18n[Internationalization]
    end
    
    CRA --> HotReload
    Redux --> Suspense
    Suspense --> Hooks
    Loadable --> CodeSplit
    Intl --> I18n
```

**Stack**:
- **Create React App (CRA)**: Scaffold new React projects
- **Redux**: Predictable state container
  - Data fetching và side effects với React Suspense, React.lazy, và hooks
  - Logging với redux-logger
  - [Redux Starter Kit](https://redux-starter-kit.js.org/)
- **Loadable components**: Code splitting
- **react-intl**: Internationalization

**Warning**: react-intl couples components to library. Nếu ultimate portability required, cần decouple component từ i18n library.

## 📘 TypeScript

### Why TypeScript?

**Maintainability, Productivity, Quality, Consistency**

TypeScript benefits:
- **Static typing**: Improve code quality
- **Easier maintenance**: Makes it harder to inadvertently break existing code
- **JavaScript ecosystem**: Leverage existing JavaScript knowledge và ecosystem
- **JSX support**: Works well với React và JSX syntax
- **Replaces prop-types**: Compile-time types thay vì run-time prop-types

### TypeScript Technologies

```mermaid
graph TB
    subgraph "TypeScript Stack"
        TSConfig[tsconfig.json]
        TSESLint[TypeScript ESLint]
        Prettier[Prettier]
        TSDoc[TSDoc]
    end
    
    subgraph "Features"
        TypeCheck[Type Checking]
        Linting[Linting]
        Formatting[Code Formatting]
        Docs[Documentation]
    end
    
    TSConfig --> TypeCheck
    TSESLint --> Linting
    Prettier --> Formatting
    TSDoc --> Docs
```

**Stack**:
- **Adding TypeScript to CRA**: [Official guide](https://facebook.github.io/create-react-app/docs/adding-typescript)
- **Code consistency**: 
  - Enforced via [tsconfig.json](http://www.typescriptlang.org/docs/handbook/tsconfig-json.html) configuration
  - Linting với [TypeScript ESLint][]
  - Formatting với [Prettier][]
- **Strict compiler options**: Use most strict options từ đầu
- **eslint-config-prettier**: Ensure no overlap giữa TypeScript ESLint và Prettier
- **Documentation**: Via [TSDoc](https://github.com/Microsoft/tsdoc#tsdoc)

## 🌐 Portability

### Code Sharing Strategy

JavaScript là only language có thể run natively trong all browsers, nhưng cũng transcends browser:
- Runs on servers
- Runs trong native mobile applications với React Native

**Golden path cho sharing code**: Start với JavaScript.

### Business Logic Repository

1. **Written và documented** trong TypeScript
2. **Semantic versioning**: Ensure progress without breaking existing consumers
3. **100% unit test coverage** via Jest cho consistency

**Note**: JavaScript should only be used cho cheap operations trên front end. Expensive operations nên reserved cho services layer.

## 🌍 Browser Support

### Consistent User Experience

All users should have consistent user experience. Cho best performance, users với latest browsers should not be penalized bởi additional payload.

**Solution**: [react-app-polyfill](https://github.com/facebook/create-react-app/tree/master/packages/react-app-polyfill#react-app-polyfill) trong CRA.

## 🎨 React UI Component Library

### Why Single Source?

**Consistency, Productivity, Scalability, Maintainability, Accessibility**

Should lean against downloading various UI components từ different sources vì:
- **Inconsistent** implementations, documentation, theming và customization
- Limited **accessibility** và support

**Recommendation**: Nếu có budget, consider paid products như [Telerik Kendo React UI](https://www.telerik.com/kendo-react-ui/) vì better to get all components từ single source.

### 3rd-Party Package Criteria

Khi consider downloading 3rd party package:

1. **License**: Is it open source? Check với legal department nếu blurry
2. **Future**: 
   - Popularity (weekly downloads)
   - Downloads trend (going up or down?)
3. **Tests**: Look for tests, ideally với 100% test coverage
4. **Bundle size**: Check với [Bundle Phobia](https://bundlephobia.com/)
5. **Documentation**: Good/clear documentation?
6. **Maintenance**:
   - Number of issues vs pull requests
   - How long issues và PRs been open?
   - Last comment và by whom?
   - Reliability - how serious are issues?
7. **Comparison**: Search và compare với similar packages

### Resources

- [spectrum-css](http://opensource.adobe.com/spectrum-css/)

## 💅 Styles

### CSS Modules

Bundle optimization works best khi CSS Modules được imported directly vào JavaScript components sử dụng chúng.

**Coupling**: Unfortunate cho some projects (e.g., libraries) nhưng standard cho applications.

**Portability**: Cho ultimate portability, reusable components should be provided styles externally.

### Linaria (CSS-in-JS)

Nếu interested trong CSS-in-JS solution: [Linaria](https://linaria.now.sh/) - zero-runtime CSS-in-JS library.

**Installation**: Trong CRA, cần [craco](https://www.npmjs.com/package/@craco/craco) để install without ejecting.

### Resources

- [Adding CSS Modules to CRA](https://facebook.github.io/create-react-app/docs/adding-a-css-modules-stylesheet)
- [CSS Modules VSCode extension](https://marketplace.visualstudio.com/items?itemName=clinyong.vscode-css-modules)

## ♿ Accessibility

### Simple Steps

1. **Start without JavaScript/CSS**: Scaffold component without writing JavaScript hoặc CSS. Get accessibility features for free (keyboard navigation, tab navigation, etc.)
2. **Build upon với JavaScript**: Preserve HTML đã created. Most behavior needed is already provided bởi HTML forms
3. **Styles**: Do best to not touch HTML hoặc JavaScript. Use CSS wizardry để achieve design specifications

## ✅ Code Quality

### Tools

1. **Built-in code coverage**: Leverage reports từ Jest
2. **GitHub integrations**:
   - Continuous integration với [Travis-CI](https://travis-ci.com/)
   - [CodeClimate](https://codeclimate.com/):
     - Automated code review cho test coverage, maintainability
     - Engineering process insights

### Resources

- [Code Climate for TypeScript](https://codeclimate.com/changelog/5a147fcac7d08102b700084e/)
- [Code Climate | TSLint](https://docs.codeclimate.com/docs/tslint)

## 🧪 Testing

### Testing Trophy

[The Testing Trophy](https://testingjavascript.com/) provides good visualization cho importance/size và placement của each type:

```mermaid
graph TB
    subgraph "Testing Trophy"
        Static[Static Type System<br/>TypeScript + ESLint]
        Unit[Unit Tests<br/>Jest]
        Integration[Integration Tests<br/>Jest]
        E2E[E2E Tests<br/>Cypress/Nightwatch]
    end
    
    Static --> Unit
    Unit --> Integration
    Integration --> E2E
```

### 1. Static Type System

**Foundation**: TypeScript và ESLint
- Low cost cho new projects
- Sets up good foundation

### 2. Unit & Integration Tests

**Next layer**: Unit tests với Jest
- Simple to write snapshot tests
- Useful cho testing React components với shallow rendering
- **Note**: Author của testing trophy [encouraged against shallow rendering](https://kentcdodds.com/blog/why-i-never-use-shallow-rendering) cho testing state changes, nhưng good cho testing rendered output changes

**Integration tests**: Jest covers 3rd và most valuable layer. Don't let value overshadow importance của layers beneath.

**TDD**: Ideally, adhere to [TDD process](https://en.wikipedia.org/wiki/Test-driven_development).

### 3. End-to-End Testing

**Final touch**: E2E, functional, automated, UI tests

**Options**:
- [Cypress.io](https://www.cypress.io/)
- [Nightwatch.js](http://nightwatchjs.org/)
- [WebdriverIO](https://webdriver.io/)

### 4. Performance Testing

Ideally, separate project cho performance và critical-path testing:
- Separate để không cripple short feedback loops của feature development
- Additional performance testing around most commonly used components (used in 3+ places)

## 🛠️ Scaffolding

[Yeoman][] là tool cho scaffolding modern web applications. [TSX Yeoman Generator](https://www.npmjs.com/package/generator-tsx) được created để make guide này painless và encourage best practices.

## 📚 Resources

- [Create React App][cra]
- [Jest][jest]
- [Prettier][prettier]
- [React][react]
- [TypeScript][typescript]
- [TypeScript ESLint][typescript eslint]
- [Yeoman][yeoman]

[cra]: https://facebook.github.io/create-react-app/
[jest]: https://jestjs.io/
[prettier]: https://prettier.io/
[react]: https://reactjs.org/
[typescript]: http://www.typescriptlang.org/
[typescript eslint]: https://github.com/typescript-eslint/typescript-eslint
[yeoman]: https://yeoman.io/

## 🔗 References

- [Frontend Technical Vision](https://github.com/magento/architecture/blob/main/design-documents/frontend/technical-vision.md)
- [Service Isolation Architecture](./service-isolation.md)

---

**Next**: [Asynchronous Operations](./async-operations.md)

