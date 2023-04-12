# Core API Plan

### Core Modules
1. Field Registration Module 
2. Factory Engine for frameworks -> (React, VueJS)
3. Orchestrator → (Mounts and bind validation schema)


## Registration Module Sample
```jsx
const fieldRegistry = new Map()

const registerFn = (key, component) => {
    fieldRegistry.set(key, component);
}

const unregisterFn = (key) => {
    fieldRegistry.delete(key);
}

```

#### Standardize Structure
We will need to standardise the structure for our `FieldStruct` in order to prevent issue with the factory modules.

```ts
type FieldParams = { name: string; type: string; } & Record<string, any>;

type FieldStruct = {
   __field: 'Field';
   name: string;
   type: "text" | "password" | "picker" | "etc";
   customAttr: Record<string, any>;
};

const Field = ({ name, type, ...props }: FieldParams): FieldStruct => {
    const customAttrs = Object.entries(props).filter(([key]) => ['data-'].includes(key));

    return ({
        $$type: Structs.FieldType,
        name,
        type,
        customAttrs: customAttrs
    })
}
```


Examples:
```js
const Username = Field({
  name: "user_name",
  type: "text",
  "aria-label": "Enter username",
  "data-attrs": "",
  tag: "Username",
});
const Password = Field({
  name: "user_pass",
  type: "password",
  "aria-label": "Enter password",
  "data-attrs": "",
  tag: "UserPassword",
});

const Checkbox = Field({
  name: "first_name",
  type: "checkbox",
  tag: "GenderCheckbox",
});
const Switch = Field({ name: "first_name", type: "switch" });
const Age = Field({ name: "last_name", type: "date_picker" });

const Component = buildField(Checkbox);
const fields = buildFieldsFromAny([Checkbox, Switch, Age]); // => [CheckboxField, SwitchField, AgeField]
const objectFields = buildFieldsFromObject({ Checkbox, Switch, Age }); // => { GenderCheckbox, SwitchField, AgeField }
const buildFields = arg => Array.isArray(arg) ? renderMany(arg) : renderTags(arg);

```

### Presets

Presets are definite fields for 
```js
import * as PasswordField from 'form-builder/presets';
// import * as PasswordField from 'form-builder/presets/material' -> could also separate preset modules by design system.

<Orchestrator fields={[ PasswordField({ name: "currentPass" }) ]} />
```

Example for more complex form layouts:
```jsx
...
const [CheckboxField, SwitchField, AgeField] = fields;
// or
const { ChecboxField, SwitchField, AgeField } = fields;

<div className="grid grid-cols-2">
    <ChecboxField />

    <div className="flex grid-col-2">
        <AgeField />
        <div className="">
            <SwitchField />
        </div>
    </div>

    <div className="flex grid-col-2">
       <Orchestrator fragment field={fields} pick={['first_name', 'last_name']} /> 
    </div>
    <ChecboxField />
</div>
```

Cases for when custom attributes needs to be provided
```jsx
    <Component control customAttrs={{ 'data-unique': '20'}} onChange={() => {}} />
    <Component customAttrs={{ 'data-unique': '20'}}  />
```


# APIs

#### Registry API

```ts
type Registry = {
    register: (key, component) => void
    remove: (key) => void
}
```


#### Factory API
```ts
type Factory = {

 public buildField: (field: FieldStruct) => FieldInstance

 public buildFieldMany: (field: FieldStruct[]) => FieldInstance[] | Record<string, FieldInstance>

 private buildFieldsFromObject: (object: Record<string, FieldStruct>) => Record<string, FieldInstance>

 private buildFieldsFromArray: (are: FieldStruct[]) => FieldInstance[]

}

```


### Using with Validation Libraries (WIP)
Validation Schema -> binding the fields to their validation pipeline

```js
const schema = Yup.object({
    email: string().required('You need an email for this')
});

```

#### Ideas
```js
 // A preset field
 export const partyNames = FieldBuilder.makeField({
    type: "select",
    name: "partyName",
    placeholder: "form.placeholder.select",
    label: "form.label.party.names",
    dataSource: {
      key: "partyNames",
      type: "options",
    },
    yupSchema: string(),
  });


 // Preset extend for customization
 partyNames.extend({
  name: "partyId",
  disabled: true,
  yupSchema: string().required("at least one"), // overwrites the validation schema
}),
```

### Features
- [ ] Internationalization
- [ ] Component Lazy-loading/evalution 
- [ ] Extending Interface
- [ ] Schema generation
- [ ] Unit testing tools
