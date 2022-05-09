# [CSS 전처리기](https://developer.mozilla.org/ko/docs/Glossary/CSS_preprocessor)

## 등장 이유

- 웹 페이지가 점점 복잡해지며, CSS의 크기가 비대해지고 selector이 복잡해지게 되었음.
- 순수 CSS 문법 만으로는 효율적으로 CSS를 관리하기가 어려워짐.

## 특징과 사용 예시

[CSS 전처리기](https://developer.mozilla.org/ko/docs/Glossary/CSS_preprocessor)는 추가적인 문법들을 제공해 (Nesting, Mixin, 변수) 보다 확장성 있게 스타일을 작성할 수 있도록 돕고, 각 컴파일러를 통해 변환된 CSS 파일을 제공한다.

> sample.scss

```scss
nav {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  li { display: inline-block; }

  a {
    display: block;
    padding: 6px 12px;
    text-decoration: none;
  }
}
```

> sample.css

```css
nav ul {
  margin: 0;
  padding: 0;
  list-style: none;
}
nav li {
  display: inline-block;
}
nav a {
  display: block;
  padding: 6px 12px;
  text-decoration: none;
}
```


## 종류

- [SASS (SCSS)](https://sass-lang.com/)
- LESS
- Stylus
- PostCSS
- ...

# [CSS Modules](https://github.com/css-modules/css-modules)

## 등장 이유

프론트엔드에서 컴포넌트 단위의 개발이 대세가 되며, CSS가 가진 특징인 **Global Scope는 컴포넌트 단위의 개발 흐름과 맞지 않는 문제**가 생김. 이를 해결하고자 등장한 기술이 CSS Modules.

## 특징과 사용 예시

컴포넌트에서 CSS를 사용할 때, CSS 파일에 선언한 클래스 이름에 **고유**한 해시 값을 추가하므로 컴포넌트 간 CSS 클래스 **중첩을 신경쓰지 않고** className 작성이 가능함.

> *.module.css

```css
.Container {
	color: blue;
}
```

> ComponentA.js

```js
import styles from "./styles.module.css";

function ComponentA() {
	return (
		<div className={styles.Container}>
			테스트1
		</div>
	);
}

export default ComponentA;
```

> ComponentB.js

```js
import styles from "./styles.module.css";

function ComponentB() {
	return (
		<div className={styles.Container}>
			테스트2
		</div>
	);
}

export default ComponentB;
```

# CSS-in-JS

## 등장 이유

- CSS가 가진 여러 태생적 한계들을 (Global scope, 최적화의 어려움, js 변수를 사용해 동적 style 작성 불가능...) **JS**를 통해 해결하려는 움직임.
- CSS를 별도의 파일로 관리하는 것의 피로도 증가

## 특징과 사용 예시

- 동적 스타일링 (js 변수를 사용한 스타일링)
- 컴포넌트 단위 개발 (js 코드에서 CSS 코드를 함께 작성, 컴포넌트 단위 scope)

```css
const Button = styled.button`
  background: transparent;
  ${props => props.dark && css`
    background: blue;
    color: white;
  `}
`;

const Container = styled.div`
  text-align: center;
`

render(
  <Container>
    <Button>Normal Button</Button>
    <Button dark>Dark Button</Button>
  </Container>
);
```

## 종류

- [styled-component](https://styled-components.com/)
- [emotion](https://emotion.sh/docs/introduction)

# Atomic CSS (Utility first CSS)

## 등장 이유

- 예전부터 존재했던 패러다임으로, 재활용 가능한 + 단일 목적의 유틸리티 성 CSS 클래스를 사전에 만들어두고, 이 클래스들을 재활용하고 조합해 스타일링을 하려는 움직임. 
- CSS 클래스 명은 어떠한 의미도 가지지 않고, 오로지 해당 클래스가 담당하는 기능 만을 나타냄.

## 특징과 사용 예시

- 사전에 정의된 클래스를 조합하는 방식이므로 빠른 개발이 가능
- 별도의 CSS 파일을 관리하지 않고 HTML(jsx)에서 class를 조합하는 방식으로 클래스 적용

```html
<img class="w-24 h-24 md:w-48 md:h-auto md:rounded-none rounded-full mx-auto" src="/sarah-dayan.jpg" alt="" width="384" height="512">
<div class="pt-6 md:p-8 text-center md:text-left space-y-4">
```

## 종류

- [tailwindcss](https://tailwindcss.com/)