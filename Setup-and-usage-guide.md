# Setup and usage guide
## Инициализация

Создайте `config` с модификаторами и значениями, которые могут им соответствовать. Значениями могут быть строки, числа и boolean:

_Обязательно используйте `<const>` перед объектом!_
```ts
const config = <const>{
    size: ['small', 'medium', 'large'],
    spacing: [4, 8, 12, 16],
    disabled: [true, false],
};
```

Инициализируйте создание модификаторов относительно вашей конфигурации:
```ts
import { initMods } from '@styled-kit/mods'

const config = <const>{
    size: ['small', 'medium', 'large'],
    spacing: [4, 8, 12, 16],
    disabled: [true, false],
};

const mods = initMods(config);
```

Создайте типы для добавления типизации на основе ваших модификаторов и их значений:
```ts
import { ModsConfigType, ModsType } from '@styled-kit/mods'

type ModsConfig = ModsConfigType<typeof config>;

type Mods<M extends keyof ModsConfig, V extends ModsConfig[M] = undefined> = ModsType<ModsConfig, M, V>;
```

## Использование
Добавьте типы модификаторов, которые styled component может использовать с помощью созданного вами типа `Mods`:
```ts
const StyledComponent = styled.div<Mods<'size', 'small' | 'medium'> & Mods<'spacing' | 'disabled'>>`
    ...
`
```

Используйте модификаторы для написания стилей в зависимости от их значений:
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

Пишите стили относительно модификаторов, которых нет в вашей конфигурации:
```ts
const StyledComponent = styled.div<{ foo: boolean; bar: 'first' | 'second' }>`
    ${mods.is('foo')`
        font-size: 16px;
    `};

    ${mods.is('bar', 'first')`
        padding: 20px;
    `};
```
