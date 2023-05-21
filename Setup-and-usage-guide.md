# Setup and usage guide
## Initializing

Create a `config` with modifiers and values that can match them. The values can be strings, numbers and boolean:

_Be sure to use `<const>` in front of the object!
```ts
const config = <const>{
    size: ['small', 'medium', 'large'],
    spacing: [4, 8, 12, 16],
    disabled: [true, false],
};
```

Initialize the creation of modifiers relative to your configuration:
```ts
import { initMods } from '@styled-kit/mods'

const config = <const>{
    size: ['small', 'medium', 'large'],
    spacing: [4, 8, 12, 16],
    disabled: [true, false],
};

const mods = initMods(config);
```

Create types to add typing based on your modifiers and their values:
```ts
import { ModsConfigType, ModsType } from '@styled-kit/mods'

type ModsConfig = ModsConfigType<typeof config>;

type Mods<M extends keyof ModsConfig, V extends ModsConfig[M] = undefined> = ModsType<ModsConfig, M, V>;
```

## Using
Add the types of modifiers that the styled component can use with the `Mods` type you created:
```ts
const StyledComponent = styled.div<Mods<'size', 'small' | 'medium'> & Mods<'spacing' | 'disabled'>>`
    ...
`
```

Use modifiers to write styles depending on their values:
```ts
const StyledComponent = styled.div<Mods<'size', 'small' | 'medium'> & Mods<'spacing' | 'disabled'>>`
    ${mods.size.small`
        font-size: 16px;
    `};

    ${mods.spacing[12]`
        padding: 12px;
    `};

    ${mods.disabled.true`
        color: gray;
    `};
`
```

Write styles regarding modifiers that are not in your configuration:
```ts
const StyledComponent = styled.div<{ foo: boolean; bar: 'first' | 'second' }>`
    ${mods.is('foo')`
        font-size: 16px;
    `};

    ${mods.is('bar', 'first')`
        padding: 20px;
    `};
```
