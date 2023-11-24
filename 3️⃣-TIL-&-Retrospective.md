# TIL
## NestJS
### 요청으로 들어오는 값을 `DTO` 클래스로 형변환 시키는 방법
- `REST API`를 만들 때 보통 `JSON` 포맷을 사용하여 데이터를 전송한다. 이때 요청으로 들어오는 `JSON`은 자바스크립트 리터럴 객체이지, 클래스의 인스턴스가 아니다.
- 이 값을 가공하거나 추가하는 등의 비즈니스 로직이 수반되는데, 리터럴 객체인 경우 받은 값을 가공하는 로직을 별도의 함수에서 처리해야 한다.
- 하지만 리터럴 객체를 클래스로 변환한다면 값을 가공하는 로직을 클래스 내부의 함수로 만들 수 있으므로 상태와 행위가 한 곳에 있는 응집력 높은 코드를 작성할 수 있다.
  - 참고 자료
    - [TypeScript 환경에서 class-transformer 적극적으로 사용하기](https://jojoldu.tistory.com/617)
- `NestJS`에서 제공하는 `Validation Pipe`를 활용하면 요청으로 들어오는 값(`Body`, `Query Parameter`, `Path Variable`)의 검증을 거쳐서 형변환까지 시킬 수 있다.
- `Global Validation Pipe`를 사용할 때 아래와 같이 `{ transform: true }` 옵션을 설정해주면, 컨트롤러 함수 파라미터에 지정한 타입의 클래스로 형변환된다.
```ts
// app.module.ts

providers: [
  {
    provide: APP_PIPE,
    useFactory: () =>
      new ValidationPipe({
        transform: true, // DTO 클래스로 자동 형변환
        whitelist: true, //DTO 클래스에 없는 속성 제거
      }),
  },
],
```

<br>

###

<br>

## TypeORM

## PostgreSQL

## JavaScript
### `Number()`와 `parseInt()`의 차이
- 파라미터로 `null`을 넘겨줄 때
```js
Number(null);  // 0
parseInt(null); // NaN
```
- 파라미터로 `undefined`를 넘겨줄 때
```js
Number(undefined); // NaN
parseInt(undefined); // NaN
```
- 파라미터로 `null` 또는 `string`을 넘겨주는 상황일 경우 `parseInt()` 보다는 `NaN`에 대한 예외 처리가 필요 없으므로 `Number()`를 쓰면 코드가 좀 더 간결해질 것 같다. 

<br>

# Retrospective(with 4L)


## 2023.11.25
- `Liked` 좋았던 것

- `Learned` 배운 것

- `Lacked` 부족했던 것

- `Longed for` 바라는 것