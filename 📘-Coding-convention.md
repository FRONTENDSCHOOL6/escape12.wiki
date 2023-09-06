```
🔥 한 사람이 쓴 것 같은 코드를 만들기 위해 조원분들 모두 다 잘 지키기!
```

# ❗ Daily Reminder  

```
⭐ 커밋은 최대한 자주자주 하기 , 자주 하는 것이 힘들면 소스제어에서 관련파일마다 커밋하기

⭐ 문법 검사는 수시로 진행

⭐ 안쓰는 import문은 정리 , `alt + shift + o` 

⭐ 페이지 컴포넌트는 `helmet` 사용으로 SEO 최적화
```  

# 네이밍
```
function LoginPage(){}

const loginID = []
```

* 컴포넌트  
  - PascalCase  

* 유틸함수, 변수명 등  
  - camelCase

* 폴더  
  - 소문자로만 구성


# 이미지  

* 네이밍규칙
  - kebab-case
  - 예) `login-logo.svg`  

* 이미지명  
  - `사용위치-파일명.확장자`  

* 확장자
  - 테마이미지 : `png`
  - 아이콘, 로고 : `svg`  

* 이미지 저장 위치
  - 파비콘, 로고 : 📁public
  - 그 외 : 📁 assets 

# 주석

* `{/* 개인주석 */}`  

* `{/* !!팀원주석 */}`
  - 이슈발생
  - 코드리뷰 요청

# 폴더 구조  
```
escape12
├─ public
├─ src
│  ├─ api
│  ├─ assets
│  ├─ components
│  ├─ contexts
│  ├─ hooks
│  ├─ layout
│  ├─ pages
│  ├─ store
│  ├─ styles
│  └─ utils
```
📁 api : api 관련된 파일 구성  
📁 assets : 각 페이지에 필요한 이미지 파일 구성  
📁 components : 가장 작은 단위의 컴포넌트 파일 구성  
📁 contexts : contexts 관련 파일 구성  
📁 hooks : 사용자 정의 커스텀 훅 파일 구성  
📁 layout : UI에 공통으로 들어가야 할 레이아웃 디자인 컴포넌트 파일 구성  
📁 pages : 하나의 페이지 단위 파일 구성  
📁 store : `zustand`에서 전역적으로 상태관리 되는 파일 구성  
📁 styles : css모듈 파일 구성  
📁 utils : 재사용 가능한 유틸함수 파일 구성  

# prettier.config.cjs  

```
module.exports = {
	// 화살표 함수 식 매개변수 () 생략 여부 (ex: (a) => a)
	arrowParens: 'always',
	// 닫는 괄호(>) 위치 설정
	// ex: <div
	//       id="unique-id"
	//       class="contaienr"
	//     >
	htmlWhitespaceSensitivity: 'css',
	bracketSameLine: false,
	// 객체 표기 괄호 사이 공백 추가 여부 (ex: { foo: bar })
	bracketSpacing: true,
	// 행폭 설정 (줄 길이가 설정 값보다 길어지면 자동 개행)
	printWidth: 80,
	// 산문 래핑 설정
	proseWrap: 'preserve',
	// 객체 속성 key 값에 인용 부호 사용 여부 (ex: { 'key': 'xkieo-xxxx' })
	quoteProps: 'as-needed',
	// 세미콜론(;) 사용 여부
	semi: true,
	// 싱글 인용 부호(') 사용 여부
	singleQuote: true,
	// 탭 너비 설정
	tabWidth: 2,
	// 객체 마지막 속성 선언 뒷 부분에 콤마 추가 여부
	trailingComma: 'es5',
	// 탭 사용 여부
	useTabs: true,
};

```

# eslintrc.cjs  

```
module.exports = {
  root: true, //ESLint가 설정 파일을 프로젝트 루트 디렉토리에서 찾아야 함
  env: { browser: true, es2021: true, node: true }, //프로젝트 환경 설정: 브라우저, ES2021, Node.js 환경 사용
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'plugin:react/jsx-runtime',
    'plugin:react-hooks/recommended',
  ],
  ignorePatterns: [ //아래와 같은 파일과 디렉토리 무시하도록 설정
    'dist',
    'pocketbase',
    'src/views',
    '.eslintrc.cjs',
  ],
  parserOptions: { ecmaVersion: 'latest', sourceType: 'module' }, //파서 옵션
  settings: { react: { version: '18.2' } }, //현재 사용 중인 리액트 버전
  plugins: ['react-refresh'], //현재 사용 중인 플러그인
  rules: {
    'react/prop-types': 'error',
    'react-refresh/only-export-components': [
      'off',
      { allowConstantExport: true },
    ],
  },
};
```

# tailwind.config.js
공통으로 필요한 것은 맞추고 시작합니다.

```
/** @type {import('tailwindcss').Config} */
export default {
	content: ['./index.html', './src/**/*.jsx'],
	theme: {
		fontFamily: {
			hob: ['SDSamliphopangche_Outline'],
		},
		screens: {
			width: { min: '320px', max: '600px' },
		},
		colors: {
			ec1: '#FAF0E6',
			ec2: '#B9B4C7',
			ec3: '#5C5470',
			ec4: '#352F44',
		},
		extend: {},
	},
	plugins: [],
};

```

# 환경 구성  
```
  "dependencies": {
    "gsap": "^3.12.2",
    "immer": "^10.0.2",
    "pocketbase": "^0.17.3",
    "prop-types": "^15.8.1",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-helmet-async": "^1.3.0",
    "react-hot-toast": "^2.4.1",
    "react-router-dom": "^6.15.0",
    "zustand": "^4.4.1"
  },
  "devDependencies": {
    "@types/react": "^18.2.15",
    "@types/react-dom": "^18.2.7",
    "@vitejs/plugin-react": "^4.0.3",
    "autoprefixer": "^10.4.15",
    "eslint": "^8.45.0",
    "eslint-plugin-react": "^7.32.2",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.3",
    "postcss": "^8.4.29",
    "tailwindcss": "^3.3.3",
    "vite": "^4.4.5"
  }
```

# 파일 코드 구조

```import - propTypes - const - 조건부랜더링 및 hook - return문```

```
import React from 'react';

function MyComponent() {
  const [count, setCount] = useState(0);
  const handleIncrement = () => {
    setCount(count + 1);
  };


  if(!count) return

  return (
    <p> 구조를 짭시다 </p>
  );
}

export default MyComponent;
```




# 함수

* 컴포넌트
  - 함수 선언식  

* 내부 유틸함수
  - 화살표 함수

# 그 외

* 화면 너비
    - `maxWidth : 600px` , `minWidth : 320px`  

* 재사용 가능한 로직은 커스텀 훅 만들기 -> 만들고 바로 공유

* 시맨틱 마크업 권장

* `props`는 구조분해할당 사용

* 배열 복사는 스프레드 문법 사용

* 모든 변수는 `const` 사용

* 줄임말 허용 범위
  - Button 은 Btn 사용 불가, List 는 li 사용 불가
  - 그 외 허용

* 대체텍스트는 필수 작성