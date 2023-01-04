A framework for building applications using [PatternFly](https://www.patternfly.org).

While PatternFly provides the building blocks and guidance on building applications, PatternFly does not tie together those building blocks and manage the needed state for the developer. This framework adds state management and abstractions for common patterns of application development.

This framework:

- does not use any state libraries other than the built in react context state management.
- does not assume any specific translation libraries, but does provide a hook for internal translations.
- does not assume any specific navigation libraries, but does provide a hook for internal navigation.

There is an [Ansible UI Framework Demo](https://github.com/jamestalton/ansible-ui-framework-demo) repo showing an example of using the framework.

## Getting Started

### Install the [NPM package](https://www.npmjs.com/package/@ansible/ansible-ui-framework)

```
npm install @ansible/ansible-ui-framework
```

### Use the frameowork

1. Use [PageFramework](./PageFramework) in your application.
2. Use [PageLayout](./PageLayout) to control the layout in your pages.
3. Use [PageHeader](./PageHeader) to add consistent headers to your pages.
4. Use framework components in your page
   - [PageTable](./PageTable) for tables
   - [PageForm](./PageForm) for forms
   - [PageDetails](./PageDetails) for details

### Add the PageFramework to your application

Near the top of your application add the [PageFramework](../components/PageFramework.md) component.

This component adds the state management needed by the framework.

### Use the framework in your application pages

#### Use PageLayout to control the layout in your pages

The [PageLayout](../components/PageLayout.md) is used as the container for the contents of the page. It enables page components to leverage full page layout and scrolling of sub content. An example is a full page table where the page header, toolbar, column headers, and pagination stay fixed, but the rows of the table can scroll.

```tsx
<Page>
  <PageLayout>
    <PageHeader ... />
    ...
  </PageLayout>
</Page>
```

#### Use PageHeader for the heading of your pages

The [PageHeader](../components/PageHeader.md) is used at the top of each page. It provides a consistent layout of header elements.

```tsx
<Page>
  <PageLayout>
    <PageHeader ... />
    ...
  </PageLayout>
</Page>
```

#### Add content to the page

##### Table Pages

For pages containing a table, use the [PageTable](../components/PageTable.md) component. The PageTable support table, list, and card views of the data.

```tsx
<Page>
  <PageLayout>
    <PageHeader ... />
    <PageTable ... />
  </PageLayout>
</Page>
```

<!-- #### Form Pages

For pages containing an input form, use the [PageForm](../componentsPageForm.md) component.

```tsx
<Page>
  <PageLayout>
    <PageHeader ... />
    <PageForm ... />
  </PageLayout>
</Page>
```

#### Detail Pages

TODO

#### Page sub navigation

TODO -->

### Other Useful Components

<!-- - [PageAlertToaster](../componentsPageAlertToaster.md) -->

- [BulkActionDialog](../components/BulkActionDialog.md)
  <!-- - [BulkConfirmationDialog](../componentsBulkConfirmationDialog.md) -->
  <!-- - [SelectDialog](../componentsSelectDialog.md) -->
  <!-- - [SelectMultipleDialog](../componentsSelectMultipleDialog.md) -->
