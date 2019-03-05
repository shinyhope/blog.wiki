Responsive Web

## viewport

    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=3.0">

    @media screen and (min-width: 700px) {
    ....
    }

## css3

### position 
* static : 기본값
* relative : 보통은 static 과 동일, 위치 조정 가능  top, right, bottom, left
* fixed: 
* absolute:  _position: static_ 속성을 가지고 있지 않은 부모를 기준으로 움직인다. 
부모 중에 포지션이 relative, absolute, fixed 인 태그가 없으면 body 가 기준이 됨. 


### min-width, min-height 
* 요소의 최소 너비를 지정 
* 요소의 width 값이 min-width 값보다 작아지는 것을 방지함. 
* min-width 는 width 속성값을 무효화시킴 

### box-sizing: content-box | border-box | initial | inherit
* content-box : 콘텐트 영역을 기준으로 크기를 정함
* border-box: 테두리를 기준으로 크기를 정함
* initial: 기본값을 설정함
* inherit: 부모 요소의 속성값을 상속받음 

### clear
* float이후 문서흐름 제거하는데 사용하는데 속성은 3가지
* 속성 : left| right | both
* after 선택자는 부유를 제거하고 싶은 컨테이너에 적용.

### flex
### grid

## Images
>  https://web.dev/fast/serve-responsive-images

    <img src = "flower-large.jpg"srcset = "flower-small.jpg 480w, flower-large.jpg 1080w"sizes = "50vw">

