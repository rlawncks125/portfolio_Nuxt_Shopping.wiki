# dockerimage:v2

## 현재 서버에서 렌더링되는 HTML

![image](https://github.com/user-attachments/assets/4d04d318-e622-427a-8d0a-e62fe89c9eab)

## hydration 후 렌더링되는 콘텐츠
![image](https://github.com/user-attachments/assets/3b0a5bd5-eb3e-4cb9-b332-ae555421cfe9)

## 문제
- 동적 페이지는 hydration 과정으로 reflow가 생길수 밖에 없다
- js를 다운로드 하여 상호작용 하는 페이지를 가질경우는 reflow가 생길수 밖에 없다.
- 콘텐츠 변화가 없을경우는 최고!!

## 해결 방안
1. 서버에서 빈화면을 제공하여 한번 repaint 하는것 처럼 동작하게 한다.
  - 장점 : 깜박이는 화면을 보지않을수 있어서 사용자 경험은 좋을수 있다.
  - 단점 : 이럴꺼면 SPA 사용하는것이 좋을거 같다.
2. 필요한 페이지에서 만 렌더링 된 HTML를 받다. ex ) SEO에 노출이 필요한 페이지 부분 
  - 장점 : 검색엔진 노출에 유리하다. 
  - 단점 : 깜빡이는 화면을 봐야한다 ( 동적인 페이지 일시 )
  
## 채택
`/` 는 1번 방식 으로

`/item/:id`는 2번 방식 으로

추후 더 공부를해서 적용해보도록 하겠다.