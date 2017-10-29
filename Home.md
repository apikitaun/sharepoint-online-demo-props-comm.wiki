# Demo and issues
## Initial Demo code step-by-step:

[docs.microsoft.com Sharepoin]

## Issues

- Section Web part render method
Delete $ character from line: `<p class="ms-font-l ms-fontColor-white">${escape(this.properties.description)}</p>`
- File CommTestWebPart.ts: must be:

`export interface ICommTestWebPartProps {`
  `description: string;`
  `test: string;`
  `test1: boolean;`
  `test2: string;`
  `test3: boolean;`
`}`

`export default class CommTestWebPart extends BaseClientSideWebPart<ICommTestWebPartProps> {`

  `public render(): void {`
    `const element: React.ReactElement<ICommTestProps > = React.createElement(`
      `CommTest,`
      `{`
        `description: this.properties.description,`
        `test : this.properties.test,`
        `test1 : this.properties.test1,`
        `test2 : this.properties.test2,`
        `test3: this.properties.test3`
      `}`
    `);`

    `ReactDom.render(element, this.domElement);`
  `}`

  `protected get dataVersion(): Version {`
    `return Version.parse('1.0');`
  `}`

  `protected getPropertyPaneConfiguration(): IPropertyPaneConfiguration {`
    `return {`
      `pages: [`
        `{`
          `header: {`
            `description: strings.PropertyPaneDescription`
          `},`
          `groups: [`
            `{`
              `groupName: strings.BasicGroupName,`
              `groupFields: [`
              `PropertyPaneTextField('description', {`
                `label: 'Description'`
              `}),`
              `PropertyPaneTextField('test', {`
                `label: 'Multi-line Text Field',`
                `multiline: true`
              `}),`
              `PropertyPaneCheckbox('test1', {`
                `text: 'Checkbox'`
              `}),`
              `PropertyPaneDropdown('test2', {`
                `label: 'Dropdown',`
                `options: [`
                  `{ key: '1', text: 'One' },`
                  `{ key: '2', text: 'Two' },`
                  `{ key: '3', text: 'Three' },`
                  `{ key: '4', text: 'Four' }`
                `]}),`
              `PropertyPaneToggle('test3', {`
                `label: 'Toggle',`
                `onText: 'On',`
                `offText: 'Off'`
              `})`
            `]`
            `}`
          `]`
        `}`
      `]`
    `};`
  `}`
`}`

Enjoy it!