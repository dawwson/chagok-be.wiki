# 1. TIL
## 🔸 NestJS
### ✨ 요청으로 들어오는 값을 `DTO` 클래스로 형변환 시키는 방법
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
### ✨ `Number()`와 `parseInt()`의 차이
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

## Docker
### ✨ 빌드 스테이지와 실행 스테이지 나누기
- 빌드 이미지와 실행 이미지를 나누는 것을 `Multi Stage Build`라고 한다.
- 여러 스테이지에서 빌드하고 최종적으로 실행에 필요한 최소한의 파일만 포함시키기 위함이다.
- 빌드 스테이지에서는 빌드에 필요한 도구와 의존성을 포함하고, 실행 스테이지에서는 최소한의 파일만 갖는 이미지를 실행하여 깔끔하게 컨테이너를 관리할 수 있다.
- `FROM`을 기준으로 작업 공간이 분리된다.
- 빌드 후에 빌드 스테이지의 `WORKDIR`은 자동으로 삭제된다.
- 참고 자료
  - [Dockerfile Multi Stage](https://malwareanalysis.tistory.com/417)
  - [Docker multi-stage build를 통해 이미지 경량화하기](https://www.hahwul.com/2020/10/07/docker-multistage-build-for-optimazation/)
- **`Multi Stage`로 작성한 `Dockerfile`**
```dockerfile
# --빌드 스테이지--
# 기반이 되는 이미지 레이어
FROM node:18 AS builder
# 작업 디렉토리 설정
WORKDIR /usr/app/source
# 앱의 소스 코드 복사
COPY . .
# 의존성 설치(package-lock.json 기준 & dev-Dependencies 포함)
RUN npm ci
# 빌드
RUN npm run build

# --실행 스테이지--
# 기반이 되는 이미지 레이어
FROM node:18
# 작업 디렉토리 설정
WORKDIR /usr/app/build
# 빌드한 소스 코드 복사(실행에 필요한 것만)
COPY --from=builder /usr/app/source/package*.json .
COPY --from=builder /usr/app/source/dist ./dist
COPY --from=builder /usr/app/source/.production.env .
# 의존성 설치(dev-Dependencies 제외)
RUN npm ci --only=production
# 노출할 포트 지정
EXPOSE 5190
# 앱 실행
CMD ["npm", "run", "start"]
```

### ✨ `.dockerIgnore` 작성하기
- `src`, `package.json`, `package-lock.json`, `.env`, `tsconfig.json`, `tsconfig.build.json` 을 제외하고 모두 .dockerignore에 넣어줘야 된다. 나머지는 프로덕션 앱 실행에는 필요없는 파일들이다.
- 참고 자료
  - [참고 깃허브](https://github.com/Saluki/nestjs-template/blob/master/.dockerignore)
- 실제 작성한 `.dockerignore` 파일
```
# Versioning and metadata
.git
.gitignore
.dockerignore

# 빌드 결과물들
dist
node_modules
coverage

# 프로덕션과 관련없는 환경변수 파일
.development.env
.template.env
.test.env

# 프로덕션과 관련없는 파일들
.github
.idea
database
test
.eslintrc.js
.prettierrc
docker-compose.db.yml
Dockerfile
init.sql
nest-cli.json
README.md
```

### ✨ 빌드 & 실행
#### 빌드
```bash
docker build --platform linux/amd64 -t [이미지 이름] [Dockerfile 경로]
```
- 옵션
    - ddd


<br>

# 2. Retrospective(with 4L)


## 2023.11.25
- `Liked` 좋았던 것

- `Learned` 배운 것

- `Lacked` 부족했던 것

- `Longed for` 바라는 것