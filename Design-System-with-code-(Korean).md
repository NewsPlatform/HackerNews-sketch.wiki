# Design System with code

이 글은 Airbnb 의 Design System 으로 사용되고 있는 오픈소스 프로젝트인 react-sketchapp(https://github.com/airbnb/react-sketchapp) 에 대한 기본적인 설명과 실제로 사용한 사례에 대해 이야기 합니다. 이 글을 통해 실무에서 Design System 을 구축하거나, 디자인 기반의 커뮤니케이션에 도움이 되었으면 좋겠습니다.
React(https://reactjs.org) 개발 경험과 Sketch(https://www.sketchapp.com/) 어플리케이션을 이미 알고 있다면, 본 내용을 이해하는데 많은 도움이 될 것입니다.

## 1. Design System

### 디자이너와 개발자간의 협업의 어려움.

디자이너와 개발자간의 협업 어려움은 마치 서로 다른 국적의 두사람이 다른 언어를 사용하면서 생기는 의사소통의 문제와도 크게 다르지 않을 것입니다. 

디자이너는 포토샵과 같은 그래픽 도구를 통해 디자인 산출물을 만들고, 개발자는 디자인 산출물(포토샵이라면 아마도 PDS 파일)을 가지고 코드로 변환하는 작업과 로직을 구현하게 되는 것입니다. 이 과정에 디자이너와 개발자 사이에 통역을 담당하는 퍼블리셔(Publisher) 가 디자인을 개발자가 토딩할 수 있는 코드로 변환해 주기도 합니다. 

### 디자인 시스템 (Design System) 이란,

지금까지 디자이너는 이미 정의된 색상 팔래트, 타이포그래픽(폰트와 글자크기) 등이 명시된 스타일 가이드를 기반으로 디자인하고 개발자와 결과물을 공유하기도 했습니다. 더해서, 재사용할 수 있는 UI Component 를 만들어 놓고 필요한 곳에 사용하기도 합니다. 이렇게 체계적인 디자인 UIKit 를 구성하는 일은 서비스의 규모가 커지고 시간이 지나면서 계속 변화 해갈 때 지켜야할 표준으로 그 중요성이 점점 더 커지고 있습니다.  

Design System 이란 스타일가이드나 디자인에 참조할 수 있는 UI 라이브러리들을 모아 놓은 UIKit 을 넘어서, 서비스 기획자나 마케팅 담당자 그리고 개발자와도 디자인을 기반으로 협업하고 커뮤니케이션하는데 필요한 플랫폼의 역할을 하게 됩니다. 그러기 위해서는 디자인의 변화 관리가 가능해야 하고, 다양한 Look & Feel 을 수시로 바꿔 비교하거나 UI 컴포넌트를 쉽게 적용해 볼 수도 있어야 겠습니다. 

`react-sketchapp` 은 이러한 Design System을 구현하기 위한 방법 중 하나가 될 것입니다. 

## 2. react-sketchapp

### react-sketchapp 란?

react-sketchapp(https://github.com/airbnb/react-sketchapp) 은 리엑트 컴포넌트를 Sketch(https://www.sketchapp.com/) 에 랜더링 할 수 있도록 합니다.
Sketch 로 디자인한 뒤에 코드로 옮기는 것이 아니라, 정반대로 React 기반의 코드를 작성하여 Sketch 에 디자인 하는 것입니다.

Sketch는 Vector 기반의 그래픽 툴로서, 최근 Photoshop 이상으로 많이 사용되고 있습니다. 쉽게 벡터 드로잉을 할 수 있고, 제플린(https://zeplin.io/) 과 같은 서비스로 다지안 가이드를 자동으로 만들기도 하는 등 다양한 기능을 제공합니다. 그리고 특히 모바일 UI 디자인에 많이 사용되고 있습니다. Sketch의 Simbol 기능은 UI 공통 컴포넌트의 개념으로 재사용 가능한 UI 요소를 미리 만들어 놓고 화면 디자인에서 가져다 사용할 수 있도록 하고 있습니다.

기존에는 디자인 결과물을 기반으로 일부 코드를 생성하여 개발자에게 제공되는 방식으로 문제를 해결했다면, `react-sketchapp` 은 디자인 작업을 디자인 도구로 그리는 것이 아니라, 코드로 디자인을 하는 것입니다. 이런 방식은 디자이너와 개발자가 공통의 언어로 커뮤니케이션할 수 있고, 개발이 변경될 때 디자인도 함께 변경하기에도 용이합니다. 

### react-sketchapp 실행

`react-sketchapp` 을 다운로드 받아 간단한 예제 코드를 확인하고 실제로 실행해 보도록 합시다. 예제코드는 `react-sketchapp` 프로젝트의 examples 폴더에 다양하게 준비되어 있습니다. 이 중에 가장 기본적인 색상팔래트를 작성하는 예제를 보도록 합니다.

```
$ git clone https://github.com/airbnb/react-sketchapp.git
$ cd react-sketchapp/examples/basic-setup
$ tree
.
├── README.md
├── package.json
└── src
    ├── manifest.json
    └── my-command.js
```
`git clone` 을 통해 다운받은 예제 소스의 내용을 하나씩 열어보도록 하겠습니다. 

`package.json` 에서 사용하는 모듈을 먼저 살펴봅니다.
```
  "devDependencies": {
    "skpm": "^0.10.2"
  },
  "dependencies": {
    "chroma-js": "^1.2.2",
    "prop-types": "^15.5.8",
    "react": "^15.4.2",
    "react-sketchapp": "^0.12.1",
    "react-test-renderer": "^15.4.2"
  }
```
`react-sketchapp` 역시 Sketch의 플로그인으로 빌드되어 Sketch 에 랜더링 하는 방식이므로, 플로그인을 빌드할 수 있는 `skpm` 를 사용하고 있습니다. 
그리고, `react-sketchapp`에서 제공하는 Component(https://github.com/airbnb/react-sketchapp/tree/master/src/components) 를 사용하여 화면을 그리는 코드를 작성할 수 있습니다. `react-sketchapp` 에서 제공하는 Component 는 Sketch 의 작업 화면 단위인 Page와 Artboard 가 있으며, 디자인에 사용되는 View, Text, Image 가 기본적으로 제공됩니다.  

이제 `package.json`의 빌드하는 스크립트 설정을 보도록 합니다.
```
  "main": "basic-setup.sketchplugin",
  "manifest": "src/manifest.json",
  "scripts": {
    "build": "skpm build",
    "watch": "skpm build --watch",
    "render": "skpm build --watch --run",
    "render:once": "skpm build --run",
    "link-plugin": "skpm link"
  },
```
`skpm`를 사용하여 Sketch 플러그인으로 빌드하게 되는데 빌드한 결과 이름은 `basic-setup.sketchplugin` 가 될 것이고, 다양한 빌드 스크립트를 npm 으로 실행할 수 있도록 하였습니다. 
`npm run render` 를 실행하면 `skpm`으로 빌드한 후 Sketch 에 랜더링 할 것이고, 소스가 수정되면 자동으로 Sketch 가 리로드될 것입니다. 

마지막으로 `manifest` 로 지정된 파일을 통해서 실제로 어떤 파일이 실행 되어 랜더링 될 것인지 설정해야 할 것입니다. 

이제 `src/manifest.json` 의 일부를 보면 최초 `my-command.js` 파일이 실행되도록 되어 있습니다.
```
"commands": [{
  "name": "react-sketchapp: Basic Setup",
  "identifier": "main",
  "script": "./my-command.js"
}]
```

실제로 Sketch 에 랜더링 되는 부분은 `my-command.js` 파일이며, `react-sketchapp` 에서 제공하는 컴포넌트로 구현한 디자인이 Sketch 에 랜더링 될 것입니다. 

실행하기에 앞서 Sketch 어플리케이션을 실행한 후 New Document 를 열어두어야 합니다. 
```
$ npm install
$ npm run render
```

![example image](https://cloud.githubusercontent.com/assets/591643/24777148/e742cd0e-1ad8-11e7-8751-090f6b2db514.png)


그 외 다양한 예제 파일(https://github.com/airbnb/react-sketchapp/tree/master/examples) 이 있으며, 하나씩 실행해 볼 것을 권장합니다.

## 3. Hacker News 어플리케이션 개발 사례

실제 사용의 이해를 돕기 위하여 Hacker News 모바일 어플리케이션 개발을 위한 디자인 프로젝트를 개발하여 공유하였습니다. 

Hacker News 모바일 어플리케이션은 Hacker News API 서버(https://github.com/HackerNews/API) 를 기반으로 하였으며, react-sketchapp 기반의 디자인 프로젝트와 모바일 어플리케이션 프로젝트로 나누어 개발하였습니다. 

 * Hacker News Design : https://github.com/NewsPlatform/HackerNews-design
 * Hacker News Mobile Application : https://github.com/NewsPlatform/HackerNews-design


### Hacker News Design

이 프로젝트(https://github.com/NewsPlatform/HackerNews-design) 는 `react-sketchapp` 으로 디자인 가이드와 화면을 디자인한 프로젝트 입니다. 

실제 프로젝트를 진행하면서 `react-sketchapp` 는 디자인을 React 코드로 개발하는데 훌륭한 도구였지만, 몇가지 제약사항들이 존재 합니다. 물론 향후 수많은 개발자들의 기여를 통해 향후에 개선될 것으로 기대 됩니다. 제약사항중 중요한 두가지 정도만 요약하면 아래와 같습니다.

 * SVG 사용 - react-sketchapp 에서 제공하는 화면 그리기위한 Component 는 View, Text 그리고 Image 정도이고 SVG 를 그릴 수 있는 방법은 아직까지 없습니다. 모바일 어플리케이션 개발을 위해서는 아이콘을 SVG 로 그려 사용하는 경우가 많지만, react-sketchapp 에서는 아직까지 SVG를 위한 컴포넌트를 제공하지 않기 때문에 이미지 파일로 변환하여 Image 컴포넌트를 사용할 수 밖에 없습니다. 

 * Local 이미지 로딩 - react-sketchapp 의 Image 컴포넌트는 Local 디렉토리의 이미지를 로딩할 수 없고 uri로 이미지를 로딩해야만 합나다. Local 이미지를 사용하기 위해서는 localhost 로 접속할 수 있도록 웹서버를 실행해서 해결하기도 합니다.

 디자인 하는 단계부터 이미 원격의 실제 데이터에 맞게 디자인할 수 있고, 공통으로 사용하게 된 UI 컴포넌트도 정의할 수 있어, 디자인이 단지 UI만 그리는 것이 아니라 실제 동작하는 것을 고려한 기획과 설계도 함께 고려되어야 한다고 볼 수 있습니다.

실행하기에 앞서 Sketch 어플리케이션을 실행한 후 New Document 를 열어두어야 합니다. 
```
$ git clone https://github.com/NewsPlatform/HackerNews-design
$ cd HackerNews-design
$ npm install
$ npm start
```

앞서 간단한 예제 실행에서는 `npm run render` 를 실행하였지만, 이 프로젝트는 로컬 폴더의 이미지를 사용하기 위하여 별도의 `start` 스크립트를 `package.json` 에 추가하여 사용하였습니다.

`package.json` 파일의 스크립트 부분을 보면,
```
  "scripts": {
    "start": "concurrently \"npm run serve\" \"skpm build --watch --run\"",
    "serve": "serve resources -n --port 9000 --silent",
    "build": "skpm build",
    "watch": "skpm build --watch",
    "render": "skpm build --watch --run",
    "render:once": "skpm build --run",
    "link-plugin": "skpm link"
  },
```
여러 명령어를 동시에 실행할 수 있는 `concurrently` 모듈로 로컬 웹서버와 skpm 으로 빌드 및 랜더링을 동시에 실행한것 확인 할 수 있습니다.

### Hacker News Mobile 어플리케이션

이 프로젝트(https://github.com/NewsPlatform/HackerNews-mobile) 는  React Native(https://facebook.github.io/react-native/) 를 기반으로한 모바일 어플리케이션입니다. 물론 앞서 설명한 디자인의 스타일 요소는 그대로 사용하여 동작하도록 되어 있습니다. 

expo(https://expo.io) 를 통해 쉽고 빠르게 빌드 및 테스트 가능합니다.

```
$ git clone https://github.com/NewsPlatform/HackerNews-mobile
$ cd HackerNews-mobile
$ npm install
$ npm start
```

화면의 스타일을 정의한 파일은 `styles/style.js` 입니다. 여기에 정의된 스타일은 react-sketchapp 기반의 Design System 에서 작성된 파일과 동일합니다. 

그리고 `screens` 폴더 안의 화면과, `components` 폴더 안의 재사용 가능한 공통 컴포넌트들 역시 Design System 의 파일과 서로 매칭되도록 개발되었습니다. 만약 디자인이 변경된다면, Design System 의 파일과 본 어플리케이션 프로젝트의 파일이 함께 변경되어 관리되어야 할 것입니다.

### 작성 중...

# 4. 마지막으로

Design System을 실행할 수 있는 수 많은 방법 중 하나인 `react-sketchapp` 을 소개한 것이므로 당연히 더 좋은 도구가 있을 수 있습니다.

Design System 은 스타일 가이드나 UIKit 이상으로, Production 수준에 가까운 기획, 디자인 그리고 개발자간의 커뮤니케이션과 협업을 위하여 분명 중요한 역할을 할 것입니다. 

다만, Design System 은 디자이너가 작성해야 하는 영역인가 하는 의문이 생기기 마련입니다. `react-sketchapp` 으로 React 기반의 코딩을 하기 위해서는 JavaScript 코딩 역량과 React 에 대한 기본 지식이 반드시 필요할 것이기 때문이기도 하고, 실제 데이터를 사용해서 디자인에 적용하거나, 개발시 컨포넌트화 하는 단위도 Design System 도 동일하게 맞추기 위해서는 디자이너와 개발자 모두가 협의를 통해 구성되어야 하지 않을까 합니다.