## w / h: 뷰포트(화면) 고정 크기

### w-{value} : 컴포넌트의 너비 사이즈

- w-screen : "width: 100vw"
- w-full: "width: 100%"
- min-w-*, max-w-*

### h-{value} : 컴포넌트의 높이 사이즈

- h-screen: "height: 100vw"
- h-full: "height: 100%"
- min-h-*, max-h-*

## bg-gradient-to- + from / via / to : 배경 그라데이션

### bg-gradient-to-{dir} : background-image를 dir 방향으로 linear 그라데이션

- bg-gradient-to-br : 방향을 to bottom right (좌상단 -> 우하단), "background-image: linear-gradient(to bottom right, ...);
- tailwind에선 HSL(색조 기반 색상) 표현 방식 사용, (hue, saturation%, lightness%)
- hue: 색상 (0~360도), saturation: 채도, lightness: 밝기
- from-{hue}-{lightness}: 시작점 색상
- via-{hue}-{lightness}: 중간지점 색상
- to-{hue}-{lightness}: 끝점 색상
- slate: 푸른 기미의 회색 (지붕 슬레이트 색)

## relative / absolute

### relative 

- absolute 컴포넌트의 위치 기준점
- absolute로 설정된 컴포넌트는 부모 컴포넌트에 relative로 설정된 컴포넌트가 없다면 브라우저(문서 전체)를 기준으로 위치 설정

### absolute

- 부모(최상위 relative)를 기준으로 절대 위치 배치

## inset, m, p

### inset

- inset-{value}: top/right/bottom/left 속성을 한 번에 지정
- inset-4: "top: 1rem; right: 1rem; bottom: 1rem; left: 1rem;"
- inset-{px}px: "top: 1px; right: 1px; bottom: 1px; left: 1px;"
- inset-x-0: "left: 0; right: 0;"
- inset-y-0: "top: 0; bottom: 0;"
- top-0, right-0, bottom-0, left-0 처럼 개별 방향 가능

### m

- m-{value}: margin 속성
- my-{value}, mt-{value}, mb-{value}, mx-{value}, ml-{value}, mr-{value}

### p

- p-{value}: padding 속성
- py-{value}, pt-{value}, pb-{value}, px-{value}, pl-{value}, pr-{value}

## font-family
### Press Start 2P

<img width="1180" height="1213" alt="image" src="https://github.com/user-attachments/assets/d3ceab9a-e452-4e92-8901-c90308ef54c9" />

### Orbitron

<img width="1166" height="1201" alt="image" src="https://github.com/user-attachments/assets/28bc793d-73ac-4f1e-8ed3-2aed5c6acc3c" />

## text

### size
- text-*: 글자 크기 설정
- text-xs: 12px, text-sm: 14px, text-base: 16px
- text-lg: 18px, text-xl 20px, text-2xl: 24px, text-3xl: 30px, text-4xl: 36px
- text-5xl: 48px, text-6xl: 60px, text-7xl: 72px, text-8xl: 96px, text-9xl: 128px

### alignment

- text-center: 가운데 정렬
- text-left: 왼쪽 정렬
- text-right: 오른쪽 정렬
- text-justify: 양쪽 정렬

### weight

- font-*: 글자 두께 설정
- font-thin(font-weight: 100), font-extralight(font-weight: 200), font-light(font-weight: 300)
- font-normal(font-weight: 400), font-medium(font-weight: 500), font-semibold(font-weight: 600)
- font-bold(font-weight: 700), font-extrabold(font-weight: 800), font-black(font-weight: 900)