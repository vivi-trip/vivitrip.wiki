Welcome to the vivitrip wiki!

# Core Time

```js
월~금 14:00~18:00
```

# Project Settings

- `Next.js` [link](https://nextjs.org)
- `Tailwind CSS` [link](https://tailwindcss.com)
- `Zustand` [link](https://zustand-demo.pmnd.rs)
- `TanStack` [link](https://tanstack.com)
- `AXIOS` [link](https://axios-http.com/kr)
- `ESLint`
- `ESLint Airbnb`
- `Prettier`

# Naming Convention

### Route & Components Directory & File Name

> Pascal case

### Function

> 함수 표현식 + 화살표 함수

```js
// Component
const Component = ({ ...props }) => {
  ...
}
export default Component
```

```js
// Custom Hook
const useCustomHook = ({ ...args }) => {
  ...
}
export default useCustomHook
```

```js
// Utility Function
const func = ({ ...args }) => {
  ...
}
export default func
```



### API method

동사 | 명사 | 메서드 이름 | 요청 메시지 | 응답 메시지
-- | -- | -- | -- | --
List | Book | ListBooks | ListBooksRequest | ListBooksResponse
Get | Book | GetBook | GetBookRequest | Book
Create | Book | CreateBook | CreateBookRequest | Book
Update | Book | UpdateBook | UpdateBookRequest | Book
Rename | Book | RenameBook | RenameBookRequest | RenameBookResponse
Delete | Book | DeleteBook | DeleteBookRequest | google.protobuf.Empty

[구글 이름 지정 규칙](https://cloud.google.com/apis/design/naming_convention?hl=ko)

### Assets File Name

> Snake case 적용

```
{type}_{name}_{qualifier}.{file}
```

[파일 이름 붙여주기](https://brunch.co.kr/@pizzakim/26)