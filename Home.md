# Figma Theme Generator

## Colors generator

Генератор на выходе создаёт переменные вида:

```ts
export const colors = {
  white: 'rgb(255, 255, 255)',
  green: 'rgb(16, 185, 129)',
  bunker: 'rgb(28, 28, 30)',

  'button.primary.default.background': 'rgba(34, 197, 94, 1)',
  'button.primary.default.font': 'rgba(255, 255, 255, 0.90)',
  'button.primary.default.border': 'none',
  'button.primary.hover.background': 'rgba(30, 174, 83, 1)',
  'button.primary.hover.font': 'rgba(255, 255, 255, 0.90)',
  'button.primary.hover.border': 'none',
}
```

Первая группа цветов генерируется автоматически, а для второй нужно соблюдать некоторые условия в файле фигмы.

### 1. Название главного фрейма

Для того чтобы найти элементы в фигме, необходимо привязываться к названию главного фрейма¹. Это
название будет служить в качестве ID, с помощью которого получим все элементы, находящиеся внутри этого фрейма.

### Что нужно сделать?

Необходимо в самой фигме назвать главный фрейм¹ `Generator/Component`, где `Component` - это, например, кнопка `Generator/Button` или инпут `Generator/Input`, либо можно использовать другие доступные паттерны из списка [github](https://github.com/atls/figma/blob/04d6ce09c7ce8eea7aec2625c112e8ed94473ddd/theme/theme-colors-generator/src/constants.ts#L11)

<details>
<summary>Пример: главный фрейм¹</summary>

![image](https://github.com/user-attachments/assets/5d5a0a50-534a-4a8f-8c69-2926c25a2c6b)

</details>

### 2. Названия и свойства кнопок

У элементов должны быть корректные свойства в их названии.

- Для кнопок обязательные свойства: `Style`, `State`, `Text`.
- Для инпутов обязательные свойства: `Type`, `State`.

<details>
<summary>Пример: правильных кнопок</summary>

![image](https://github.com/user-attachments/assets/11ccc7f0-c3a8-4c02-bf04-09370608f6dd)

</details>

<details>
<summary>Пример: неправильных кнопок</summary>

<img width="593" alt="image" src="https://user-images.githubusercontent.com/35490768/202784049-7e1e2595-e556-42f5-b4c8-60beae4bf540.png">

</details>

<details>
<summary>Пример: правильных инпутов</summary>

![image](https://github.com/user-attachments/assets/dfbae7fc-e543-4f6d-beca-ef2d02c10051)

</details>

# Figma Fragments Generator

Для генератора фрагментов необходимо использовать правильный тип элементов в фигме, например для генерации текстовый ноды нужен тип `Text`, а для её обертки `Frame`:

<details>
<summary>Пример</summary>

![image](https://github.com/user-attachments/assets/3bc6b14f-2a3c-45e8-96fe-8edf952f8c97)

![image](https://github.com/user-attachments/assets/68220d67-2f41-4a29-bbe2-d0e182a0aacb)

Упрощенная структура на выходе:

```tsx
<Box>
  <Text>Вход в аккаунт<Text>
<Box>
```

</details>

Чтобы создать структуру с `Button` или `Input` компонентами, элемент должен иметь тип `Instanсe` и в название указано имя компонента:

<details>
<summary>Пример</summary>

Здесь ссылаются на `Instanсe` кнопки с названием `Pattern/Button`

![image](https://github.com/user-attachments/assets/9c089fee-c9d0-4bda-b44b-8aecc6b9b25b)


Упрощенная структура на выходе:

```tsx
<Button>Войти в аккаунт<Text>
```

</details>