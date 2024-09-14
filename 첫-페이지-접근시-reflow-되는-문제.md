# dockerimage:v2

## 현재 서버에서 렌더링되는 HTML

![image](https://github.com/user-attachments/assets/4d04d318-e622-427a-8d0a-e62fe89c9eab)

## hydration 후 렌더링되는 콘텐츠
![image](https://github.com/user-attachments/assets/3b0a5bd5-eb3e-4cb9-b332-ae555421cfe9)

## 문제
- hydration 과정중 DOM요소가 변경되어 reflow가 생기는 상황
- 상품에 대한 평균 별점부분이 영역 만큼 채워지며 보여줘서 hydration과정 중 reflow가 발생할수 밖에 없다.
- 완벽하게 레이아웃을 맞추는것이 아닐시에는 reflow가 발생할수 밖에 없다.

## 대책 방안
1. 서버에서 빈화면을 제공하여 한번 repaint 하는것 처럼 동작하게 한다.
  - 깜박이는 화면 ( reflow )을 보지않을수 있어서 사용자 경험은 좋을수 있다.
  - 이럴꺼면 SPA 사용하는것이 좋을거 같다.
  - meta 데이터로도 제공하는것이 없다면 해당 페이지는 SPA 방식으로 동작하도록 하자 ( ssr : false )

2. 필요한 페이지에서 만 렌더링 된 HTML를 받다. ex ) SEO에 노출이 필요한 페이지 부분 
  - 장점 : 검색엔진 노출에 유리하다. 
  - 단점 : 깜빡이는 화면 ( reflow )을 봐야한다 ( 동적인 페이지 일시 )
  
## 채택
`/` 는 1번 방식 으로

`/item/:id`는 2번 방식 으로

추후 더 공부를해서 적용해보도록 하겠다.

## 문제 해결
Nuxt버전 3.0rc -> 3.13 버전으로 업그레이드 하면서 package-lock.json 파일이 변경되었길래 모듈의존도 같이 변경된 걸로 생각했는데.
node_modules와 package-lock.json 을 삭제하고 다시 설치하니깐 reflow되는 문제가 해결됨